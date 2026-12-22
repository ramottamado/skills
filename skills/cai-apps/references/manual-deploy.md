# Deploying into a separate project

`cai_apps.py deploy` (code in `cai_deploy.py` and `cai_package.py`, launcher in `launcher_template.py`, all next to `cai_apps.py`) packages an app and deploys it into a **separate, private project**, so the app's secrets are out of reach of the agent and of the source project's contributors. The user runs it, with their own API key, and types the secrets. The agent writes and tests the code, then gives the user the command.

## Why a separate project

- Any contributor of a project can read its apps' environment variables, and any member, even a viewer, can read the project's variables in full (`GET /api/v2/projects/{id}`).
- Anyone who can edit a project's files can make an app print any secret it uses: the app runs the project's files with the run-as account's API key. An agent session in the project is such a contributor.
- So the only real boundary is a project that the agent and the other contributors are not members of. The target project gets a **packaged bundle**, not the source, and nobody edits its files.

Rules that keep that boundary:

- **Never run `deploy` (or `--update-env`) yourself.** Give the user the command. It prompts on the terminal, and the secrets it asks for must not pass through the agent. `--package-only` asks for no secrets and touches no API, so the agent may run it to check the bundle.
- **Keep the target project's members to the user plus, optionally, one dedicated machine user** for run-as. Every member can read the app's variables. `deploy` lists them before it changes anything.
- **Don't run the app as a machine user that apps in the source project also run as.** Those apps' code is editable by the source project's contributors, which reopens the path.

## Commands

Run from a CAI session (it needs `CDSW_DOMAIN` and `CDSW_APIV2_KEY`; the session's own project doesn't matter):

```bash
uv run --script cai_apps.py deploy [SOURCE]                          # package, pick a project, upload, create or redeploy
uv run --script cai_apps.py deploy [SOURCE] --package-only OUT       # only the bundle and launcher, into an empty OUT
uv run --script cai_apps.py deploy [SOURCE] --wheel PATH             # python: deploy a built wheel, such as a release asset
uv run --script cai_apps.py deploy [SOURCE] --update-env NAME ...    # set variables (asked hidden), restart; no upload
uv run --script cai_apps.py deploy [SOURCE] --manifest FILE
```

`SOURCE` defaults to the current folder. The app definition comes from `--manifest`, else `SOURCE/deploy/apps.manual.json` (the record of the last deploy), else `SOURCE/deploy/apps.json` (the usual manifest, see [apps.example.json](apps.example.json)), else a few questions. A manifest with several apps asks which one.

## What a run does

1. **Confirm the settings.** It shows the app definition it read and asks `Use these settings?`. On `n` it asks for each one (subdomain, name, cpu, memory, `runtime_match`, `bypass_authentication`, each manifest variable). A changed variable is recorded as the literal value.
2. **Package** so the target project needs no source:

   | Kind | Detected by | Bundle | The launcher, on first start |
   |---|---|---|---|
   | python | `pyproject.toml` (needs `uv.lock`) | the app wheel (built from SOURCE, or the `--wheel` given), hash-pinned `requirements.txt` (`uv export`), every dependency as a wheel for the runtime's Python and `manylinux` x86_64, and the `manylinux` x86_64 uv wheel of the local uv's version | unpacks `uv` from that wheel into `apps/<subdomain>/uv/<version>/` after checking its sha256, then installs the app wheel as a uv tool, offline, from the uploaded wheels |
   | java | `pom.xml`, `build.gradle(.kts)` | the jar you built | installs SDKMAN and the JDK chosen at packaging, unless `JAVA_HOME` is set |
   | node | `package.json` (needs `package-lock.json`) | a tarball with production `node_modules` (`npm ci --omit=dev`, run with the same Node.js build the app will use) | downloads that Node.js build and checks its sha256, unless `NODE_HOME` is set |
   | other | anything else | a tarball of the folder plus a start command | unpacks it and runs the command with bash |

   **What gets packaged.** Without `--wheel`, the bundle comes from the working tree. If SOURCE is a git checkout with uncommitted or untracked changes (`git status` of SOURCE), it lists them and asks `Package it anyway?` (default no), because the bundle then matches no commit. `--wheel PATH` (python only) skips `uv build` and packages that wheel: its project name must match `pyproject.toml`, a static `version` that differs asks first, and the dependencies still come from SOURCE's `uv.lock`. A build from a clean checkout of a release tag was byte-identical to the release wheel, so `--wheel` is about choosing the artifact, not about a broken build.

   Tarballs leave out `.git`, `.venv`, `node_modules` (node rebuilds it), `__pycache__`, `keytabs`, `.env*`, `*.pem`, `*.key` and `*.keytab`, and the file list is shown for confirmation. `npm pack` is unsuitable: it drops the lockfile and the dependencies.
3. **Launcher**: `launcher.py`, rendered from [launcher_template.py](../scripts/launcher_template.py) with the app's values, following the rules in [launchers.md](launchers.md): a fixed root (`PROJECT_ROOT`, never `__file__`), `[launcher]` log lines, the program in the foreground with its exit status, only the program's port variable set from `CDSW_APP_PORT`, and a fail-fast check of the variables it can't start without. It reinstalls the bundle only when the bundle's digest changes.
4. **Project**: a new private one, or an existing one (the record's is the default). It lists the members and asks before going on.
5. **Run-as (optional)**: a machine user's username. It's added to the project with Operator access if needed, and its numeric id comes from the project's machine users.
6. **Existing app, before anything is uploaded**: if the subdomain already exists, it lists how the confirmed settings differ from the app's (name, description, cpu, memory, runtime, `bypass_authentication`, run-as, the manifest's variables) and asks to apply them. See "Redeploys" below.
7. **Changed subdomain, before anything is uploaded**: see "Moving an app to another subdomain" below.
8. **Upload** to `apps/<subdomain>/` in the target project.
9. **Create** the app (which starts it) with the manifest's variables plus the ones the user types, or apply the changes and restart the existing one (a failed one is stopped first). Typed values are hidden, never in argv or on disk. Names that look secret (`*_PASSWORD`, `*_KEY`, `*_TOKEN`, `*_SECRET`) are asked twice, because a typo in a hidden value can't be seen. In the first real deploy, one broke the app's database login.
10. **Record** the deploy in `SOURCE/deploy/apps.manual.json` (below), and print the status and URL.

`--update-env NAME ...` asks for each value (hidden, twice for secrets), merges them into the app's current environment, sends one `PATCH` and restarts the app. A redeploy deliberately leaves typed variables alone.

### Redeploys

- **name, description, cpu, memory:** compared directly.
- **runtime:** kept while it still matches `runtime_match`, otherwise the newest enabled match.
- **`bypass_authentication`:** turning it on asks for the subdomain to be typed.
- **run-as:** changed only to a named machine user. An empty answer keeps the current one, with a note.
- **variables:** only the manifest's are compared, and they're merged into the app's own, so the variables typed at create (the secrets) stay. Secret-looking names show as `<set>` or `changed`, never as values.

On `y` it sends one `PATCH` (`environment` as the merged JSON string), reads the app back and warns about any field that didn't change, because a `PATCH` may silently ignore a value. Then it uploads and restarts. On `n` it stops with nothing uploaded or changed. With no differences it only updates the code.

`uv tool install --force` replaces a wheel of the same version, so apps don't need a version bump per deploy: the launcher reinstalls whenever the bundle's digest changes.

### Moving an app to another subdomain

A changed subdomain makes a new app. Once the project is chosen, if an app runs under the old subdomain, it asks `(k)eep <old> running, or (d)elete it once <new> runs [k]`:

- **keep** (the default): both apps stay, and the record lists both. The next run asks which one.
- **delete**: the old subdomain must be typed to confirm. The old app is deleted only after the new one reaches `APPLICATION_RUNNING`. If the new one fails, the old one stays and the script says so. Its record entry is dropped; its uploaded files stay in the project.
- **For a new app** it also offers to copy the old app's variables (secrets included, never shown; the manifest's own values win).
- Changing the subdomain back at the confirmation cancels all of this.

Renaming in place (`PATCH` of `subdomain` and the launcher path) was left out: it breaks the old URL at once, like deleting, but without the overlap.

## The deploy record

`SOURCE/deploy/apps.manual.json` keeps the manifest's shape, so it is itself a manifest that later runs read. Commit it: it holds no secret values.

```json
{
  "_comment": "Written by cai_apps.py deploy after each deploy ...",
  "runtime_match": "pbj-workbench-python3.12-standard",
  "apps": [{
    "name": "My Service", "subdomain": "my-service", "script": "apps/my-service/launcher.py",
    "cpu": 1, "memory": 2, "description": "...", "bypass_authentication": false,
    "env": {"DB_HOST": "${DB_HOST:-db.example}", "CDSW_APP_POLLING_ENDPOINT": "/health"},
    "manual_deploy": {
      "project": "My Service", "run_as_user": "svc_my_service",
      "kind": "python", "entry": "my-service", "python_version": "3.12",
      "required": ["DB_HOST", "DB_PASSWORD"], "prompted_env": ["DB_PASSWORD"],
      "version": "1.4.0", "wheel": "my_service-1.4.0-py3-none-any.whl", "wheel_sha256": "c446e0d8…",
      "uv_version": "0.13.6", "source_commit": "e795ca6d…", "source_dirty": false
    }
  }]
}
```

- `env` keeps the `${VAR:-default}` templates, not the filled values.
- `script` is relative to the **target** project's root.
- `prompted_env` holds only the names of the variables typed at deploy.
- `version`, `wheel`, `wheel_sha256` and `uv_version` (python) and `source_commit` and `source_dirty` (any kind, when SOURCE is a git checkout) say what was deployed. `source_dirty: true` means the bundle came from a tree with changes, so no commit reproduces it. With `--wheel`, `source_commit` is the tree that supplied `uv.lock`, and `wheel_sha256` identifies the wheel itself.
- `manual_deploy` also has `start`, `port_var`, `java_major`, `java_sdk` and `node_major` when they apply. `create` ignores the block.

## Facts that cost time to learn

API v2, tested on version 26.06.13. Check the workbench's own `swagger.json` for the version you're on (see SKILL.md).

| Call | Finding |
|---|---|
| `POST /projects` | `template: "local"`, documented as an empty project, fails within ~50 ms (`creation_status: failure`). `template: "blank"` works and gives a project with one `.gitignore`. |
| `POST /projects/{id}/files` | The multipart **field name is the destination path** (relative to `/home/cdsw`). Folders are created as needed. |
| same | An **empty file is refused**: HTTP 400 `failed to write file '<path>': rpc error: code = Unknown desc = EOF`. A Python app with no runtime dependencies gets a `requirements.txt` holding only a comment, and the script stops before it creates a project if the bundle has any other empty file. |
| same | An upload **never overwrites**: to an existing path it saves `name(1).ext` and keeps the old file. Delete first, then check for `(n)` copies (the script does both). |
| `GET`/`DELETE /projects/{id}/files/{path}` | `{path}` takes `/` raw or as `%2F`. The project root lists as `.`; `%2F` alone answers 301. A missing folder is an HTTP error. |
| `PUT /projects/{id}/collaborators/{username}` | `{"permission": "operator"}` adds a machine user so it can be `run_as`. `GET /projects/{id}/machineusers` then gives its numeric `user_id`. |
| `POST /projects/{id}/applications` | Starts the app at once, so the environment must be complete in the create request. Without `run_as` the app runs as its creator. |
| `:restart` | On an app in `APPLICATION_FAILED`: 404 "job run … is not running". `:stop` it first. |
| `…/files/{path}:download` | A **`POST`**, not a `GET` (a `GET` answers 404). It returns the file's bytes. |

Why the standard library and not `cmlapi`: `cmlapi` reaches a session through a runtime add-on on its `PYTHONPATH`, which `python -I` and `uv run --script` don't see. The client the workbench serves (`https://$CDSW_DOMAIN/api/v2/python.tar.gz`) needs `uv run --with <url> --native-tls` on every run. And its `upload_file` can't place a file in a folder: it always sends the field name `file` with the file's base name, so `x/y/file.txt` lands at the project root as `file.txt`.

Runtime facts the launcher relies on:

- **`/etc/pip.conf` in the runtime image sets `install.user = true`** (and `break-system-packages`). A launcher that creates a venv and runs its pip fails with "Can not perform a '--user' install". uv doesn't read pip's config. Other launchers need `PIP_CONFIG_FILE=/dev/null` or `PIP_USER=0`.
- **uv is not in the runtime image.** A project has one only if something installed it in `~/.local/bin`. The launcher doesn't use that one: it uses the uv uploaded with the bundle (the local uv's version, the `manylinux` x86_64 wheel, its sha256 written into the launcher), unpacked once into `apps/<subdomain>/uv/<version>/uv`. Every start uses the same uv, and nothing comes from PyPI at start. A wheel whose sha256 differs stops the launcher. The wheel adds about 17 MB to the upload.
- **Python**: `uv tool install --force --offline --no-index --find-links <wheelhouse> --constraints requirements.txt --python <runtime python3> <app wheel>`, with `UV_TOOL_DIR` and `UV_TOOL_BIN_DIR` inside the app folder. Then it runs `<tool dir>/<pkg>/bin/<entry>`, as in "Running a packaged app (wheel)" in [launchers.md](launchers.md).
- **Java**: the runtimes have no suitable JDK. SDKMAN installs with `https://get.sdkman.io?rcupdate=false` (no shell rc edits), with `sdkman_auto_answer=true` and `sdkman_colour_enable=false` in `etc/config`, then `sdk install java <id>`. Identifiers include the build, such as `21.0.13.1+2-tem`. `JAVA_HOME` in the app environment overrides it.
- **Node.js**: the official `node-vX-linux-x64.tar.xz`, with the version and sha256 recorded at packaging (from `index.json` and `SHASUMS256.txt`). `NODE_HOME` overrides it.
- **First-start downloads vs. health checks**: a JDK is ~200 MB, and downloads from GitHub release assets were throttled at times (~150 KB/s). Meanwhile the app doesn't listen, so the health check fails and CAI may restart it. SDKMAN resumes its partial download across restarts, but slowly. Install the JDK once from a session in the target project (`sdk install java <id>`), or set `JAVA_HOME`.

## Verified on CAI

An end-to-end run on 26.06.13 passed every step, with an "other" app (a tarball and a start command) run as a dedicated machine user:

- `--package-only`, with `.env` left out of the tarball
- the first deploy into a new private project, with a typed secret that reaches the app and stays out of the record
- a redeploy from the record, with new code and a changed variable, keeping the typed secret
- `--update-env`
- moving the app to another subdomain, deleting the old app and copying its variables

## Not yet verified

Tell the user when a deploy relies on one of these:

- the final unpack step of `sdk install java` on CAI (download and resume were verified, and a JVM run from the launcher was verified with a JDK via `JAVA_HOME`)
- a Node.js app deployed to CAI (verified end to end only with a local fake root)
- the Python path was verified on CAI once, with a real app, including run-as a dedicated machine user
- the pinned uv unpacked from the uploaded wheel on CAI (unpacking, the sha256 check and the offline install were verified locally with only `python3` on `PATH`)
- `--wheel` and the record's `source_commit`, `source_dirty` and `wheel_sha256` in a real deploy (verified with `--package-only` and the record writer)
- a Python app with no runtime dependencies on CAI: its `requirements.txt` holds only a comment, and it builds and installs offline locally, but its upload and start on CAI are untested
