# Testing an app inside a CAI session

[scripts/test_app.py](../scripts/test_app.py) runs a manifest app's launcher in the current session, probes its health path, and stops it, without creating or changing an Application. Use it to catch launcher mistakes (wrong command, missing env, bad bind) before `create`.

```bash
uv run --script scripts/test_app.py <app>                       # run on CDSW_APP_PORT, probe, stop
uv run --script scripts/test_app.py <app> --keep                # leave it up, print the browser URL, Ctrl-C stops
uv run --script scripts/test_app.py <app> --port-var READONLY   # APP (default), READONLY or PUBLIC
uv run --script scripts/test_app.py <app> --env TOKEN=@/path/to/chmod-600-file
```

The app comes from the manifest (`--manifest`, `$CAI_APPS_MANIFEST`, or `deploy/apps.json`). The script runs with the session's environment plus the manifest's `env` (`${VAR}` expanded the same way `create` does) plus any `--env`. Secrets are not in the manifest, so pass them with `--env KEY=@file`. It exits non-zero if the launcher dies, the health path does not answer within `--timeout`, or the port is already taken.

The launcher runs in its own process group. When the script stops it (after the probe, on a failure, on Ctrl-C or SIGTERM), it signals the whole group, so the processes the launcher started (uv, the server) stop too and the port is freed. Anything that ignores SIGTERM for 10 seconds gets SIGKILL.

## The session's ports

A session exposes up to three web-app ports as environment variables. The script binds the launcher to the one you pick by setting `CDSW_APP_PORT` for the child, so a launcher that reads `CDSW_APP_PORT` (see [launchers.md](launchers.md)) needs no change.

| Variable | Browser URL | Who can open it |
|---|---|---|
| `CDSW_APP_PORT` | `https://<CDSW_ENGINE_ID>.<CDSW_DOMAIN>` | the session's owner only (observed; the docs say project contributors and admins) |
| `CDSW_READONLY_PORT` | `https://read-only-<CDSW_ENGINE_ID>.<CDSW_DOMAIN>` | read-only project collaborators |
| `CDSW_PUBLIC_PORT` | `https://public-<CDSW_ENGINE_ID>.<CDSW_DOMAIN>` | anyone with the URL, with no CAI login; deprecated |

- **`CDSW_APP_PORT` admits only the session's owner.** Everyone else, even the project's owner, gets `403`. So when the session runs as a service account (a machine user, as SKILL.md recommends for apps), nobody can open the `--keep` browser URL. To see the app's behaviour in that case, raise the deployed app's log level for a while (`set <app> LOG_LEVEL=debug --restart`, or the program's own variable) and ask the user for the app log. Set it back afterwards.
- **`CDSW_PUBLIC_PORT` is not authenticated.** A request without a CAI cookie gets the app's answer. Treat it like `bypass_authentication`: confirm with the user first, serve no real data on it, and stop it as soon as the check is done.

Per the [Cloudera AI documentation](https://docs.cloudera.com/machine-learning/1.5.5/projects/topics/ml-embedded-web-apps.html): only one port per access level exists, and the editors feature uses `CDSW_APP_PORT` by default, so if an editor is running use `--port-var READONLY`. The UI lives only while the session runs (it times out with the session). The docs' own examples bind `127.0.0.1`. Check that page for the current rules, since ports and URL patterns can change between versions.

## Differences from a deployed app

A passing test does not prove the deployment works. Check these separately:

- **Kernel:** a deployed app's launcher runs through a Jupyter kernel; the test runs it as `python script.py`. `__file__` works in the test and not when deployed, so the script warns when the launcher's code uses it (comments and strings don't count). The kernel also echoes the launcher's source lines into the deployed app's log, which the test doesn't show.
- **Colour variables:** a deployed app's environment has `FORCE_COLOR=1` and `CLICOLOR_FORCE=1`, and a session has neither. The script sets both for the launcher so that a launcher that parses coloured CLI output fails here too (see "Ask for plain output" in [launchers.md](launchers.md)). To compare, override them with `--env FORCE_COLOR= --env CLICOLOR_FORCE=`.
- **Identity:** the test runs as you, with your Kerberos ticket and injected API keys. A deployed app runs as its run-as account, or as whoever started it, so the Kerberos principal and tokens can differ.
- **Port and URL:** the session's port differs from the one an Application gets, and the browser URL is the session's, not `<subdomain>.$CDSW_DOMAIN`. Relative-URL and path-prefix problems can show up only when deployed.
- **Environment:** the test sees the manifest's env and your `--env`, not the deployed app's live environment or secrets.
- **Health polling:** on a session port CAI keeps sending `GET /` (user agent `Go-http-client`, `Host: localhost:<port>`), about 100 requests in a few minutes, whatever `CDSW_APP_POLLING_ENDPOINT` says. A deployed app is polled at its configured path. During a session test, an app whose `/` calls a backend or logs every request hits that backend or floods its log.

Report any step you could not run, such as a service that is reachable only from the deployed app.

## Test new features against fake data

Check new features and UI changes against a fake backend, not the live app and its data. Run a small stand-in for the backend (a stub HTTP server or a local database with made-up rows) on a free port, point the app at it with `--env`, and test the app on a session port. When a check has to touch live data, print aggregates and counts only, never sample rows: live tables can hold real people's data.

## Headless Chromium and the private CA

A workbench usually serves its URLs with a certificate from a private CA. Chromium installed by Playwright doesn't trust that CA, so a browser test of an app behind the CAI proxy fails on certificates. One approach that worked: route the page's requests through Python, which uses the system bundle (or one from "Trusting an internal CA" in [launchers.md](launchers.md)). With Playwright's `page.route("**/*", handler)`, the handler fetches `route.request.url` with `urllib.request` and an `ssl` context made from that bundle, and answers with `route.fulfill(status=..., headers=..., body=...)`. Don't turn off certificate checks instead (`ignore_https_errors=True`) unless the user agrees. Check the installed Playwright's docs for the exact API.

`playwright install-deps` needs root, which a session doesn't have. If Chromium fails to start for missing shared libraries, download the `.deb` packages it names (`apt-get download <pkg>`, which needs no root), extract them with `dpkg -x <pkg>.deb <dir>`, and put the library folders on `LD_LIBRARY_PATH` for the test process.
