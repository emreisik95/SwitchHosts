# SwitchHosts CLI & HTTP API

`swh` is a thin shell wrapper around the SwitchHosts **local HTTP API**, so
you can drive host switching from scripts, CI, shell aliases, or other tools.

## Enable the API

Preferences → **Advanced** → turn on **HTTP API**. It binds to
`127.0.0.1:50761` (local only) or `0.0.0.0:50761` if you disable
"only local". The port is fixed at `50761`.

## CLI

Put `cli/swh` on your `PATH` (it needs `bash` + `curl`; `jq` optional for
tabular output):

```bash
install -m 0755 cli/swh /usr/local/bin/swh
```

```text
swh list                 List all profiles (id  on  type  title)
swh current              List currently-enabled profiles
swh enable <id>          Enable a profile (idempotent)
swh disable <id>         Disable a profile (idempotent)
swh toggle <id>          Flip a profile's enabled state
swh system               Print the current system hosts file
swh ping                 Health check
```

Environment overrides: `SWH_HOST` (default `127.0.0.1`), `SWH_PORT`
(default `50761`), `SWH_TOKEN` (sent as `Authorization: Bearer …`).

Example:

```bash
# enable a profile by id, then confirm it's active
swh enable 1f2e3d4c-...
swh current
```

## HTTP API reference

| Method | Path                    | Response |
|--------|-------------------------|----------|
| GET    | `/`                     | `Hello SwitchHosts!` (health) |
| GET    | `/remote-test`          | `# remote-test\n# <timestamp>` |
| GET    | `/api/list`             | `{success, data: [entry, …]}` — full tree, flattened |
| GET    | `/api/current`          | `{success, data: [entry, …]}` — only `on == true` |
| GET    | `/api/system-hosts`     | current system hosts file, plain text |
| GET    | `/api/toggle?id=<id>`   | `ok` / `bad id.` / `not found.` — flips state |
| GET    | `/api/enable?id=<id>`   | `ok` / `bad id.` / `not found.` — forces on |
| GET    | `/api/disable?id=<id>`  | `ok` / `bad id.` / `not found.` — forces off |

`toggle` / `enable` / `disable` broadcast to the running app, which applies
the change through the normal pipeline — including `choice_mode` and folder
cascade semantics, and the OS auth prompt when writing the system hosts file.

Raw `curl`:

```bash
curl http://127.0.0.1:50761/api/list
curl 'http://127.0.0.1:50761/api/enable?id=abc123'
curl http://127.0.0.1:50761/api/system-hosts
```
