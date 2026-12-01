<h1 align="center">AutoOps Bastion</h1>

<p align="center">An open-source bastion host that governs who can reach which machine, with which account, and which commands</p>

<p align="center">
  <a href="../../LICENSE"><img src="https://img.shields.io/github/license/sywdn-001/AutoOps?color=blue" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/tests-793%20passed-brightgreen" alt="Backend tests: 793 passed">
  <img src="https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white" alt="Python 3.13">
  <img src="https://img.shields.io/badge/Flask-3.1-000000?logo=flask&logoColor=white" alt="Flask 3.1">
  <img src="https://img.shields.io/badge/React%2019%20%2B%20Ant%20Design%206-61DAFB?logo=react&logoColor=white" alt="React 19 + Ant Design 6">
  <img src="https://img.shields.io/github/last-commit/sywdn-001/AutoOps" alt="Last commit">
</p>

<p align="center">
  <a href="../../README.md">中文</a> · <b>English</b>
</p>

> **Nice to meet you, stranger!** I'm an eighth-grade student in Xinjiang, China. My English and my
> code are still a work in progress — if anything in this project README reads awkwardly, please bear
> with me (and tell me if you can).
>
> **很高兴认识你，陌生人！** 我是一名初二学生，在中国新疆读初中。英语和写的代码都还在慢慢练，
> 这份项目说明的英文版里要是有写得不够好的地方，请大家多多谅解，也欢迎直接指正。

> **About this project**: this repository is built **by a human and an AI working together** — the human
> sets the requirements, makes the trade-offs and accepts the result, while the code is written, gated
> and verified on real machines by both. You will find hand-written implementations next to
> AI-assisted ones, refactors and debugging. So that either of us can pick up a file quickly, every
> source file starts with an **AI-generated file summary** describing what the file is responsible for,
> which modules it talks to, and which traps it already knows about — you can understand any file before
> deciding to change it. Coverage is a measured 100% across the 147 files we build together
> (`bastion-backend/app`, `bastion-backend/tools`, `bastion-backend/tests`,
> `ant-design-pro/src/pages/bastion`, `ant-design-pro/src/components/Bastion`,
> `ant-design-pro/src/services/bastion`, plus the shell files adapted here: `src/app.tsx`,
> `src/app.test.tsx`). The leftover upstream `ant-design-pro` template pages and locale bundles are
> untouched.

## Features

- **Identity and access audit** — users, roles, hosts, host accounts and grants are all stored per row: who may reach which machine, with which account, and whether they can open a web terminal or only review recordings afterwards.
- **Command-level policy control** — describe what may and may not be typed with regexes and risk levels; high-risk commands can require an administrator to confirm on the spot, and both allows and denials are audited.
- **SSH gateway** — `ssh -p 2222 <bastion-account>@<host>` drops you into an audited shell that lists only the machines you are allowed to reach, and records every command and its output.
- **Web terminal (Linux / Windows)** — SSH and WinRM straight from the browser, no local client; `cls` clears locally inside a WinRM session and early keystrokes are not lost.
- **Windows Remote Desktop (WebRDP)** — open RDP in the browser, including the forced-SSL fallback for legacy systems (Server 2003 / XP); recordings stream while they happen, so a forcibly closed window loses nothing.
- **RDP gateway (point `mstsc` at the bastion)** — Windows' built-in Remote Desktop client connects to the bastion on **4489**; after signing in with a bastion account the gateway draws a "hosts you may reach" menu *inside the session* (arrow keys, Enter or mouse), then acts as the RDP client towards the target and streams its desktop into that session. The target credential never leaves the bastion process, and using it writes an `rdp_credential_reveal` audit entry. See [rdp-gateway.en.md](rdp-gateway.en.md).
- **SFTP file manager** — browse, upload, download, rename, delete, chmod and archive, all under the same grants and policies as the terminal.
- **AI operations assistant** — describe a task in natural language; the channel is picked per host endpoint (Linux → SSH, Windows → WinRM), sensitive actions require the administrator password, and every tool call is audited.

- **Bilingual UI (Chinese / English, English is complete)**: switch from the globe button in the header —
  every page, menu, table header, form validation message, hint and AI suggestion has an English version
  (the switch takes effect immediately). Every screenshot in this document is taken from the English UI.

## Screenshots

> Nothing here is mocked up: `bastion-backend/tools/i18n_shots.py` drives a real Chrome (over CDP), switches the UI to **English** (`umi_locale=en-US`), signs in to the local service, actually connects to the demo target and to `win-75`, and shoots each page — so every image below is the real English interface. Re-run `python -u tools/i18n_shots.py --only readme` after a change to refresh them. Click an image for the full-size file.

<table align="center">
  <tr>
    <td align="center" width="50%">
      <a href="../screenshots/en/dashboard.png"><img src="../screenshots/en/dashboard.png" width="100%" alt="Dashboard" /></a>
      <br /><sub><b>Dashboard</b> — assets, live sessions, risk and recent audit at a glance</sub>
    </td>
    <td align="center" width="50%">
      <a href="../screenshots/en/multiproto-launcher.png"><img src="../screenshots/en/multiproto-launcher.png" width="100%" alt="Web terminal launcher" /></a>
      <br /><sub><b>Web terminal launcher</b> — one row per host, one button per permitted protocol</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="../screenshots/en/multiproto-hosts-list.png"><img src="../screenshots/en/multiproto-hosts-list.png" width="100%" alt="Host list" /></a>
      <br /><sub><b>Host list</b> — one machine with several protocol endpoints; same-address records merge in one click</sub>
    </td>
    <td align="center" width="50%">
      <a href="../screenshots/en/web-rdp-win75.png"><img src="../screenshots/en/web-rdp-win75.png" width="100%" alt="Windows Remote Desktop" /></a>
      <br /><sub><b>Windows Remote Desktop</b> — a real WebRDP session to <code>win-75</code>, recording in progress</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="../screenshots/en/file-manager.png"><img src="../screenshots/en/file-manager.png" width="100%" alt="SFTP file manager" /></a>
      <br /><sub><b>SFTP file manager</b> — browse, upload, download, chmod; same grants and policies as the terminal</sub>
    </td>
    <td align="center" width="50%">
      <a href="../screenshots/en/ai-console.png"><img src="../screenshots/en/ai-console.png" width="100%" alt="AI operations assistant" /></a>
      <br /><sub><b>AI operations assistant</b> — plain-language requests, with an admin confirmation for sensitive tools</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="../screenshots/en/ssh-gateway.png"><img src="../screenshots/en/ssh-gateway.png" width="100%" alt="SSH gateway" /></a>
      <br /><sub><b>SSH gateway</b> — one <code>ssh -p 2222</code> entry point; after signing in, the menu only lists the hosts you may reach</sub>
    </td>
    <td align="center" width="50%">
      <a href="../screenshots/en/audit-chain-detail.png"><img src="../screenshots/en/audit-chain-detail.png" width="100%" alt="Tamper-evident audit" /></a>
      <br /><sub><b>Tamper-evident audit</b> — a hash chain over command logs; editing one entry shows up immediately</sub>
    </td>
  </tr>
</table>

> All 40+ real-machine screenshots live in [`docs/screenshots/`](../screenshots/); each one maps to an entry under “Verification” below.


## Quick Start

All you need is **Python ≥ 3.11** (3.13 in development) and **Node ≥ 20** (only to build the frontend). Every piece of data stays in local files — no external database required.

```bash
# 1) Backend: first start creates the database, three keys and the admin admin / admin123
cd bastion-backend
python -m pip install -r requirements.txt
Copy-Item .env.example .env      # optional: fill DEEPSEEK_API_KEY to enable AI Ops (cp on Linux/macOS)
python run.py

# 2) Frontend (in a second terminal)
cd ant-design-pro
npm install
npm run dev            # dev server on http://localhost:8000, /api and /socket.io already proxied
```

| Entry point | Address |
| --- | --- |
| Admin UI | `http://127.0.0.1:8000` (production: `http://<server-ip>:5000`) |
| API / health check | `http://127.0.0.1:5000/api/health` |
| SSH gateway | `ssh -p 2222 <bastion-account>@<server-ip>` |
| Default administrator | `admin` / `admin123` (**forced password change on first login**) |

> No Linux box at hand? `python tools/demo_ssh_target.py` starts a fake Linux with a **real SSH protocol stack** (`127.0.0.1:2200`, account `root` / `s3cret`). Add it as an asset to walk through the web terminal, the SSH gateway, command policy denials and audit storage. For production run `npm run build`; the backend serves the resulting `dist/` on its own port.

## Deploy to Production (Linux)

Requirements: **Ubuntu 22.04+ / Debian 12+ / RHEL 9+**, Python ≥ 3.11, Node ≥ 20 (frontend build only), and two open ports: **5000** (web/API) and **2222** (SSH gateway). Create a dedicated system account:

```bash
sudo useradd -r -m -d /opt/autoops -s /bin/bash bastion
sudo -iu bastion git clone git@github.com:sywdn-001/AutoOps.git /opt/autoops/app
```

**1) Backend dependencies (virtualenv)**

```bash
cd /opt/autoops/app/bastion-backend
python3 -m venv .venv
.venv/bin/python -m pip install -U pip
.venv/bin/python -m pip install -r requirements.txt
```

**2) Frontend build** (served by the backend on the same port — no extra web server needed)

```bash
cd /opt/autoops/app/ant-design-pro
npm ci
npm run build          # produces dist/, mounted automatically at backend start
```

**3) Production settings** (environment variables — put them in the systemd unit or `/etc/autoops.env`)

| Variable | Default | Purpose |
| --- | --- | --- |
| `BASTION_HOST` / `BASTION_PORT` | `0.0.0.0` / `5000` | Web and API listen address and port |
| `BASTION_GATEWAY_HOST` / `BASTION_GATEWAY_PORT` | `0.0.0.0` / `2222` | SSH gateway address and port (`BASTION_GATEWAY_ENABLED=0` disables it) |
| `BASTION_ADMIN_USERNAME` / `BASTION_ADMIN_PASSWORD` | `admin` / `admin123` | Administrator created on first start — **change before going live** (the UI also forces a change) |
| `BASTION_INSTANCE_DIR` | `bastion-backend/instance` | Data directory: SQLite database, the three keys, session recordings |
| `BASTION_DB_URI` | `sqlite:///<INSTANCE_DIR>/bastion.db` | Point at PostgreSQL etc. (bring your own driver) |
| `BASTION_SECRET_KEY` / `BASTION_JWT_SECRET` / `BASTION_FERNET_KEY` | randomly generated on first start | Session signing, JWT, asset-secret encryption; **multi-instance deployments must share one set** |
| `BASTION_SERVE_FRONTEND` / `BASTION_FRONTEND_DIST` | `1` / auto-detected `ant-design-pro/dist` | Disable static serving or point elsewhere |
| `BASTION_TOKEN_HOURS` | `12` | Login token lifetime (hours) |
| `BASTION_LOGIN_MAX_FAILURES` / `BASTION_LOGIN_LOCK_MINUTES` | `5` / `15` | Failed-login lockout policy |
| `BASTION_SESSION_IDLE_TIMEOUT` | `1800` | Session idle limit (seconds) |
| `BASTION_COMMAND_TIMEOUT` / `BASTION_MAX_OUTPUT_BYTES` | `60` / `262144` | Per-command timeout and output truncation |
| `BASTION_GATEWAY_MAX_SESSIONS` | `5` | Concurrent gateway sessions per user |
| `DEEPSEEK_API_KEY` / `DEEPSEEK_BASE_URL` / `AI_MODEL` | empty / `https://api.deepseek.com` / `deepseek-flash` | Model credentials for the AI assistant (`AI_ENABLED=0` turns it off) |
| `BASTION_CORS_ORIGINS` | `*` | Tighten to your frontend origin when deploying separately |

**4) Run under systemd** (`/etc/systemd/system/autoops.service`)

```ini
[Unit]
Description=AutoOps Bastion
After=network-online.target

[Service]
User=bastion
WorkingDirectory=/opt/autoops/app/bastion-backend
EnvironmentFile=/etc/autoops.env
ExecStart=/opt/autoops/app/bastion-backend/.venv/bin/python run.py --host 0.0.0.0 --port 5000 --gateway-port 2222
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now autoops
sudo systemctl status autoops
curl -fsS http://127.0.0.1:5000/api/health      # {"success":true,...}
```

**5) Three things to do right after going live**

1. Open `http://<server-ip>:5000`, sign in as the initial administrator and **change the password immediately** (forced).
2. Tighten concurrency, idle timeout and command timeout under *System settings → System parameters*, and create roles and grants for your operators under *Identity & access* — do not use the super-admin account for daily work.
3. Back up exactly two things: `$BASTION_INSTANCE_DIR` (SQLite + three keys + recordings) and the `BASTION_SECRET_KEY` / `BASTION_JWT_SECRET` / `BASTION_FERNET_KEY` values in `.env`. **Lose the keys and the stored asset credentials can never be decrypted again.**

**6) Upgrade**

```bash
cd /opt/autoops/app
git pull
cd bastion-backend && .venv/bin/python -m pip install -r requirements.txt
cd ../ant-design-pro && npm ci && npm run build
sudo systemctl restart autoops
```

The schema is aligned additively by `ensure_schema()` at startup (including the multi-protocol endpoint backfill), so no migration script is needed and no data is dropped.

**7) HTTPS reverse proxy** (optional but recommended; **WebSocket passthrough is mandatory** — the web terminal depends on it)

```nginx
server {
    listen 443 ssl http2;
    server_name bastion.example.com;
    ssl_certificate     /etc/letsencrypt/live/bastion.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/bastion.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_read_timeout 3600s;      # the web terminal is a long-lived connection
    }
}
```

The SSH gateway is not HTTP: users connect with `ssh -p 2222 <account>@<server-ip>`. To use the standard port 22, forward it to 2222 with your firewall.

**⑧ Windows portable packages** (for targets that should not install Python or Node)

Push a `v*` tag and GitHub Actions publishes a stable release for you. **Pushing the `Dev` branch also publishes a "Dev nightly build" pre-release** — the version keeps the RC marker plus a date/run number (e.g. `v1.1.1-RC-nightly.20261016.42`, a fresh tag every time), and the release title, the notes banner and the bundled `README-FIRST.txt` all state that it is a development-branch nightly build meant only for trying new features and not for production.

Both channels ship one PyInstaller **onedir** portable package per architecture — Windows(Server) **x64 / x32**, with the frontend `dist/` already bundled and a double-clickable `start-autoops.bat` — plus the **source packages** `*-Source-Code.tar.gz` and `*-Source-Code.zip` (exported from the exact commit that was built) and `SHA256SUMS.txt`; stable releases additionally carry the Python 3.15.0 installers (x64/x32) from the Huawei Cloud mirror and the Node v26.11.1 x64 MSI from the Aliyun mirror (nightly builds skip those 150 MB and point at the latest stable release instead). The release notes are bilingual; see `.github/workflows/release.yml`.

To build one locally, **create a clean venv first** — do not build from your machine's global Python: PyInstaller looks for a hook for every importable package, which can turn into ten-plus minutes there:

```powershell
pwsh -File bastion-backend/packaging/build-local.ps1 -SkipFrontend -SmokeTest
```

The result lands in `bastion-backend/build/dist/AutoOps-Bastion/`. `-Zip` also produces a zip named like the CI artifacts, and `-SmokeTest` starts the bundle once on port 5080 with the gateway disabled and calls `/api/health` (your running 5000/2222 services are untouched).

## Docker deployment

The repository ships two container images — this **Linux container** (`Dockerfile` plus
`docker-compose.yml`) and a **Windows container** (`Dockerfile.windows`, next section) that keeps the
Windows-only features. In the Linux image the web UI is compiled inside the image with Node 22
(`node:22-bookworm-slim`), and the runtime is `python:3.13-slim-bookworm` with the built `dist/` copied in.
It runs on Docker Desktop (WSL2 backend), Linux servers and NAS boxes, and the host needs neither Python nor
Node.js. Check the engine first:

```bash
docker info --format '{{.OSType}}'      # should print: linux
```

Build from the repository root:

```bash
docker build -t autoops-bastion:latest .
```

Run it with a **named volume** — without the volume every new container starts empty and its data dies
with the container:

```bash
docker run -d --name autoops -p 5000:5000 -p 2222:2222 -p 4489:4489 \
  -v autoops-data:/app/data autoops-bastion:latest
```

`http://localhost:5000` serves the UI and the API; sign in as `admin` / `admin123` (the password change
is forced on first login). **5000** is the web UI and REST API, **2222** the SSH gateway
(`ssh -p 2222 <user>@<host>`), **4489** is reserved for the optional RDP gateway module. With Compose:

```bash
docker compose up -d --build
docker compose logs -f
docker compose down            # keeps the volume; down -v also deletes it and the data
```

Everything — SQLite database, keys, recordings, installed modules — lives in `/app/data`, so backing up
that volume backs up the whole installation. Note what this image cannot do: the Windows-only features
(WinRM targets, the ComputerUse host agent and the Rust RDP gateway module, whose
`bastion-rdp-gateway.exe` is a Windows binary) are not available, so port 4489 stays idle. SSH assets,
command/file policies, the four audit trails, session replay and the web UI all work normally. The full
chapter (prerequisites, environment variables, health checks, extension modules, upgrade, troubleshooting)
is in [manual.en.md · Deploy with Docker (Linux containers)](manual.en.md#deploy-with-docker-linux-containers).

## Docker deployment (Windows containers, full feature set)

The Linux image cannot run WinRM targets, the ComputerUse host agent or the RDP gateway;
`Dockerfile.windows` keeps them. It needs a Windows host with Windows containers enabled
(`docker info --format '{{.OSType}}'` prints `windows`); on **Windows 11 client hosts** every build and
run needs `--isolation=process`, because the default Hyper-V isolation fails with `Invalid Signature`.

```powershell
docker build --isolation=process -f Dockerfile.windows -t autoops-bastion:windows .   # + --build-arg BASE_REGISTRY=mcr.m.daocloud.io when mcr.microsoft.com is slow
docker run -d --name autoops-win --isolation=process -p 5000:5000 -p 2222:2222 -p 4489:4489 -v autoops-data:C:\data autoops-bastion:windows
docker compose -f docker-compose.windows.yml up -d --build
```

The build pulls one base image (`windows/servercore:ltsc2025`, about 5.6 GB) and fetches Node and Python from
nodejs.org and python.org, so no Docker Hub image is needed; the finished image is about 6 GB.
`--build-arg BASE_TAG=ltsc2022` is the fallback when `ltsc2025` does not match the host. Verified on
Windows 11 25H2 with `--isolation=process`: `healthy` 25 seconds after `docker run`, login
`admin`/`admin123`, the SSH gateway, module installs and the RDP gateway on 4489 all work. Data lives in
`C:\data`; the full chapter is
[manual.en.md · Deploy with Docker (Windows containers)](manual.en.md#deploy-with-docker-windows-containers).

## Usage

**1) Open an audited terminal in the browser** — *Web terminal* → pick a host and account → *Connect*; every command and its output lands in the audit trail.

```console
$ whoami
opsadmin
$ cat /etc/shadow
⛔ Blocked by command policy: matched the “no reading password files” rule (risk level high)
```

**2) Use the SSH gateway from the command line** — log in with your **bastion account**; the menu lists only the hosts you may reach:

```bash
ssh -p 2222 opsadmin@127.0.0.1
# Welcome opsadmin, available hosts:
#   1) e2e-demo-01   127.0.0.1:2200   Linux
# Choose host > 1
```

**3) Let the AI assistant run a command** — describe the task in *AI operations*; when the model calls `run_command` the channel is chosen per host endpoint, and sensitive actions ask for the administrator password:

```console
> show me the hostname and OS version of win-75
[Bastion] The AI requested 1 sensitive action; administrator confirmation required: run_command {"hostId": 5, ...}
Administrator password: ********
WIN-930NKGJCOED
Microsoft Windows Server 2025 Datacenter
```

**4) Verify the audit chain** — command, file and AI tool-call streams all carry `prev_hash` / `entry_hash`; recomputing offline exposes tampering:

```bash
cd bastion-backend
python tools/verify_audit_chain.py
# all three streams recomputed entry by entry → chain intact
```

## Tech Stack

| Layer | Choices |
| --- | --- |
| Backend | Python 3.13 · Flask 3.1 · Flask-SQLAlchemy / SQLAlchemy 2.0 · Flask-JWT-Extended · Flask-SocketIO (threading + simple-websocket) |
| Connectivity | paramiko (SSH / SFTP) · pywinrm (WinRM) · in-house RDP gateway (WebRDP, decoded in the browser) |
| Frontend | React 19 · Ant Design 6 · Ant Design Pro 6 / Umi Max 4 · Biome · TypeScript strict · vitest |
| Storage | SQLite by default (`BASTION_DB_URI` swaps in PostgreSQL etc.) · Fernet-encrypted asset secrets · file-based session recordings |

## Project Structure

```text
AutoOps/
├── bastion-backend/            # Backend: API + SSH gateway + web terminal + AI ops
│   ├── app/
│   │   ├── api/                # REST blueprints (auth, assets, grants, policies, audit, terminal, RDP…)
│   │   ├── gateway/            # SSH gateway (audited shell on port 2222)
│   │   ├── webterm/ terminal/  # Web terminal (Socket.IO events + sessions)
│   │   ├── files/              # SFTP file manager (service layer + policy)
│   │   ├── rdp/                # WebRDP gateway and recordings
│   │   ├── winrm/              # WinRM character sessions (Windows web terminal)
│   │   ├── ai/                 # AI assistant (tool registry + model client)
│   │   ├── models.py access.py session_service.py policy.py audit.py
│   │   └── schema_sync.py      # additive-only schema alignment at startup
│   ├── tests/                  # 793 test cases across 35 files
│   ├── tools/                  # demo target, three E2E suites, audit-chain verifier, screenshot generator
│   └── instance/               # runtime data (SQLite, keys, recordings) — gitignored
├── ant-design-pro/             # Frontend: Ant Design Pro 6 + Umi Max 4, all business pages rewritten
│   └── src/pages/bastion/      # Bastion pages (assets, terminals, files, RDP, audit…)
├── docs/
│   ├── 图文教程.md              # illustrated step-by-step tutorial (Chinese)
│   ├── 使用手册.md 审计与安全.md 需求对照.md 验证记录.md   (Chinese deep-dive pages)
│   ├── i18n/                   # English: this file, manual.en.md, tutorial.en.md
│   └── screenshots/            # 60+ real-machine screenshots (tutorial/ included)
├── LICENSE  README.md
```

## Configuration

**Command-line flags** (`python run.py --help`)

| Flag | Default | Purpose |
| --- | --- | --- |
| `--host` / `--port` | `0.0.0.0` / `5000` | Web and API listen address and port |
| `--gateway-host` / `--gateway-port` | `0.0.0.0` / `2222` | SSH gateway address and port |
| `--no-gateway` | off | Skip the SSH gateway for this run |
| `--debug` / `--log-level` | off / `info` | Debug mode and log level |
| `--reset-admin` | — | Reset the administrator password when locked out |

**Environment variables**: the complete list (**68 keys, every one with its default**) lives in [`bastion-backend/.env.example`](../../bastion-backend/.env.example) and covers the backend, the RDP extension module, the frontend proxy and the local verification scripts; the dozen you are most likely to touch in production are also in the table under [Deploy to Production §3](#deploy-to-production-linux).

```powershell
cd bastion-backend
Copy-Item .env.example .env      # Linux / macOS: cp .env.example .env
notepad .env                     # uncomment the lines you want, or add KEY=VALUE
python run.py                    # restart to apply (.env is read once at startup)
```

- **Changing one value is enough to run**: without a `.env` file everything stays at its default. The only value really worth filling in is `DEEPSEEK_API_KEY` — leave it empty and `/api/ai/chat` answers `400 AI_NOT_CONFIGURED` while every other feature keeps working.
- **Precedence**: real environment variables > `.env` > code defaults. Values set through the CLI, systemd `EnvironmentFile` or container env are never overwritten by `.env`, so production can be managed purely through systemd.
- **Let the keys generate themselves**: leave `BASTION_SECRET_KEY` / `BASTION_JWT_SECRET` / `BASTION_FERNET_KEY` / `BASTION_GATEWAY_HOST_KEY` empty and the first start writes them into `instance/`. Changing them later invalidates existing logins and makes stored asset credentials undecryptable.
- **Never commit `.env`**: it is already in `.gitignore`; `.env.example` is a template that stays commented out and holds no real credentials.
- To confirm what was loaded: the startup log prints the number of variables read from `.env`, and `GET /api/health` reports the gateway switch and port.

**Frontend dev proxy**: `config/proxy.ts` proxies `/api/` and `/socket.io/` (WebSocket included) to `http://127.0.0.1:5000`; override with `BASTION_API` when the backend runs elsewhere:

```bash
set BASTION_API=http://192.168.1.10:5000        # Windows
export BASTION_API=http://192.168.1.10:5000     # Linux / macOS
```

> Use `npm run dev` (`MOCK=none`). The template's `npm start` turns on Pro's mock server, which hijacks `/api/currentUser`, `/api/login/account` and friends.

## Security Notes

- Change the initial administrator password before going live and create dedicated roles for operators; never do daily work as the super administrator.
- The three keys (`BASTION_SECRET_KEY` / `BASTION_JWT_SECRET` / `BASTION_FERNET_KEY`) plus the `instance/` directory are the whole estate: **lose the keys and stored asset credentials can never be decrypted**; multi-instance deployments must share one set.
- Asset passwords, private keys and passphrases are stored Fernet-encrypted and only echoed back to callers holding `host:manage`.
- Web terminals, the file manager and AI tool calls are all audited, and the audit streams carry a hash chain verifiable offline with `tools/verify_audit_chain.py`.
- Deeper threat-model notes and the “super administrator admission exception” are documented in `docs/审计与安全.md` and `docs/使用手册.md` (Chinese).

## Verification

793 backend test cases, 195 frontend unit tests, plus four real-machine E2E suites:

```bash
cd bastion-backend && python -m pytest -q          # 793 passed (35 files)
python tools/live_e2e_check.py                     # 97 assertions: HTTP + Socket.IO + SSH gateway + SFTP + AI
python tools/ui_check.py                           # 21 assertions: real Chrome walkthrough of the admin UI
python tools/console_check.py                      # 33 assertions: real Chrome driving the terminal and file manager
cd ../ant-design-pro && npx biome check && npx tsc --noEmit && npx vitest run
```

The entry-by-entry verification log (criteria, commands, results and screenshots) is in
[docs/验证记录.md](../验证记录.md); requirement-by-requirement mapping in
[docs/需求对照.md](../需求对照.md); walkthroughs in [docs/使用手册.md](../使用手册.md);
audit pipeline and security notes in [docs/审计与安全.md](../审计与安全.md) (all Chinese).

## Documentation

> The Chinese document index links every doc; the RDP gateway has a dedicated bilingual pair:
> [../RDP网关.md](../RDP网关.md) (Chinese) · [rdp-gateway.en.md](rdp-gateway.en.md) (English).

**Start with the illustrated tutorial**: [tutorial.en.md](tutorial.en.md) — bring the service up,
onboard a host, grant access, open the web terminal, read the audit trail; all 18 steps carry a real
screenshot.

| Document | Chinese | What it covers |
| --- | --- | --- |
| [tutorial.en.md](tutorial.en.md) | [图文教程](../%E5%9B%BE%E6%96%87%E6%95%99%E7%A8%8B.md) | Illustrated step-by-step walkthrough |
| [manual.en.md](manual.en.md) | [使用手册](../%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C.md) | Field-by-field, page-by-page guide |
| [manual.en.md · Deploy with Docker (Windows containers)](manual.en.md#deploy-with-docker-windows-containers) | [使用手册](../%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C.md) | The Windows-container image: WinRM assets, the ComputerUse host agent and the RDP gateway inside one container |
| — | [审计与安全](../%E5%AE%A1%E8%AE%A1%E4%B8%8E%E5%AE%89%E5%85%A8.md) | Audit pipeline, hash chain, credential and key handling |
| — | [需求对照](../%E9%9C%80%E6%B1%82%E5%AF%B9%E7%85%A7.md) | Requirements mapped to implementation and evidence |
| — | [验证记录](../%E9%AA%8C%E8%AF%81%E8%AE%B0%E5%BD%95.md) | Gate and real-machine verification log, with screenshots |
| [pr-guide.en.md](pr-guide.en.md) | [提交PR指南](../%E6%8F%90%E4%BA%A4PR%E6%8C%87%E5%8D%97.md) | Read before opening a PR: branching, commit messages, which gates to run, how to write the description, self-check list |
| [issue-guide.en.md](issue-guide.en.md) | [提交Issue指南](../%E6%8F%90%E4%BA%A4Issue%E6%8C%87%E5%8D%97.md) | Read before filing an issue: which template to pick, how much environment and reproduction detail to include |
| **[Wiki manual](https://github.com/sywdn-001/AutoOps/wiki)** | 中英同页 | The same material split into 15 topic pages: install, quick start, assets, grants, policies, terminal and files, remote desktop, gateway, audit, AI assistant, settings, security, upgrade, FAQ, troubleshooting |

The complete index of every document is [docs/README.md](../README.md).

## Contributing

1. Fork, then branch off `main`; use `feat(scope): summary` / `fix(scope): summary` commit messages.
2. Before pushing: `cd bastion-backend && python -m pytest -q`; for frontend changes also run `npx biome check && npx tsc --noEmit && npm run build`.
3. New behaviour needs tests or E2E assertions, and the PR description must quote real output — “should be fine” is not accepted in this repository.
4. **Before opening a PR, read the [pull request guide](pr-guide.en.md)** (Chinese: [提交PR指南.md](../%E6%8F%90%E4%BA%A4PR%E6%8C%87%E5%8D%97.md)) — branching and commit messages, which gates to run, how to write the description, and what to check before submitting.
5. Found a bug, have an idea or a question? Read the [issue guide](issue-guide.en.md) first (Chinese: [提交Issue指南.md](../提交Issue指南.md)) — the repository ships matching issue templates.
6. Report security issues privately rather than in a public issue — supported versions, scope, timelines and safe harbor are in [SECURITY.md](../../SECURITY.md).

## License

MIT © 2026 [sywdn-001](https://github.com/sywdn-001). See [LICENSE](../../LICENSE) for details.
