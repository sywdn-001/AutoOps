# AutoOps Bastion — User Manual

> 中文版：[使用手册](../%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C.md)

> **Nice to meet you, stranger!** I'm an eighth-grade student in Xinjiang, China. My English and my
> code are still a work in progress — if any part of this user manual reads awkwardly, please bear
> with me (and tell me if you can).
>
> **很高兴认识你，陌生人！** 我是一名初二学生，在中国新疆读初中。英语和写的代码都还在慢慢练，
> 这份使用手册的英文版里要是有哪一段读着别扭、或者和实际界面不一致的地方，请大家多多谅解，
> 也欢迎直接指正。

---

# II·V. The admission exception for the "super administrator"

The bastion lets traffic through strictly according to the grant table by default. But a **super administrator** (`is_superuser`, i.e. the built-in `admin` role) can also see and connect to "enabled hosts" in the web terminal and the SSH gateway **without any grant record at all** — otherwise, on a freshly deployed environment, the very first thing an administrator would do is get locked out by their own product.

The exception is **controlled**: it loosens only "whether you can get in", not "what you can do":

- It applies to `is_superuser` only; `ops`/`viewer` still cannot see any host without a grant (`tests/test_access.py::test_regular_user_still_requires_grant` guards this line).
- Sessions are **still persisted** as usual (`source=web`/`gateway`), every command and its output is **still recorded**, and command policies are **still enforced** according to the system default policy.
- The temporary grant is not persisted (it never pollutes the grant table; the session record's `grant_id` is empty), and it never lends another account to the administrator (`test_superuser_never_borrows_account_from_another_host`).
- If a host has no usable asset account, the admission check rejects outright with "该主机下没有可用账号，请联系管理员配置资产账号" ("this host has no usable account — ask an administrator to configure an asset account"), so nobody is sent off to connect for nothing.

---

# III. Usage flows

## Administrator: first configure "who may touch what"

1. **Asset management** → host list: add a host (name / address / port / group / OS type), then add **asset accounts** for that host (password or private key, encrypted as soon as it is stored), and use the one-click "connectivity test" to really run `uname -a` once.
2. **Identity & permissions** → roles / users: create a user and assign roles (built-in `admin`/`ops`/`auditor`/`viewer`, or define your own permission codes).
3. **Access grants**: configure a "user × host (× account)" grant for a user, tick `登录`/`SFTP`/`上传`/`下载`/**允许改文件**/`网页终端`/`端口转发`, set the time window, weekdays, expiry and concurrency cap, and **bind a command policy and a file policy** (an empty file policy means the system default policy is used; the switches decide "whether you may do it", the policy decides "which paths you may touch"). You can also use the "grant matrix" to see at a glance who has which permission on which machine, or grant in bulk.
4. **Command policies**: maintain policies and rules (regex / prefix / exact / contains, with priority, risk level, allow / block / require confirmation), and use the "command simulator" to check before configuring whether a given command will be allowed or blocked.
5. **File policies**: maintain the policies and rules for "which file operations may be performed on which path" (glob / regex / prefix / contains, first match by priority wins, `*` means all operations, risk level, default allow or default deny); built in are "默认文件策略·敏感路径拦截" ("default file policy · sensitive path blocking" — it allows routine operations and blocks `.ssh`, credential files, writes to system directories and so on) and "只读浏览策略" ("read-only browsing policy"). On the same page, the "file operation simulator" lets you verify before binding whether a given operation on a given path will be allowed or denied (rename / move / copy validate the source path and the **target path** at the same time).
6. **System settings / SSH gateway**: inspect gateway status and host fingerprints, and tune the session timeout, command timeout, login-failure lockout, concurrency cap and other parameters. The page shows the two ends of the handshake side by side: the **server version** (what the gateway announces about itself, `SSH-2.0-BastionGW_1.0`) and the **client version** (what the bastion announces as a client when connecting out to a target machine, `SSH-2.0-paramiko_<version>`); the same "client version" also appears in the **Host → Account → connectivity test** result, which makes "the peer does not accept our client version" easy to diagnose.

## Operations staff: several ways in, one single audit trail

**Option A · web terminal (one popup = one session)**

`网页终端` (Web terminal) is an **asset list page**: after choosing an account you click "Connect", and the browser uses **`window.open()` to pop up a dedicated terminal window** (the third argument carries `popup=yes` plus sizing, centred, resizable, with a shape aligned to JumpServer); one window runs exactly one audited session, and closing the window ends the session. The console was rebuilt after the JumpServer `luna` console shape:

- **One session per popup**: the page no longer stacks several sessions, and no longer streams live audit/command logs (those live in "Audit centre → Session records / Command records"); the asset list page itself embeds no terminal and only selects the asset, selects the account and opens a window. Every click on "Connect" is a new window (the window name carries a timestamp), so it is one connection, one window, one session.
- **Toolbar**: asset list (close this window and return to the list), asset name, status, account, session number, **file management** (pops up a separate SFTP visual file manager window), reconnect, search, font size up/down, clean mode, workspace fullscreen, keyboard-shortcut help, disconnect session.
- **Keyboard**: `Ctrl/Cmd+F` search, `Ctrl/Cmd+Shift+C` copy selection, a bare `Ctrl+C` sends an interrupt, `Ctrl/Cmd+V` paste, `Ctrl/Cmd+Shift+F` fullscreen, `Ctrl/Cmd+Shift+P` clean mode, `Ctrl/Cmd+Shift+A` return to the asset list (closes this window) (plus holding Esc for 800 ms to leave clean mode / fullscreen).
- **Right-click menu inside the terminal**: copy / paste / select all / clear screen / font size up / font size down / fullscreen / disconnect or reconnect.
- **Disconnect closes the window**: after you click "Disconnect" (or the session ends server-side), the terminal shows an **in-place countdown**, `本窗口将在 10 秒后自动关闭…` ("this window will close automatically in 10 seconds…"), refreshed once per second without scrolling the screen; at zero the window closes itself. Browsers only allow self-closing for windows opened by script, so when that is refused a hint tells you to close it manually (`Ctrl/Cmd+W`). Clicking "Reconnect" before the countdown ends cancels the close and keeps using this window; **a network dropout does not count as a disconnect**, does not close the window, and still allows "Reconnect".
- **Bottom status bar**: login-state dot + username ｜ current asset name and protocol ｜ status (connected / connecting / disconnected / connection failed, including the reason for the drop) ｜ **connection duration, refreshed every second**.

**Sibling feature of Option A · file manager (SFTP, visual, audited at every step)**

Clicking "File management" on the terminal toolbar **pops up another dedicated window**, just like the terminal (`/files/console`, the same grant, an independent SFTP session):

- **Visual browsing**: it opens at that grant's home directory; the breadcrumb walks up and down the levels; the table lists name / type / size / permissions / modification time; double-click enters a directory, and refresh and sorting are supported. The window title carries the host name, and the toolbar shows the account, the **currently effective file policy name** and the session number.
- **What you can do**: upload (multiple files, **with a live progress panel**: one row per file showing file name / bytes transferred / percentage / live rate, cancellable at any moment with ✕), download (single file, or packaged as a zip), edit online and save (with mtime conflict detection — if someone else changed the file, overwriting is refused), new file / new directory / rename / move / copy / delete (multi-select), change permissions (4-digit octal).
- **Two gates judged together**: ① the `Grant` switches — `SFTP` decides whether you may enter this window, `上传`/`下载`/`允许改文件` decide the individual actions, and a button that is not enabled is greyed out with the reason stated; ② the **file policy** — path-matching rules (`glob` / regex / prefix / contains, first match by priority wins) decide whether that operation is allowed on that path, and rename / move / copy validate the source path and the **target path** together, rejecting the whole operation if either is blocked. **An already-open window follows grant changes live**: if an administrator turns "允许改文件" or `SFTP` off, the next operation is refused on the spot (no need to reopen the window).
- **Denials are visible**: when blocked, the window states the reason directly (for example `文件操作被策略「默认文件策略·敏感路径拦截」拦截：操作 [read] 源路径 [/.ssh/id_rsa] 命中规则 #1：禁止通过文件管理器访问 .ssh 目录`), not a silent failure.
- **Everything leaves a trace**: every operation — **allowed, denied and failed** alike — writes one file audit record (user / host / session number / operation / path / target path / action / risk level / matched rule number and rule text / reason / result / byte count / duration), and is simultaneously counted into the session audit (`protocol=sftp`); failures leave a trace too (for example packaging a non-existent path → 404 plus one record with `result=failure`). Closing the window ends the SFTP session, and the "File records" page can be searched afterwards.
- **Closing**: clicking "Close" or closing the window ends the session, and the window likewise offers a countdown and a "return to asset list" fallback.

**Option D · RDP gateway (Windows' built-in `mstsc`, no client to install)**

The three options above all live in the browser; when the operator only has Windows' own Remote
Desktop client, use this:

```
mstsc /v:<bastion-host>:4489
```

- **The sign-in page lives inside the session**: connect to 4489 and the gateway draws its own
  sign-in page; enter your **bastion account** (the same account as the web login). The first
  connection shows a certificate warning (self-signed), accept it;
- **The menu only lists hosts you may reach**: after signing in you get that list — arrow keys,
  `Enter` to connect, or click a row;
- **The target desktop is streamed into the same window**: the gateway then acts as an RDP client
  towards the target's 3389 and streams it into this session; keyboard and mouse both work
  (`Esc` means "back to the menu" and is not forwarded);
- **The credential never leaves the bastion**: the backend decrypts the target account password and
  hands it only to the gateway process; using it writes an `rdp_credential_reveal` audit entry, and
  the session itself is a `source=gateway, protocol=rdp` row in Session records;
- **Install and switch**: the RDP gateway is now an official extension module — install
  `rdp-gateway-<version>.mod.ops_ext` under System settings → Extension modules and enable it; the
  switch and port live in the module page's module settings (`mod.rdp-gateway.enabled` /
  `mod.rdp-gateway.port`), which also shows status, start/stop, diagnostics and logs;
- See [rdp-gateway.en.md](rdp-gateway.en.md) for architecture, configuration, log reading, building
  it yourself and known limits.

**Option B · SSH gateway**

```bash
ssh -p 2222 <bastion-account>@<bastion-IP>
```

After logging in you enter the audit menu:

```
=== AutoOps 堡垒机 审计网关 ===
 1) web-01        10.0.0.11:22    [生产]  策略:标准运维策略  账号: root, deploy
 2) db-01         10.0.0.21:22    [数据库] 策略:高危需确认    账号: dba
请输入主机编号（l 刷新 / i 我的信息 / h 帮助 / q 退出）:
```

Pick a number → (when there are several accounts) pick an account → you enter that host's shell, and every command goes through policy decision and is recorded.

**Both Option A and Option B can reach Windows hosts (WinRM, a character session)**

As long as a Windows host has its protocol configured as `winrm` (default port 5985, authentication `ntlm`), it appears together with the Linux hosts in the **same asset list used by the web terminal** (the address column is annotated "· WinRM 网页终端", and the status bar shows `WINRM`), and it also appears in the **SSH gateway host menu** — both entries lead to a PowerShell character session: `cd` is preserved, `exit` leaves the session and returns to the menu (`q` quits the gateway). Commands and their output keep flowing one by one into "Command records" and the session transcript (`sessions.protocol='winrm'`).

Three capability limits are **written straight into the terminal when the session is established** (the gateway and the web terminal use the same wording) instead of letting users hit the wall themselves:

- **Every command is executed separately on the target machine** (WSMan is stateless): the bastion remembers `cd` and restores it, but in-process state such as environment variables and custom variables is not preserved;
- **Interactive programs such as `more` / `pause` / `Read-Host` are unavailable** — when you need interaction, use remote desktop instead;
- **File transfer is not supported** (WinRM has no SFTP channel): a WinRM session's toolbar has **no "File management" button**; to move files, use a Linux host or remote desktop.

Evidence screenshots: [winrm-webterm-list.png](../screenshots/winrm-webterm-list.png) (the WinRM row in the list and "Connect"), [winrm-webterm-console.png](../screenshots/winrm-webterm-console.png) (after `cd C:\Windows` the prompt and `Get-Location` change together, and the bottom-right status bar reads `WINRM`), [winrm-cls-and-early-input.png](../screenshots/winrm-cls-and-early-input.png) (typing immediately after the window opens still produces output; after `cls` clears in place only a single prompt line is left).

## I·VIII·supplement. One host, several protocol entry points (A + B)

It is normal for a machine to have both RDP (you want the picture) and WinRM (you want command auditing), but under the "one host record, one protocol" model you had to create the same machine as two records — the user's actual feedback was "都是同一台主机，只是协议不同就要搞两个条目，太麻烦了" ("it is the same host, only the protocol differs, and yet I have to make two entries — too annoying"). So two things were done:

- **A · Data model: one host carries several protocol endpoints**. A new `host_protocols` table was added (`uq_host_protocol(host_id, protocol)` pins down "one row per protocol"), each row being `protocol` + `port` + `winrm_transport` + `status`; the `protocol` / `port` / `winrm_transport` columns that used to live on the `hosts` table retire into **mirror fields** (always pointing at the primary endpoint), so the old code path `host.port` keeps working. Protocol endpoints, accounts and grants all hang off the **same host**, and `sessions.host_id` and the audit accounting are completely unchanged (historical sessions are not rewritten by the move).
- **B · Interface: the same record is one entry**. The "protocol entry points" field on the host form is a **multi-select**, and whichever protocol you tick brings up that protocol's port input (the WinRM port / RDP port / SSH port are independent); the host list's address column lists `address:port` per endpoint and the protocol column tags each endpoint; **the web terminal entry page merges rows by `hostId` and puts one entry button per protocol inside the row** (`连接` / `WinRM` / `远程桌面`), and only an SSH endpoint carries a "file" button; the console it leads to has `?protocol=` appended to its address, the server builds the session for that endpoint (`open_session(protocol=…)`), and the gateway menu likewise passes the endpoint protocol down.

Two backend actions go with it:

| Action | API | Notes |
| --- | --- | --- |
| **Merge two hosts with the same address** | `POST /api/hosts/<id>/merge` (administrator) | Merges "another record of the same machine" into this one: accounts, grants and protocol endpoints are all moved over (an account with the same name **and the same credential** is reused; one with the same name but a different credential is renamed and kept — a credential is never lost to a name clash), then the source record is deleted. A different address is a straight 400, and a source machine that still has online sessions is a 409. The front end has a "Merge" button in the host list's action column, and the modal lists only the other hosts **with the same address** |
| **Backfill endpoints for old databases** | Automatic at start-up | `backfill_host_protocols()` runs after `ensure_schema()`: any host that has no endpoint row yet gets one filled in from its mirror fields; machines that already have endpoints are **skipped** (idempotent, so multi-protocol setups an administrator configured by hand are not overwritten) |

Real-machine evidence (real Chrome driven over CDP, with the Windows host `win-75` configured with both `winrm:5985` and `rdp:3389`): [multiproto-launcher.png](../screenshots/multiproto-launcher.png) (the entry page has **only one row**, `win-75`, with two buttons inside it), [multiproto-winrm-console.png](../screenshots/multiproto-winrm-console.png) (the console reached by clicking "WinRM", status bar `WINRM`), [multiproto-hosts-list.png](../screenshots/multiproto-hosts-list.png) (one machine with two protocol tags in the host list, plus the "Merge" button), [multiproto-host-form.png](../screenshots/multiproto-host-form.png) (the "protocol entry points" multi-select in the edit drawer and each protocol's own port), [multiproto-merge-modal.png](../screenshots/multiproto-merge-modal.png) / [multiproto-merge-options.png](../screenshots/multiproto-merge-options.png) / [multiproto-merge-picked.png](../screenshots/multiproto-merge-picked.png) / [multiproto-merge-done.png](../screenshots/multiproto-merge-done.png) (the merge modal lists same-address hosts only; after submitting through the UI the source record disappears from the list).

**Option C · Windows remote desktop (WebRDP)**

Windows hosts simply sit in the **same asset list as the web terminal** (a platform icon distinguishes them, with no extra annotation): clicking "Connect" uses `window.open()` to pop up a **dedicated console window** (`/rdp/console`, `layout:false`, so it does not enter the menu), and one window runs exactly one audited session. The top bar can be collapsed to give the picture more room, and the picture adapts to the window size — when you enlarge the browser window the controlled host switches to the new resolution too (it is not stretching the picture); **after the session drops a 10-second countdown appears and the window closes itself** (the same behaviour as after a Linux web terminal disconnects), and the recording is uploaded automatically.

- **Who draws it**: `ironrdp-wasm` runs in the browser (a third-party library: the Rust IronRDP compiled to WASM); the whole RDP protocol stack is implemented client-side and the picture goes straight into a `<canvas>`; the bastion only relays RDCleanPath bytes and does not decode the picture.
- **How it is authorised**: exactly the same source as the terminal — the `rdp:use` permission code + that host's `Grant` (accounts within the grant, time window / weekdays / expiry / concurrency cap) + the `canWebterm` switch; the host protocol must be `rdp` and the account must use password authentication.
- **Where the password comes from**: the operator **does not need to know** the target machine's password — the bastion decrypts the asset password with Fernet and hands it to the browser with a 120-second one-time ticket (NLA/CredSSP must be computed on the client), and it **writes a dedicated `rdp_credential_reveal` audit record** answering "who handed which machine's which account password to the browser, and when".
- **Trace**: `rdp_ticket` (ticket requested) → `rdp_credential_reveal` (credential handed down) → `rdp_session_open` (session established, including the negotiation result and the server certificate) → `rdp_session_close` (disconnect reason, upstream and downstream byte counts, duration); all four actions can be looked up in the audit centre's session/operation logs.
- **It can be reviewed**: the whole remote-operation process is recorded in the browser into webm (`canvas.captureStream()` + `MediaRecorder`) and **uploaded while recording** — every 5 seconds a chunk is `POST /api/rdp/recordings/chunk`-ed and appended in order to a server-side staging file; a normal end goes through `finalize`, which atomically renames it into place. When the window is killed forcibly (the tab closed directly / a crash / a network drop) the front end has no time to finalize, so the server **automatically closes out** tasks that have been silent for more than 45 seconds into recordings marked "not ended normally" (`recovered=true`) whenever "someone opens the recordings list / someone starts a new remote desktop", so a whole video never vanishes into nothing; "Audit centre → Remote desktop recordings" lists them by operator / asset account / duration / size / time, and clicking "Review" swaps in a 10-minute ticket for streaming playback (`<video>` cannot carry an `Authorization` header, hence `?ticket=`); every review and every deletion leaves an audit record of its own.

## Auditor

`审计中心` (Audit centre) → Session records (including **forced interruption of online sessions**, and a three-view detail: summary / command records / recording playback), Command records (command, output, allowed or blocked, matched rule, risk, duration), **File records** (every operation in the file manager: user / host / session / operation / path / target path / action / risk / matched rule / result / byte count / duration, filterable by user / host / session number / operation / result / risk), Operation log (logins, asset changes, grant changes, policy changes, session establishment and interruption, and so on).

**Purging audit data (administrators only)**: all four audit pages (sessions / commands / **files** / operation log) support ticking rows and "delete selected", or "clear the filtered results" according to the current filter (with no filter set, that empties everything). Purging sessions **cascades** to that session's command log and recording files, and **in-progress sessions are skipped** (with a hint to interrupt them first); every purge action itself writes an audit trace (`purge_audits` / `purge_commands` / `purge_files` / `purge_sessions`), so "who cleared what, and when" is traceable too. **Purging file records requires `command:view_all`**: the built-in `ops`/`admin` have it, `viewer`/`auditor` do not (`tools/live_e2e_check.py` measured a 403 with `e2e-viewer`).

## AI operations assistant (two entry points, one shared set of permissions and audits)

The AI assistant is not "another administrator": every tool it calls hits the bastion's own API **carrying the identity of the current logged-in user**, so **anything this person cannot do in the web UI, the AI cannot do either**; sensitive operations additionally require an administrator password.

**Entry A · the web "AI 运维" page** (`/ai`, requires `ai:use`)

- **Conversation list on the left + message stream on the right**: create / switch / delete conversations, and review past conversations at any time (model, associated hosts, message count and tool-call count are all recorded on the conversation).
- **Streaming Markdown**: the answer grows character by character (the reasoning process is shown separately, collapsed), and code blocks, tables and lists render normally; the **cards** the model emits are rendered in place as real antd components (host inventory tables, change-result key/value pairs, risk warnings, execution steps).
- **Tool calls are visible**: every tool call leaves an expandable record in the bubble (tool name / input arguments / result / duration / whether it is sensitive), and failures show their reason too.
- **Sensitive operations need a password**: when a `sensitive` tool is hit, a confirmation box for the **administrator account + password** pops up (listing the operation about to run and its parameters); refusing aborts, confirming lets the same conversation turn continue, and a wrong password is treated as a refusal and leaves an audit trace.
- **The "what the AI may use" drawer**: lists, grouped, the tools that **the current account** can actually use (tools you lack permission for simply are not in the list).
- **The per-turn tool-call limit is configurable**: how many rounds of "model asks for a tool → it runs → the result is fed back" one turn may use is set by **AI 任务最大调用轮数** in **System settings → Parameter settings** (`ai_max_tool_rounds`, default 8, allowed 1–50) and **takes effect the moment you save, with no backend restart** (the `.env` value `AI_MAX_TOOL_ROUNDS` is only a fallback when the setting is blank; an absurd value written straight into the database is clamped to 1–50). Hitting the cap stops the turn and appends "已达到单轮工具调用上限 N 次，先停下来，请确认后继续。", so it never spins forever.

**Entry B · `/ask-ai` inside an SSH gateway session** (log in and pick a host under requirement ④ first)

```
root@demo-linux-01:~# /ask-ai 这台机器磁盘满了吗
```

- This line **is not executed on the target machine**: on recognising the `/ask-ai` prefix the gateway sends a `Ctrl-U` to erase the line, **does not forward the carriage return**, and then asks the AI (so the command never ends up in the target machine's shell history).
- The answer is **redrawn as a stream** in the terminal (refreshed in place, without scrolling the screen), and Markdown headings / lists / code / tables are coloured as usual; **cards degrade into ASCII tables/lists**, and no JSON ever appears in the terminal.
- When a sensitive operation is triggered it is confirmed step by step with **plain text + masking** (no interactive widgets are emitted): `管理员账号：` → `管理员密码：` (not echoed), and pressing Enter is a refusal.
- Conversations and tool calls are persisted too (`source=shell`, carrying the associated host and session number), and are just as searchable in the audit centre.

**Auditing**: `审计中心 → AI 对话审计` (`/audit/ai`, requires `ai:view`) — the "AI 对话" (AI conversations) tab (conversation / initiator / associated host / message count / tool count / most recent activity) and the "工具调用" (tool calls) tab (time / caller / tool and sensitive marker / status / confirmer / input arguments / result); clicking "view details" lets you read that conversation's **message-by-message** content (including the reasoning process and the card JSON) and all of its tool calls. Only `ai:view_all` can see **other people's** conversations; otherwise you see only your own.

**Three fixes from third-round real-machine feedback** (the user's actual words: "这里明明是 WinRM 远程终端，AI 跑不了命令因为把 WinRM 当 SSH 使了" — "this is clearly a WinRM remote terminal, and the AI cannot run commands because it uses WinRM as if it were SSH"; and "添加主机这里协议选择 SSH 底下就不应该出现 RDP 的东西，合并 WinRM 和 RDP，两者都是 windows" — "when the protocol selected on the add-host form is SSH, nothing about RDP should appear underneath; merge WinRM and RDP, both are Windows")

- **AI command execution picks the channel by endpoint**: the `POST /api/terminal/exec` that `run_command` lands on now picks the channel by the host's **protocol endpoint** — a Linux endpoint goes over SSH (write Bash/POSIX commands) and a Windows endpoint goes over WinRM (write PowerShell commands) — and the response body gained `channel` / `protocol` to tell you which channel the command actually ran on; before the fix a Windows host was always connected over SSH, which reported `Error reading SSH protocol banner`. The tool's description text is also split per channel by OS (so the model knows which syntax to write), and a `protocol` parameter can force a channel.
- **A named protocol must be honoured**: passing `protocol` explicitly when the host has no such endpoint is now **a straight 400** (`NO_CHARACTER_ENDPOINT`, whose message lists the available endpoints) instead of silently switching to another channel and running the command — otherwise the caller believes the command ran on channel A while it actually ran on channel B, and the audit accounting is wrong. Graphical endpoints such as rdp are explicitly refused as well ("rdp 是图形桌面" — "rdp is a graphical desktop").
- **Host form protocol merge**: the "protocol entry points" are merged into two items, **Linux / Unix（SSH 命令行）** and **Windows（命令行 + 远程桌面）**; after choosing Windows you tick the two channels "命令行（WinRM / PowerShell）" and "远程桌面（RDP）" (the same machine may open just one or both), and **only when the matching channel is ticked do** `RDP 安全层` / `WinRM 认证方式` and their respective port boxes appear — choosing SSH no longer makes anything about RDP pop up underneath.

---

## I·VIII·supplement·II. ComputerUse: letting the AI operate a Windows host directly

### What this is

ComputerUse is the feature that **lets the AI operate a Windows host directly**: an open-source project, Windows-MCP (`https://github.com/CursorTouch/Windows-MCP`, PyPI package name `windows-mcp`, requiring Python 3.13+), runs on the target machine and serves MCP over the `streamable-http` transport; the bastion acts as the MCP client and calls its tools to operate that machine.

- 20 tools: App, DisplayInventory, PowerShell, FileSystem, Snapshot, Screenshot, Click, Type, Scroll, Move, Shortcut, Wait, WaitFor, Scrape, MultiSelect, MultiEdit, Clipboard, Process, Notification, Registry.
- How it differs from the "AI operations assistant": the AI operations assistant has **the bastion itself** look up assets, read logs and run commands; ComputerUse is the AI **reaching onto somebody else's desktop** — looking at the screen, clicking the mouse, typing on the keyboard, opening programs. So every step of it goes through the audit trail, and tools that change machine state additionally need your confirmation on the spot.

### The four entry points

| Entry point | Where | Notes |
| --- | --- | --- |
| Deployment wizard | **System settings → ComputerUse Deployment** (`/system/computer-use`) | A stepped wizard that installs Windows-MCP onto a managed Windows host |
| Deployment history | The "view records" button on the same page | A drawer listing every deployment: host / status / stage / progress / Python / MCP address / deployed by / created at |
| Console sidebar | On the right of the **WebRDP console** (`/rdp/console`) | A 44px vertical strip when collapsed, a 400px panel when expanded; it appears **only after a successful deployment** |
| AI operations assistant | The ComputerUse tools are available in AI conversations too | `list_computeruse_hosts`, `get_computeruse_status`, `list_computeruse_tools`, `observe_computer` (read-only), `control_computer` (changes machine state; sensitive operations need confirmation) |

The sidebar is not something you can open at will: the panel is rendered only when `GET /api/computer-use/status` returns `ready: true` (that is, a working MCP has really been probed out on that host); otherwise the whole block does not appear.

### Prerequisites

- **The target machine**: Windows, with **WinRM already enabled** (ComputerUse pushes every command over WinRM throughout, the same channel as "both Option A and Option B can reach Windows hosts (WinRM, a character session)").
- **A usable asset account**: the account needs administrator rights — installing Python, writing to `C:\Program Files`, creating firewall rules and creating scheduled tasks all need it.
- **The host must be onboarded in the bastion first**: add the host under "Asset management" and **configure its WinRM endpoint and authentication method**; ComputerUse's "choose the target host" picks from the **existing asset list**, so if you cannot find it there, go back and add the host first.
- **Python 3.13+**: `windows-mcp` only supports Python 3.13 and above, and every candidate version in the wizard has been filtered on that. It does not matter if the target machine already has something like 3.9.9 installed — the newly installed 3.13 coexists with it and the two leave each other alone.
- **The Python installer**: versions are listed from the Huawei Cloud mirror (`https://mirrors.huaweicloud.com/python/`), and the installer is **cached on the bastion first**, after which the target machine pulls it from a signed address (see step 1 below).
- **Network**: the target machine must be able to reach the bastion (to download the installer) and reach PyPI or the pip index you specify; after deployment, **only the bastion** can reach the target machine's port 8000.

### The four-step flow

Open **System settings → ComputerUse Deployment** and you get a four-step wizard (the progress bar reads "choose a Python installer → choose the target host → run the deployment → done"). You can "start over" at any point, and the "view records" button at the top replays past deployments.

**Step 1 · choose a Python installer and cache it on the bastion**

- The list gives Windows AMD64 installers from `https://mirrors.huaweicloud.com/python/` by version; pick a version **≥ 3.13**.
- Clicking cache drops the installer into the bastion's `bastion-backend/instance/computeruse/installers/` and writes a `.sha256` and a `.meta.json` alongside it. This step is **storing it on the bastion first** — the target machine then does not have to connect to the Huawei Cloud mirror itself.
- The Huawei Cloud mirror takes **20–36 seconds** for the first packet of a **new connection** but only **0.1 seconds** when reusing the same keep-alive connection, so probing reuses one connection serially with a total budget of 25 seconds; over budget it hands over the partial results it has already probed and warms the rest in the background. The catalogue cache has two lifetimes: **1 hour when complete, 2 minutes when incomplete**.
- An installer that has already been cached can be deleted (by concrete file name, without affecting anybody else).

**Step 2 · choose the target host and asset account, and adjust the deployment options while you are there**

- Pick a **Windows host with WinRM enabled** and its asset account from the managed hosts.
- Deployment options (they have defaults; you normally do not need to touch them):

| Option | Default | Notes |
| --- | --- | --- |
| MCP port `mcpPort` | `8000` | The port MCP listens on on the target machine |
| pip index `pipIndex` | `https://pypi.tuna.tsinghua.edu.cn/simple` | Which index to install `windows-mcp` from |
| Access key `useAuthKey` | on | Adds a Bearer key in front of MCP |
| Listen on every NIC `bindAll` | off | With it off, MCP listens only on `127.0.0.1` and is exposed through portproxy |

- About the pip index: `pip install windows-mcp` takes about **5 seconds** from the Tsinghua mirror and **measured about 18 minutes going straight to pypi.org**, which is why the Tsinghua mirror is what the default is filled in with.

**Step 3 · start the deployment and watch the stage progress and live logs**

- After you click "start deployment", the page pushes the progress bar and the logs to you together (the logs go over SSE: `GET /api/computer-use/deployments/<id>/logs`, events scroll down one by one, no refresh needed).
- **At most 2 deployments run at the same moment** (`MAX_CONCURRENT = 2`) — a WinRM connection plus pip is heavy on the target machine.
- If you no longer want it halfway through, you can cancel (`POST /api/computer-use/deployments/<id>/cancel`) and the status is recorded as "cancelled".
- The record is stored in the `computeruse_deployments` table: host, account, installer, Python path, MCP address/port/tool list, status, stage, progress, log tail, start and finish times, and so on. The access key is stored Fernet-encrypted in `mcp_auth_key_enc` and **never lands in plaintext**.

**Step 4 · the success page**

- When everything has finished you get the success page: the MCP address, the Python path, the tool list, and an "**open WebRDP console**" button (it jumps to `/rdp/console` carrying the `hostId`).
- What that success page says is meant seriously: "the console only opens after a successful deployment" — the sidebar trusts a successfully probed deployment and nothing else.

### The eight stages

The eight stages on the progress bar are the eight things the backend really does (the front-end progress bar and the backend execution order read the same table):

| Stage | Name | Anchor progress | What it does |
| --- | --- | --- | --- |
| `prepare` | 连接目标机 / 环境体检 (connect to the target machine / environment check-up) | 6 | Connects and examines the machine: OS, architecture, PowerShell, disk, any existing Python and MCP |
| `upload` | 把 Python 安装包传到 `C:\Installer` (transfer the Python installer to `C:\Installer`) | 28 | The target machine pulls the installer from the bastion's signed address into `C:\Installer\`, then verifies the size and SHA256 |
| `install` | 静默安装 Python（`/quiet InstallAllUsers=1 PrependPath=1`）(silent Python install) | 48 | Installs silently, then reads back the new Python's path and version |
| `pip` | 安装 windows-mcp（pip）(install windows-mcp with pip) | 68 | Upgrades pip first, then `pip install windows-mcp`, then reads back the version and the `windows-mcp.exe` path |
| `vbs` | 写开机自启 VBS 并立即启动 MCP (write the boot-autostart VBS and start MCP immediately) | 82 | Writes the boot-autostart script, whose command is `windows-mcp serve --transport streamable-http --host localhost --port 8000`, then starts it **immediately** and waits for it to really listen on `127.0.0.1:8000` |
| `expose` | 开 portproxy（局域网地址 → 回环）(open portproxy: LAN address → loopback) | 92 | Picks the LAN address on the **default route's** NIC (the old code took the first address it found and often picked a NIC the bastion could not reach), sets the `IP Helper` (iphlpsvc) service to automatic and starts it, runs `netsh interface portproxy add v4tov4` to map `LAN:port → 127.0.0.1:port`, then reads the listening address back |
| `firewall` | 放行 MCP 端口（只放行堡垒机 IP）(open the MCP port, only for the bastion IP) | 96 | Adds an inbound allow rule for the MCP port (source is the bastion IP only, falling back to `LocalSubnet` when the bastion IP is unknown), then **reads the rule back with `Get-NetFirewallRule` and checks every field** (present, enabled, direction, action, protocol, port, source; if netsh fails to write it, `New-NetFirewallRule` rewrites it once), and finally **really connects to the port from the bastion side** — if that connection fails the deployment fails |

> Why opening the firewall is its own stage with a read-back check: `netsh advfirewall firewall add rule` **checks no return code and reads nothing back**. It used to sit inside `expose`, so a failed rule still let the deployment continue — which is exactly how you end up with "deployment says success, the sidebar cannot reach MCP". That step now fails the whole deployment, and the error hands you the manual re-check command (`netsh advfirewall firewall add rule name=AutoOps-ComputerUse dir=in action=allow protocol=TCP localport=<port> remoteip=<bastion IP>`) plus the three usual causes (the MCP process is not running / portproxy is not in effect / the port is taken).
| `verify` | 探活 MCP（`tools/list`）(probe MCP for liveness) | 100 | Probes it with an MCP client and writes the tool list back into the database |

### How to use the sidebar

After a successful deployment, jump from the success page into the WebRDP console (or open `/rdp/console` yourself) and a **44px** vertical strip appears on the right; clicking it opens a **400px** panel (the expanded/collapsed state is remembered in the browser, and survives a refresh).

- **Screenshots come back into the conversation by themselves**: no button to press any more. When the AI calls `Screenshot` / `observe_computer`, the backend **pulls the PNG out into an image card** pinned under that tool call (the model itself only sees a "there is an image here" placeholder, so 80k characters of base64 no longer flood back into its context). On the real machine the backend's direct call to the `Screenshot` tool of `POST /api/computer-use/mcp/call` returned a desktop image of **106,018 bytes at 1024×768** (backend pillow) in **790 ms** — see [computeruse-mcp-screenshot.png](../screenshots/computeruse-mcp-screenshot.png). When no pixels can be grabbed the panel spells out the reason (usually **no logged-in desktop session** on the target machine).
- **Restart MCP**: the button in the panel header calls `POST /api/computer-use/mcp/restart`. Press it when MCP on the target machine is stuck (taking the UI element tree is the classic way to wedge it) or when you have just logged into the desktop and want MCP to take over your session: the server kills the old process, starts it again through the boot-autostart script, probes once more and pushes the tool count back into the panel. The panel asks for the status once every 30 seconds, and a single MCP call waits at most 60 seconds (a restart waits up to 180 seconds).
  - **It only kills MCP itself**: a process is stopped only when its image name is on the allow-list (`python` / `pythonw` / `windows-mcp`) *and* its command line matches `windows-mcp`; anything else is skipped and reported as `SKIPPED=<pid>:<name>`. This is a hard-won lesson: the **first listener on port 8000 is usually the `svchost` (iphlpsvc) that owns the portproxy**, and killing it without checking the image name used to take the portproxy down with it — after which the bastion went from "connects" to `10061 connection actively refused`.
  - **It does not trust "somebody is listening"**: the portproxy listens on the same port, so "MCP is up" means a listener on a **loopback address** (`127.0.0.1` / `::1`) whose image name is on the allow-list. The portproxy is read back in the same pass (and rebuilt — `iphlpsvc` started, mapping re-added — if it was killed).
  - **What success looks like**: success is reported only when all three hold — a real MCP process on loopback, a live portproxy, and a **probe from the bastion side that actually succeeds**; otherwise the panel reports a failure with the concrete reason (`no new MCP process is listening on the loopback port…` / `MCP is up, but the portproxy (IP Helper) is not listening on the target's LAN address…` / `the MCP process is up, but the probe from the bastion still fails: …`). A real-machine restart takes about **24 seconds** and returns `killedPid` (the real MCP), `skippedPid` (e.g. the portproxy that was skipped) and `proxy` / `proxyAddress` / `proxyService`.
- **Available tool count**: the panel header states how many tools that target machine reports (20 on the real machine). **The tool list is no longer spread out inside the panel**; to read the markers one by one (tools marked "**read-only**" — Screenshot, Snapshot, Wait and the like — **can be called by the AI directly**; tools marked "**changes machine state**" — clicking, typing, PowerShell, the registry, the filesystem … — **need an administrator to confirm on the spot when the AI calls them**), use `list_computeruse_tools` from the AI operations assistant.
- **Write operations need confirmation**: hitting a tool that changes machine state pops up a confirmation box asking for the administrator account (the administrator logged in on this machine can leave it blank) and its password, with the two choices "refuse" / "confirm"; after confirming, the same conversation turn carries on. **After you confirm, the resumed stream lands back in the original answer**: the tool card flips from "待管理员确认" (awaiting administrator confirmation) to "已确认，执行中" (confirmed, running) and then "成功" (succeeded), and the following thinking and tool cards keep growing inside that same bubble (refusing does the same, marking the card "已拒绝" (refused) and appending a "not executed" note).
- **AI chat** (aligned with the main "AI operations assistant" tab): the lower half of the panel is the chat box, so you can watch the screen while telling it what to do — the answer streams out and **the Markdown is really rendered into DOM** (unordered/ordered lists, tables, blockquotes, inline code, bold; cards and code blocks **share the same** `bastion-ai-*` components and dark palette as the AI operations page), with **the chain of thought ("思考过程") and each round of tool calls ("工具调用 N 次") shown as separate collapsible sections, expanded by default**; while it works you see "正在思考…", and when it finishes a line reads "用时 X.Xs" (a turn that hits the per-turn tool-call cap appends "已达单轮工具调用上限"). Inside a tool card you can see the "成功/失败" tag, the tool name, the duration, who confirmed it, and previews of the arguments and the result; a call that changes machine state also carries a "待确认 N" badge. **One answer is split round by round**: each round's "思考过程" (chain of thought) → "工具调用" (tool calls) → that round's prose follow one another (each block carries its own `data-round`), instead of all the thinking and tool calls being piled up at the top.
- **Example questions**: before the first message the panel offers four examples ("打开记事本，输入今天的巡检结论", "把当前屏幕截一张给我看", …), and **one click sends it**.
- **Input row**: the input box and the "发送" (send) button sit **on the same row** (the button on the right); Enter sends, Shift+Enter makes a new line, and while a reply is streaming the button turns into "停止" (stop).
- Please take the line at the foot of the panel seriously: "AI 操作的是目标机的控制台会话；与当前 RDP 会话可能是两个桌面，请以截图为准。" (the AI operates the target machine's console session, which may be a different desktop from your current RDP session — trust the screenshot).
- The sidebar has an error boundary of its own: if it breaks, it swallows only the sidebar and never takes down the RDP session you are using.

### Security and audit

- **Listen on loopback only, then map it out**: MCP listens only on `127.0.0.1:8000` by default and `netsh interface portproxy` maps it to the LAN address; **the firewall allows only that one bastion IP**. If the bastion IP cannot be probed, it degrades to allowing only the local subnet and hangs a warning in the log (it does not do so silently).
- **Optional access key**: adds a Bearer key in front of MCP, and the key is stored Fernet-encrypted in the database (`mcp_auth_key_enc`), never in plaintext.
- **Signed temporary download address**: the target machine pulls the installer from a temporary address signed with **HMAC-SHA256 and valid for 2 hours** (`GET /api/computer-use/installers/<filename>?e=…&s=…`), valid only for **that one file name** — the target machine can download without a JWT, but a different file name will not download.
- **Every step writes an audit record**: every stage, every probe and **every MCP tool call** lands in `audit_logs` (category `computeruse`: `deploy_start`, `deploy_stale`, `mcp_probe`, `mcp_call`, `cache_installer` and so on), and the audit chain is verifiable.
- **Permissions**: the three permissions `computeruse:view`, `computeruse:deploy` and `computeruse:use` are ticked in the roles/permissions of system settings (every backend endpoint checks them).

### Common questions and limits

**"The deployment succeeded, but the screenshot is blank?" — session isolation, and this is the easiest one to trip over**

Windows-MCP's screenshots and UI automation only recognise "**the login session it is running in itself**". When there is **no interactive logon** on the target machine, MCP runs in session 0: PowerShell, file and process tools all work, but **screenshots and UI automation are empty**. Once you log in over RDP from the "WebRDP console", the boot-autostart script uses the "port takeover script" to **seize MCP into your desktop session** (**the same port, so the sidebar does not need its address changed**), and from then on the screenshot is the desktop in front of you.

**Is pip very slow?**

`pip install windows-mcp` measured about **18 minutes** going straight to pypi.org; on the Tsinghua mirror it is about **5 seconds**. The wizard's default is the Tsinghua mirror — do not change it to a direct connection by mistake.

**Other common traps**

- No host to pick: first add that Windows host under asset management and **get its WinRM endpoint configured**.
- The version list does not come up: a new connection to the Huawei Cloud mirror needs 20–36 seconds for its first packet, so give it a moment; over budget the list gives you a part of it first.
- A deployment stuck in `running`: a backend restart or a thread exception leaves a zombie running record, which is automatically judged `failed` when a new deployment is created (audited as `deploy_stale`); just issue it again.

**The limits known at this point (written honestly, not oversold)**

- **Visual browser acceptance: the first round on 2026-10-13 and the redesign round on 2026-10-14 were both done** (Chrome 155.0.8059.40, driving a real page over CDP, on the real host `hostId=5` at `/rdp/console`, running the code of that round): the first round checked that the panel expanded, a click on an example question sent it, the chain of thought and "工具调用 1 次" streamed in one after the other, and the sensitive-operation confirmation box popped up on its own; the redesign round (see 6.4.2 of the verification record) additionally checked that the "take a look at the screen" button and the screenshot block are gone, that "重启 MCP" sits in the header, that there is **no black text** under the dark theme (a full sweep of the panel's text-bearing elements found **0 pure-black colours and 0 below WCAG 3.0** across **73** elements), that the turn structure now matches the AI operations page, that **the Markdown really renders into DOM** (`ul=1`, `li=3`, `table=1`, `blockquote=1`), that `Screenshot` really returns a PNG and the panel shows an image card with real pixels (`naturalWidth 1280 / naturalHeight 720`, matching the `Screenshot Size` MCP reported), and that the tool-call sections are **expanded by default**. Geometry: the panel is 400px and `.bastion-cu-body` has `scrollWidth == clientWidth` (399px), so neither the bubbles nor the example chips overflow or get clipped. See [computeruse-panel-welcome.png](../screenshots/computeruse-panel-welcome.png) (empty state), [computeruse-panel.png](../screenshots/computeruse-panel.png) (a rendered list and table) and [computeruse-panel-tool-call.png](../screenshots/computeruse-panel-tool-call.png) (tool-call card and the expanded sections). The panel itself is still backed by the RDP sidebar's **49** front-end unit tests (the deployment wizard adds another 63; the whole front end is 12 files / 182 tests, all green). **Still not verified**: the canvas resize and the remote-resolution linkage when expanding/collapsing in a real RDP session.
- **No full round of "boot autostart after a whole-machine reboot of the target" was done**: the VBS → CMD → takeover script chain was triggered on the real machine and passed (successfully killing old process 10796 and starting new process 3028), but the **target machine was never rebooted**.
- The front end has **no** button-level gate for `computeruse:use` (every backend endpoint does check permissions).
- `pip install windows-mcp` straight to PyPI is very slow (about 18 minutes), and the wizard's default is the Tsinghua mirror.

---

# Deploy with Docker (Linux containers)

`Dockerfile` and `docker-compose.yml` run AutoOps as a single **Linux container**: the web UI, the Flask
API and the SSH gateway in one process tree, all state in one volume. It runs on Docker Desktop (WSL2
backend), a Linux server or a NAS box, and the host needs neither Python nor Node.js. This chapter is the
container path only; the plain Linux and Windows installs are in [README.en.md](README.en.md).

## Prerequisites

- **Docker with the Linux container engine**: Docker Desktop with the WSL2 backend on Windows/macOS, or
  Docker Engine on a Linux server, or the Docker app of a NAS.
- The image is Debian-based: the build stage runs `node:22-bookworm-slim`, the runtime
  `python:3.13-slim-bookworm`.
- Ports **5000**, **2222** and **4489** free on the host.
- No Python and no Node.js on the host — both live inside the image.
- Network access from the build host to the npm registry and to PyPI; the build installs both.

Check which container mode the engine is in:

```bash
docker info --format '{{.OSType}}'
# linux   -> good
# windows -> the engine is running Windows containers; see Troubleshooting
```

## What works and what does not in this image

The image is Linux, so the parts of AutoOps that are Windows-only are not available in it. Be clear about
that before choosing this deployment path:

| Area | In this image |
| --- | --- |
| SSH assets, web terminal over SSH, SFTP file manager | Work normally |
| Command policies, file policies, the four audit trails, session replay and recordings | Work normally |
| Web UI, the users/roles/grants pages, the extension-module UI and its JS pages | Work normally |
| WinRM targets (web terminal to a Windows host) | **Not available** — Windows-only integration, not packaged in the Linux image |
| ComputerUse host agent (letting the AI drive a Windows desktop) | **Not available** — Windows-only integration, not packaged in the Linux image |
| Rust RDP gateway module (`bastion-rdp-gateway.exe`) | **Not available** — that module is a Windows binary; port 4489 is reserved but stays idle |

If you need WinRM, ComputerUse or the RDP gateway, run AutoOps from a native install instead (see
[README.en.md](README.en.md)); everything else behaves the same in the container as it does there.

## Build the image

Run this **from the repository root** — the build context needs `Dockerfile`, `bastion-backend/`,
`ant-design-pro/` and `docker/`:

```bash
docker build -t autoops-bastion:latest .
```

The build has two stages:

| Stage | Base | What it does |
| --- | --- | --- |
| `frontend` | `node:22-bookworm-slim` | runs `npm ci` and `npm run build` for the web UI |
| `runtime` | `python:3.13-slim-bookworm` | installs `bastion-backend/requirements.txt`, copies the backend, the built `dist/` and `docker/` |

Node.js exists only in the first stage: the final image is Python 3.13 with the compiled UI at
`/app/ant-design-pro/dist` and no Node.js at all.

## Run the container

```bash
docker run -d --name autoops -p 5000:5000 -p 2222:2222 -p 4489:4489 \
  -v autoops-data:/app/data autoops-bastion:latest
```

Each `-p host:container` publishes one port ([see Ports](#ports)); `-v` mounts the named volume
`autoops-data` at `/app/data`, and Docker creates that volume on the first run if it does not exist.

The entry point `/app/docker/entrypoint.sh` creates `/app/data/instance`, prints the web/API address, the
health-check address, the gateway address and the data directory, then replaces itself with
`python run.py --host 0.0.0.0 --port 5000 --gateway-host 0.0.0.0 --gateway-port 2222`. `BASTION_PORT` and
`BASTION_GATEWAY_PORT` change the ports; `BASTION_CONTAINER_NO_GATEWAY=1` adds `--no-gateway`.

## Run with Docker Compose

`docker-compose.yml` wraps the same run command and adds `restart: unless-stopped`, the health check and
`TZ=Asia/Shanghai`:

```bash
docker compose up -d --build
docker compose logs -f
docker compose down
```

- `up -d --build` builds the image if needed, then starts the container in the background.
- `down` stops and removes the container but **keeps** the `autoops-data` volume.
- `down -v` also deletes the volume — database, keys, recordings and installed modules go with it.
- The time zone is set with `TZ` in the image and in the compose file (`Asia/Shanghai`). Change it there,
  or with `-e TZ=Europe/Berlin` on `docker run`, if your operators and audit logs are on another clock.

## First login

1. Open `http://localhost:5000`.
2. Sign in as user `admin` with the password `admin123`.
3. The UI forces a password change on that first login, so pick a new password before doing anything else.

Locked yourself out? Reset the administrator password inside the container:

```bash
docker exec -w /app/bastion-backend -it autoops python run.py --reset-admin
```

## Ports

| Port | Purpose |
| --- | --- |
| 5000 | Web UI and REST API; the health check is `GET /api/health` |
| 2222 | SSH gateway — `ssh -p 2222 <user>@<host>`, signing in with a **bastion** account |
| 4489 | Reserved for the optional RDP gateway module; idle in this image (see [above](#what-works-and-what-does-not-in-this-image)) |

Publishing is controlled by `-p` (or the compose `ports:` list). The `EXPOSE` line in the image only
documents the ports; it does not publish anything.

## Data and backup

Everything the container writes lives in the volume at `/app/data`:

| Path | Contents |
| --- | --- |
| `instance/bastion.db` | SQLite database: users, hosts, assets, grants, policies, audit records |
| `instance/secret.key`, `instance/fernet.key` | Session signing key and the key that encrypts asset credentials |
| `instance/gateway_host_rsa.key` | SSH gateway host key |
| `instance/` (rest) | Session recordings and the installed extension modules |

**Backing up that volume is backing up the installation.** Stop the container and copy `/app/data` out of
it:

```bash
docker stop autoops
docker cp autoops:/app/data ./autoops-data-backup
docker start autoops
```

Losing the volume is indistinguishable from deleting the installation: with no volume mounted, every new
container starts from an empty `/app/data`, and **the data dies with the container** (`docker rm` takes the
database, the keys and the recordings with it). Keep the volume, and keep a copy of it off the host. The
key files matter most: copy a volume's database onto an installation with different keys and the stored
asset credentials can never be decrypted again.

## Environment variables

The defaults inside the container:

| Variable | Default | Purpose |
| --- | --- | --- |
| `BASTION_INSTANCE_DIR` | `/app/data/instance` | Data directory inside the volume |
| `BASTION_HOST` / `BASTION_PORT` | `0.0.0.0` / `5000` | Web and API listen address and port |
| `BASTION_GATEWAY_ENABLED` | `1` | Set to `0` to run without the SSH gateway |
| `BASTION_GATEWAY_HOST` / `BASTION_GATEWAY_PORT` | `0.0.0.0` / `2222` | SSH gateway address and port |
| `BASTION_SERVE_FRONTEND` / `BASTION_FRONTEND_DIST` | `1` / `/app/ant-design-pro/dist` | Serve the built UI from the image |
| `TZ` | `Asia/Shanghai` | Time zone inside the container |
| `AI_ENABLED` | empty (off) | Set to `1` to switch the AI assistant on |
| `DEEPSEEK_API_KEY` | empty | Model credential; without it `/api/ai/chat` answers `400 AI_NOT_CONFIGURED` |
| `AI_MODEL` | `deepseek-flash` | Model name |
| `BASTION_ADMIN_USERNAME` / `BASTION_ADMIN_PASSWORD` | `admin` / `admin123` | Administrator created on first start — change it |

Set them with `-e`, with an env file, or in compose:

```bash
# 1) on the command line
docker run -d --name autoops -p 5000:5000 -p 2222:2222 -p 4489:4489 \
  -v autoops-data:/app/data \
  -e AI_ENABLED=1 -e DEEPSEEK_API_KEY=sk-... \
  autoops-bastion:latest

# 2) from a file: copy bastion-backend/.env.example to .env, uncomment the lines you need
docker run -d --name autoops --env-file .env -p 5000:5000 -p 2222:2222 -p 4489:4489 \
  -v autoops-data:/app/data autoops-bastion:latest
```

…or 3) the `environment:` block of `docker-compose.yml` (the AI values are there, commented out).

- **Leave the secrets empty and they generate themselves**: `BASTION_SECRET_KEY`, `BASTION_JWT_SECRET`
  and `BASTION_FERNET_KEY` are written into the volume on the first start. Changing them later
  invalidates existing logins and makes stored asset credentials undecryptable.
- **Never commit `.env`**: it is git-ignored, and `.dockerignore` also keeps `bastion-backend/.env` out of
  the build context, so it never reaches the image.
- Precedence is the same as outside a container: real environment variables (that is, `-e` / `--env-file` /
  compose) beat the built-in defaults.

## Health check and logs

```bash
docker inspect --format '{{.State.Health.Status}}' autoops
docker logs -f autoops
curl -fsS http://localhost:5000/api/health
# Windows PowerShell 5.1: curl is an alias of Invoke-WebRequest, so use curl.exe -fsS ...
```

- The health check is a small Python one-liner (no curl inside the image): it calls
  `http://127.0.0.1:5000/api/health` every 30 s with a 10 s timeout, after a 60 s start-up grace period,
  and gives up after 3 consecutive failures.
- On a fresh volume the status is `starting` for a while: the first start creates the database, the tables
  and the three keys. `healthy` means the API really answered `200`; `unhealthy` means it did not for the
  last three checks.

## Extension modules

The image ships **no** extension modules (`*.mod.ops_ext` is excluded from the build context). Upload them
from the repository root under *System settings → Extension modules*:

| File | What it adds |
| --- | --- |
| `hello-bastion-1.1.1.mod.ops_ext` | The small demo module |
| `js-demo-1.0.1.mod.ops_ext` | The JavaScript demo module |
| `rdp-gateway-1.2.2.mod.ops_ext` | The RDP gateway — uploads and shows its pages, but its Windows binary cannot run here, so port 4489 stays idle |

Uploaded modules are stored in the data volume, so they survive container restarts and upgrades.

## Upgrade

```bash
docker compose build --pull && docker compose up -d
```

- `build --pull` fetches the newer base images and rebuilds the image; `up -d` recreates the container on
  the new image.
- The `autoops-data` volume is not touched — it is mounted again into the new container. Back it up before
  a major upgrade anyway ([Data and backup](#data-and-backup)).
- There is no separate migration step: the backend upgrades its database in place when the container
  starts, so the volume can move straight from the old image to the new one.
- With plain `docker run` rather than compose: build the new `autoops-bastion:latest`, then
  `docker rm -f autoops` and run the same `docker run` command again with the same
  `-v autoops-data:/app/data`.

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| `docker info --format '{{.OSType}}'` prints `windows` | The engine is in Windows-container mode and cannot run this image. Switch Docker Desktop back to Linux containers (tray icon), or use a Linux Docker engine. `linux` is the expected value. |
| `docker run` reports that port 5000 is already allocated | Another service is on 5000. Publish a different host port, `-p 5001:5000`, and open `http://localhost:5001`. The container port stays 5000. |
| The build stalls inside `npm ci` | The build has no working route to the npm registry. Fix the proxy/network for the build first; as a **fallback only**, build `dist/` on the host and put it into the build context instead of relying on the in-image build. |
| The web page answers but the AI assistant returns `400 AI_NOT_CONFIGURED` | `DEEPSEEK_API_KEY` is empty. Set it (and `AI_ENABLED=1`) and recreate the container. |
| Audit timestamps are hours off | Set the time zone: `-e TZ=Asia/Shanghai` on `docker run`, or `TZ` in `docker-compose.yml`, then recreate the container. |
| `mstsc`/RDP against port 4489 fails | Expected in this image: the RDP gateway module ships a Windows binary and cannot run in the Linux container. Use a native install for it. |
| A recreated container "lost everything" | It was started without the `-v autoops-data:/app/data` mount, or with a different volume name. Recreate it with the original volume before writing anything into the empty one. |

---

# Deploy with Docker (Windows containers)

`Dockerfile.windows` and `docker-compose.windows.yml` run the same AutoOps in a **Windows container**. The
image is built from a single Windows base image, `windows/servercore:ltsc2025`: a `frontend` stage downloads
the Node 22 zip and compiles the web UI there, and the runtime stage of the same base installs Python 3.13.9
from the official python.org installer together with `bastion-backend/requirements.txt`. Only the Windows
base image comes from a registry; Node and Python come from nodejs.org and python.org, so Docker Hub is not
required.

Choose this variant when you need the Windows-only features: WinRM assets, the ComputerUse host agent and
the RDP gateway executable. SSH assets, policies, the audit trails, session replay and the web UI behave
exactly as they do in the Linux image; the cost is a larger image and a slower build.

Verified on Windows 11 25H2 with Docker Desktop 4.99 and process isolation: `docker run --isolation=process
-p 5000:5000 -p 2222:2222 -p 4489:4489 -v <volume>:C:\data` reports `healthy` after **25 seconds**;
`/api/health` answers `200`, `admin`/`admin123` signs in, the SSH gateway answers `SSH-2.0-BastionGW_1.0` on
2222, extension-module installs succeed (`rdp-gateway-1.2.2` included) and the RDP gateway module serves port
4489.

## Prerequisites

- **A Windows host running Windows containers.** Enable the `Containers` and `Microsoft-Hyper-V` features
  from an elevated PowerShell and reboot:

  ```powershell
  Enable-WindowsOptionalFeature -Online -FeatureName Containers,Microsoft-Hyper-V -All
  docker info --format '{{.OSType}}'    # must print: windows
  ```

- **Windows 11 client hosts must use process isolation.** The default Hyper-V isolation fails with
  `hcs::CreateComputeSystem ...: Invalid Signature.`, so every build and run below passes
  `--isolation=process`, and `docker-compose.windows.yml` sets `isolation: process`.
- **Base tag versus host build.** The image is built on `ltsc2025`; it runs on a host of the same or a
  newer build. An older host needs `--build-arg BASE_TAG=ltsc2022`.
- **Disk and network.** One base image is pulled, `windows/servercore:ltsc2025`, about **5.6 GB**; the
  finished image is about **6 GB**. Node and Python are downloaded from nodejs.org and python.org during the
  build, so Docker Hub is not required. The pull needs a stable connection: on a thin link it is slow
  (measured on the test host, about 30 KB/s direct against about 9 MB/s through a proxy).
- No Python and no Node.js on the host: both live inside the image.

Smoke-test the engine before starting the long build:

```powershell
docker run --rm --isolation=process mcr.m.daocloud.io/windows/nanoserver:ltsc2025 cmd /c "echo hello"
```

## What this image adds over the Linux image

| Area | Linux image | Windows image |
| --- | --- | --- |
| WinRM targets (web terminal to a Windows host) | Not available | Works |
| ComputerUse host agent (the AI drives a Windows desktop) | Not available | Works |
| Rust RDP gateway module (`bastion-rdp-gateway.exe`) | Not available; port 4489 idle | Runs; port 4489 serves RDP |
| SSH assets, web terminal over SSH, SFTP, policies, the four audit trails, session replay | Work | Work |
| Web UI, module UI and JS pages, AI assistant | Work | Work |
| Image size | Debian slim (`python:3.13-slim-bookworm`) | one `windows/servercore` pull (~5.6 GB), ~6 GB finished image; Node and Python from nodejs.org / python.org, no Docker Hub image |

## Build the image

Run this **from the repository root** — the build context needs `Dockerfile.windows`,
`bastion-backend/`, `ant-design-pro/` and `docker/`:

```powershell
docker build --isolation=process -f Dockerfile.windows -t autoops-bastion:windows .

# mcr.microsoft.com slow or unreachable (common in China): mirror the Windows base image
docker build --isolation=process -f Dockerfile.windows -t autoops-bastion:windows `
  --build-arg BASE_REGISTRY=mcr.m.daocloud.io

# older host build than ltsc2025
docker build --isolation=process -f Dockerfile.windows -t autoops-bastion:windows `
  --build-arg BASE_TAG=ltsc2022
```

The build has two stages on the same base image — Python is installed from the official python.org
installer rather than a separate Python base image, which keeps the result roughly 4 GB smaller and avoids a
Docker Hub pull:

| Stage | Base | What it does |
| --- | --- | --- |
| `frontend` | `${BASE_REGISTRY}/windows/servercore:${BASE_TAG}` | downloads the Node 22 zip (`NODE_VERSION=22.20.0`, Node ships no Windows container image any more) and builds the web UI with `npm ci` and `npm run build` |
| `runtime` | the same `${BASE_REGISTRY}/windows/servercore:${BASE_TAG}` | installs Python 3.13.9 from the python.org installer (`PYTHON_VERSION`), installs `bastion-backend/requirements.txt`, copies the backend, the built `dist/` and `docker/`, creates `C:\data\instance` |

Build arguments:

| Argument | Default | Use it to |
| --- | --- | --- |
| `BASE_TAG` | `ltsc2025` | match an older host build (`ltsc2022`) |
| `BASE_REGISTRY` | `mcr.microsoft.com` | pull the Windows base image from a mirror |
| `PYTHON_VERSION` | `3.13.9` | install another Python 3.13.x release |
| `NODE_VERSION` | `22.20.0` | pin another Node 22 release for the UI build |

## Run the container

```powershell
docker run -d --name autoops-win --isolation=process `
  -p 5000:5000 -p 2222:2222 -p 4489:4489 `
  -v autoops-data:C:\data autoops-bastion:windows
```

The entry point `C:\app\docker\entrypoint.ps1` creates `C:\data\instance`, prints the web/API address, the
health-check address, the gateway address, the data directory and the Python version, then runs
`python run.py --host 0.0.0.0 --port 5000 --gateway-host 0.0.0.0 --gateway-port 2222`.
`BASTION_PORT` and `BASTION_GATEWAY_PORT` change the ports, `BASTION_LOG_LEVEL` sets the log level, and
`BASTION_CONTAINER_NO_GATEWAY=1` adds `--no-gateway`.

## Run with Docker Compose

`docker-compose.windows.yml` wraps the same run command and adds `isolation: process`,
`restart: unless-stopped`, the health check and `TZ=Asia/Shanghai`:

```powershell
docker compose -f docker-compose.windows.yml up -d --build
docker compose -f docker-compose.windows.yml logs -f
docker compose -f docker-compose.windows.yml down
```

- `up -d --build` builds `Dockerfile.windows` if needed, then starts the container
  `autoops-bastion-windows` in the background.
- `down` stops and removes the container but **keeps** the `autoops-data` volume; `down -v` deletes the
  volume and the data with it.
- The compose file already sets `isolation: process`, so it works on a Windows 11 client host as it is.

## First login

1. Open `http://localhost:5000`.
2. Sign in as user `admin` with the password `admin123`.
3. The UI forces a password change on that first login.

Locked yourself out? Reset the administrator password inside the container:

```powershell
docker exec -it autoops-win powershell -NoProfile -Command "Set-Location C:\app\bastion-backend; python run.py --reset-admin"
```

## Ports

| Port | Purpose |
| --- | --- |
| 5000 | Web UI and REST API; the health check is `GET /api/health` |
| 2222 | SSH gateway — `ssh -p 2222 <user>@<host>` |
| 4489 | RDP gateway module — usable in this image, unlike the Linux one (see [Using the RDP gateway module](#using-the-rdp-gateway-module)) |

Publishing is controlled by `-p` (or the compose `ports:` list); `EXPOSE` in the image only documents the
ports.

## Data and backup

Everything writable lives in the volume at `C:\data`:

| Path | Contents |
| --- | --- |
| `instance\bastion.db` | SQLite database: users, hosts, assets, grants, policies, audit records |
| `instance\secret.key`, `instance\fernet.key` | Session signing key and the key that encrypts asset credentials |
| `instance\gateway_host_rsa.key` | SSH gateway host key |
| `instance\` (rest) | Session recordings and the installed extension modules |

Back up the volume with `docker cp` while the container is stopped:

```powershell
docker stop autoops-win
docker cp autoops-win:C:\data .\autoops-data-backup
docker start autoops-win
```

As in the Linux image, **the data dies with the container** when no volume is mounted: a container started
without `-v autoops-data:C:\data` begins with an empty `C:\data`, and `docker rm` takes the database, the
keys and the recordings with it. Keep the volume, and keep a copy of it off the host; the key files matter
most, because a database copied onto different keys leaves the stored asset credentials undecryptable.

## Environment variables

The defaults inside the container:

| Variable | Default | Purpose |
| --- | --- | --- |
| `BASTION_INSTANCE_DIR` | `C:\data\instance` | Data directory inside the volume |
| `BASTION_HOST` / `BASTION_PORT` | `0.0.0.0` / `5000` | Web and API listen address and port |
| `BASTION_GATEWAY_ENABLED` | `1` | Set to `0` to turn the SSH gateway off |
| `BASTION_GATEWAY_HOST` / `BASTION_GATEWAY_PORT` | `0.0.0.0` / `2222` | SSH gateway address and port |
| `BASTION_SERVE_FRONTEND` / `BASTION_FRONTEND_DIST` | `1` / `C:\app\ant-design-pro\dist` | Serve the built UI from the image |
| `BASTION_CONTAINER_NO_GATEWAY` | empty | `1` starts with `--no-gateway` |
| `BASTION_LOG_LEVEL` | empty | Passed on as `--log-level` |
| `TZ` | `Asia/Shanghai` | Time zone inside the container |
| `AI_ENABLED` | empty (off) | Set to `1` to switch the AI assistant on |
| `DEEPSEEK_API_KEY` | empty | Model credential; without it `/api/ai/chat` answers `400 AI_NOT_CONFIGURED` |
| `AI_MODEL` | `deepseek-flash` | Model name |
| `BASTION_ADMIN_USERNAME` / `BASTION_ADMIN_PASSWORD` | `admin` / `admin123` | Administrator created on first start |

Set them with `-e`, with `--env-file .env` (copy `bastion-backend\.env.example` and uncomment what you
need), or in the `environment:` block of `docker-compose.windows.yml`, where the AI values are already
present but commented out.

- **Leave the secrets empty and they generate themselves**: `BASTION_SECRET_KEY`, `BASTION_JWT_SECRET`
  and `BASTION_FERNET_KEY` are written into the volume on the first start. Changing them later invalidates
  existing logins and makes the stored asset credentials undecryptable.
- **Never commit `.env`**: it is git-ignored, and `.dockerignore` keeps `bastion-backend/.env` out of the
  build context, so it never reaches the image.

## Health check and logs

```powershell
docker inspect --format '{{.State.Health.Status}}' autoops-win
docker logs -f autoops-win
curl.exe -fsS http://localhost:5000/api/health
```

- The health check is PowerShell (`Invoke-WebRequest` against `http://127.0.0.1:5000/api/health`) every
  30 s with a 10 s timeout, a **90 s** start-up grace period and 3 retries. The longer grace period covers
  the slower first start of the Windows image.
- `starting` on a fresh volume is normal: the first start creates the database, the tables and the three
  keys. `healthy` means the API answered `200`. On the verified host the container went from `docker run` to
  `healthy` in about **25 seconds**.

## Using the RDP gateway module

This is the image where the RDP gateway makes sense — the module ships a Windows executable that the Linux
image cannot run.

1. Upload `rdp-gateway-1.2.2.mod.ops_ext` from the repository root under *System settings → Extension
   modules*. The image ships no module.
2. The installed module runs `bin\bastion-rdp-gateway.exe` inside the container and listens on **4489**;
   both the `docker run` example and `docker-compose.windows.yml` publish that port. If you changed the
   host port, point the client at the one you published.
3. Connect the RDP client to `localhost:4489` (or `<host>:4489`) and pick the target machine in the RDP
   gateway page; the connection is audited like any other session.

If port 4489 is reachable but no RDP server answers, check that the module is installed and enabled — the
port is published by the container whether or not the module is running.

This was verified on the Windows 11 25H2 test host: the installed `rdp-gateway-1.2.2` module starts
`bastion-rdp-gateway.exe` inside the container and port 4489 is reachable from the host.

## Upgrade

```powershell
docker compose -f docker-compose.windows.yml build --pull && docker compose -f docker-compose.windows.yml up -d
```

- `build --pull` refetches the Windows base image and rebuilds; `up -d` recreates the container on the new
  image.
- The `autoops-data` volume is not touched. Back it up before a major upgrade ([Data and
  backup](#data-and-backup)).
- There is no separate migration step: the backend upgrades its database in place at start-up.
- With plain `docker run` instead of compose: rebuild `autoops-bastion:windows`, then `docker rm -f
  autoops-win` and repeat the same `docker run` command with the same `-v autoops-data:C:\data`.
- If the new base tag no longer matches the host, rebuild with `--build-arg BASE_TAG=ltsc2022` as before.

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| `hcs::CreateComputeSystem ...: Invalid Signature.` | The default Hyper-V isolation on a Windows 11 client host. Add `--isolation=process` to `docker build` and `docker run`; compose needs `isolation: process` (it is already set in `docker-compose.windows.yml`). |
| The first pull crawls or times out on `mcr.microsoft.com` | Mirror the base image: `--build-arg BASE_REGISTRY=mcr.m.daocloud.io`. Node and Python come from nodejs.org and python.org, so they are unaffected; if those hosts are slow as well, fix the proxy/network. |
| The container fails to start with a version-mismatch error | The base image tag is newer than the host build. Rebuild with `--build-arg BASE_TAG=ltsc2022` and run that image; `docker version` shows the host build. |
| `docker run` reports that port 5000 (or 2222, 4489) is already allocated | Publish another host port, `-p 5001:5000`, and open `http://localhost:5001`; the container port does not change. |
| `docker info --format '{{.OSType}}'` prints `linux` | The engine is in Linux-container mode. Switch Docker Desktop back to Windows containers before building or running this image. |
| The build fails while downloading `node-v22.20.0-win-x64.zip` | The build host cannot reach `nodejs.org`. Fix the proxy/network, or pre-build `dist/` on the host and place it in the build context as a fallback. |
| Health status stays `starting` for a long time | The Windows health check has a 90 s grace period; if it turns `unhealthy`, read `docker logs -f autoops-win`. |
| Installing an extension module returns HTTP 500 and the log shows `WinError 3` (`SetFileInformationByHandle`) | An older image on a Windows named volume: `os.replace` cannot move the file onto the volume, so the install fails. The current image falls back to a copy or an in-place write in `store.replace_tree` and `_write_json_atomic`; rebuild the image to pick the fix. |

---
