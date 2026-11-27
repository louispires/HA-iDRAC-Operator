# AGENTS.md

Home Assistant add-on repository for controlling Dell PowerEdge fans/monitoring via iDRAC + `ipmitool`.
Overview and install steps: [README.md](README.md). Repo metadata for the HA store: [repository.yaml](repository.yaml).

## Repo shape: three independent add-on variants

Each top-level folder is a **complete, self-contained add-on**. Code is duplicated, not shared — there is no common package. A fix in one variant does **not** propagate; ask which variants to touch before editing more than one.

| Folder | slug | version | Model |
|---|---|---|---|
| [ha-idrac-controller](ha-idrac-controller/config.yaml) | `ha_idrac_controller` | `0.3.0` | Stable, single server, config from env vars, simple fan logic only |
| [ha-idrac-controller-dev](ha-idrac-controller-dev/config.yaml) | `ha_idrac_controller_development` | `0.1.0-dev.N` | Active development, multi-server, PID + curve fan modes |
| [ha-idrac-controller-multi-server](ha-idrac-controller-multi-server/config.yaml) | `ha_idrac_controller_multi_server` | `0.1.0-ms.N` | Near-copy of dev |

**Default target for new work is `ha-idrac-controller-dev/`** unless the user says otherwise.
Only the dev variant has a [changelog.md](ha-idrac-controller-dev/changelog.md).

## Non-negotiable: version bump per change

Home Assistant only offers an update when `version` in `<variant>/config.yaml` changes. Any functional edit must also:
1. Bump `version:` in that variant's `config.yaml` (dev uses `0.1.0-dev.N`, multi-server `0.1.0-ms.N`).
2. Add a dated entry at the **top** of [changelog.md](ha-idrac-controller-dev/changelog.md) (dev only), matching the existing `## <version> - YYYY-MM-DD` + emoji-bullet style.

## Adding/renaming a user option touches three files

Options flow `config.yaml` → `/data/options.json` (HA-generated) → `run.sh` → env var → `os.getenv` in Python. Miss a hop and the option silently stays at its default:
1. [config.yaml](ha-idrac-controller-dev/config.yaml) — add to **both** `options:` (default) and `schema:` (type, e.g. `int(0,100)`, `list(C|F)`, `password?`).
2. [run.sh](ha-idrac-controller-dev/run.sh) — add a `*_DEFAULT` var, a `jq -r` export in the `/data/options.json` branch, **and** the fallback `else` branch.
3. `app/main.py` — read via `os.getenv("NAME", default)`. Env vars are SCREAMING_SNAKE_CASE; JSON/config keys are snake_case.

`run.sh` uses plain `jq`, **not** bashio. It ends with `cd / && exec python3 -m app.main`, so `app/` must stay an importable package (`app/__init__.py`, relative imports like `from .ipmi_manager import IPMIManager`).

## Runtime state lives in `/data` (mapped `data:rw`)

| File | Writer | Reader |
|---|---|---|
| `options.json` | Home Assistant | `run.sh` |
| `servers_config.json` | `web_server.py` CRUD routes | `main.py` at startup |
| `current_status.json` | `ServerWorker` threads (under `status_lock`) | `web_server.py` dashboard |
| `pid_states.json` | `ServerWorker.cleanup()` | `ServerWorker._initialize()` |

The checked-in `data/servers_config.json` files are sample/dev fixtures — the real file is created at runtime inside the add-on.

Threading (dev/multi-server): main thread + daemon Flask thread + one daemon `ServerWorker` thread per enabled server. Guard shared dict access with `status_lock` and config file writes with `config_lock`.

## IPMI safety rules

`ipmi_manager.py` shells out to `ipmitool` with Dell-specific raw commands. Getting these wrong can leave fans stuck.

- `0x30 0x30 0x01 0x01` = hand control back to Dell dynamic; `0x30 0x30 0x01 0x00` then `0x30 0x30 0x02 0xff 0xHH` = manual percent.
- **Always revert to `apply_dell_fan_control_profile()` on shutdown/cleanup and on the critical-temp path.** Never add an early-return that can skip it.
- Every `ipmitool` call can fail or time out; helpers return `None` on failure and callers must null-check rather than assume data.
- iDRAC 6 vs 7+ report sensors differently (e.g. power as `System Level` vs `Pwr Consumption`) — extend the regexes in `parse_*` rather than replacing them.

## MQTT conventions (Home Assistant discovery)

- Base topic: `ha_idrac_controller/{sanitized_alias}`; availability/LWT `{base}/status` (`online`/`offline`, retained).
- Discovery config: `homeassistant/{component}/{unique_id}/config`, retained. `unique_id` = `{device_id}_{slug}`.
- Aliases and sensor names are sanitized with a regex to `[a-zA-Z0-9_-]` before use in topics/ids. Reuse the existing sanitizer — changing it renames every entity in users' HA instances.

## Credentials

iDRAC usernames/passwords are stored in plaintext in `/data/servers_config.json`; `master_encryption_key` exists in the schema but encryption is **not implemented**. Never log passwords, never echo them from `run.sh`, and don't render them back into HTML templates.

## Building and validating

There is no CI, no test suite, and no local build script. Home Assistant builds the image from each variant's [Dockerfile](ha-idrac-controller-dev/Dockerfile) (`python:3.11-slim-bookworm`, installs `ipmitool`/`bash`/`jq`); `build.json` carries no per-arch overrides. `arch` is `aarch64` + `amd64` only.

The app cannot run on a dev workstation (needs `ipmitool` and real iDRAC hardware). Before handing work back:
- `python -m py_compile` the changed modules, or `docker build <variant>/` if Docker is available.
- Pin any new Python dependency in `<variant>/app/requirements.txt` (currently Flask 3.0.3, paho-mqtt 2.1.0).
- Keep Flask routes/templates in sync — the UI is served through HA **ingress** on port `8099` with no Flask-side auth.

## Logging style

Plain `print(f"[{LEVEL}] [{alias}] message", flush=True)` — no `logging` module. `flush=True` is required for output to reach HA add-on logs. Respect the `log_level` option instead of adding unconditional debug prints.
