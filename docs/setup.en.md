# SonarQube + Claude Code (MCP) — local setup

How to run a local **SonarQube Server** in Docker and connect it to Claude Code via
**MCP**, so the `sonarqube:*` skills (`sonar-analyze`, `sonar-list-issues`,
`sonar-quality-gate`, `sonar-coverage`, `sonar-duplication`, `sonar-dependency-risks`,
`sonar-fix-issue`) work.

> This file is for a **human and an agent** (Claude). If you are an agent asked to
> "set up SonarQube / run sonar", follow the steps below in order.

---

## Prerequisites

- **Docker** running (Docker Desktop on Windows/macOS, or native on Ubuntu).
- A browser on the host (for the interactive CLI login).
- Claude Code.

---

## ⚠️ Important for agents: sandbox

An agent's shell tools (`Bash`/`PowerShell`) may run in a **sandbox** whose filesystem
is **isolated from the host** (writes to `~/...` don't reach the real machine). Tell-tale
sign: the agent sees `sonar` installed, but `Test-Path`/`ls` in the user's own terminal
does not.

Consequences:
- **`sonar auth login` and `sonar integrate claude` must be run by the USER in their own
  host terminal** — not the agent. The CLI explicitly blocks agent login:
  *"Must be run manually — agents cannot authenticate themselves."*
- **Docker is usually shared** (the daemon is reachable via socket/pipe, not the FS), so a
  SonarQube container the agent brought up is genuinely reachable by the user on `localhost`.
- **The MCP server is wired only at Claude Code session start.** After
  `sonar integrate claude` you must **restart the session**, otherwise the
  `mcp__sonarqube__*` tools won't appear.

---

## Step 1 — Start SonarQube in Docker (compose)

From the root of this project:

```bash
docker compose up -d
```

This brings up `sonarqube:community` and publishes it on **http://localhost:9001**
(host port **9001** is deliberate: `9000` is often taken by other local apps, e.g. a
Spring Boot Actuator management port. If `9000` is free, change the mapping in
`docker-compose.yml` to `"9000:9000"`).

- **Ubuntu / native Linux Docker only:** the embedded Elasticsearch will crash without a
  high enough `vm.max_map_count`. Run it BEFORE `docker compose up`:
  ```bash
  sudo sysctl -w vm.max_map_count=262144
  echo 'vm.max_map_count=262144' | sudo tee -a /etc/sysctl.conf   # persistent
  ```
  Not needed on **macOS / Windows (Docker Desktop)**.

Wait until it's ready:
```bash
docker compose logs -f sonarqube   # wait for: "SonarQube is operational"
```

Open **http://localhost:9001**, log in with `admin` / `admin`, and **change the password**
(mandatory — otherwise the CLI login won't succeed).

> If SonarQube was previously started via `docker run --name sonarqube`, remove the old
> container first so the name doesn't clash: `docker rm -f sonarqube`. The volumes
> (`sonarqube_data`/`sonarqube_extensions`/`sonarqube_logs`) are reused — data and
> password are preserved.

Stop / tear down:
```bash
docker compose down            # stop (data in volumes is kept)
docker compose down -v         # + delete data (full reset)
```

---

## Step 2 — Install `sonarqube-cli`

| OS | Command |
|----|---------|
| **Windows (PowerShell)** | `irm https://raw.githubusercontent.com/SonarSource/sonarqube-cli/refs/heads/master/user-scripts/install.ps1 \| iex` |
| **Ubuntu / macOS** | `curl -o- https://raw.githubusercontent.com/SonarSource/sonarqube-cli/refs/heads/master/user-scripts/install.sh \| bash` |

After installing, **open a new terminal** (or `source ~/.bashrc` / `~/.zshrc`) so `sonar`
is picked up from PATH. Check: `sonar --help`.

If the CLI is already installed — update it: `sonar self-update`.

---

## Step 3 — Log the CLI in (done by the user, interactively)

```bash
sonar auth login -s http://localhost:9001   # self-hosted server
sonar auth status                             # should report success
```

For SonarQube Cloud instead:
- EU: `sonar auth login -o <org-key>`
- US: `sonar auth login -o <org-key> -s https://sonarqube.us`

Login opens a browser; the token is stored in the system keychain and never reaches the chat.

### Headless / CI (no browser)

With no browser, for a self-hosted server use environment variables (a User Token
generated in the UI: *My Account → Security*):
```bash
export SONARQUBE_CLI_TOKEN=<UserToken>
export SONARQUBE_CLI_SERVER=http://localhost:9001
```

---

## Step 4 — Connect MCP to Claude Code

```bash
sonar integrate claude            # current project only
sonar integrate claude --global   # globally (all projects)
```

This installs the **MCP server** (`~/.claude.json`) and **secret-scanning hooks**
(`~/.claude/settings.json`, `~/.claude/hooks/sonar-secrets/...`).

---

## Step 5 — Restart the Claude Code session

Close and reopen Claude Code. The new session exposes
`mcp__sonarqube__run_advanced_code_analysis` / `mcp__sonarqube__analyze_code_snippet` /
`mcp__sonarqube__analyze_file_list`, and the `sonarqube:*` skills start working.

Agent-side check: if none of `mcp__sonarqube__*` is available — the integration isn't
finished or the session wasn't restarted.

---

## Quick health check

```bash
docker compose ps                                   # container up
sonar auth status                                    # authenticated
curl -sf http://localhost:9001/api/system/status     # {"status":"UP"}
```

---

## ⚠️ CLI `sonar analyze` does NOT run Java analysis against a self-hosted Server

**Verified empirically:** against a local SonarQube **Server** (community, Docker), the
`sonar analyze` command **does not run the Java quality rules**. It only does file listing
+ a secrets scan, and the quality pass always returns `✅ No issues found` — even on a file
with obvious problems (duplicated literal S1192, `==` on strings, an unused variable).

Why: the `analyze` quality engine is built for SonarQube **Cloud** — all adjacent features
are flagged "Cloud only" (`agentic`, `remediate`, Vortex), and `--project` is documented as
a "SonarQube **Cloud** project key". Against a self-hosted Server the language analyzers
aren't loaded → the Java rules silently do nothing.

> ❌ **Do not rely on `sonar analyze` as a full code-quality check here.**
> "0 issues" from the CLI **guarantees nothing**. For comparison: *SonarQube for IDE*
> against the same server finds dozens of issues (S1710, S1192, S3776, S1128, S4502,
> S5122, etc.).

What the CLI *does* work for against a Server: `analyze secrets` (secrets scan),
`list issues` / `list projects`, `api` (raw API calls). For an http server the secrets scan
needs `SONAR_SECRETS_ALLOW_UNSECURE_HTTP=true` (otherwise `⚠️ Authentication was not
successful`). The `⚠️ Vortex agentic analysis skipped` line is normal (Vortex is Cloud-only).

### What to use for real full analysis

| Method | What it gives | Cost |
|--------|---------------|------|
| **SonarQube for IDE** (IntelliJ plugin) | Full Java analysis (uses the IDE's compiled classpath + the server profile). This is what finds all the issues. | Already installed; report in the *Findings* tab |
| **Server scan via Gradle** (`org.sonarqube` + JaCoCo) | Dashboard on `localhost:9001`, quality gate, coverage, duplication | Changes in `build.gradle.kts` + `libs.versions.toml` |

---

## Common problems

| Symptom | Cause / fix |
|---------|-------------|
| `sonar: command not found` after install | New terminal not opened / PATH not refreshed. Open a new terminal or `source` your profile. |
| Container starts then immediately dies (Ubuntu) | `vm.max_map_count` too low → `sudo sysctl -w vm.max_map_count=262144`. |
| `docker compose up` → `container name "sonarqube" is already in use` | Leftover container from `docker run`. Remove it: `docker rm -f sonarqube`. |
| Port `9001`/`9000` already in use | Change the mapping in `docker-compose.yml`: `"<free>:9000"`. |
| Login fails on a fresh server | Default `admin`/`admin` password not changed in the web UI. |
| `mcp__sonarqube__*` don't appear | Claude Code session not restarted after `sonar integrate claude`. |
| Agent sees `sonar`, user doesn't | The agent's sandbox is isolated from the host — do the integration in the user's terminal (see the sandbox section). |
| `sonar analyze` always prints `No issues found` | Against a self-hosted Server the CLI doesn't run Java rules (Cloud-only engine). Use SonarQube for IDE or a Gradle server scan — see the section above. |
| `analyze secrets` prints `⚠️ Authentication was not successful` | Server on `http://` — set `SONAR_SECRETS_ALLOW_UNSECURE_HTTP=true` (or move to `https://`). |
| `⚠️ Vortex agentic analysis skipped` | Not an error: Vortex is SonarQube **Cloud** only, absent on a self-hosted Server. Ignore. |

---

## SonarQube skills (after MCP is connected)

| Skill | Purpose |
|-------|---------|
| `sonarqube:sonar-analyze` | Analyze a file/snippet for quality & security issues |
| `sonarqube:sonar-list-issues` | Search/filter issues by project, branch, PR |
| `sonarqube:sonar-fix-issue` | Fix a specific issue by rule key + location |
| `sonarqube:sonar-quality-gate` | Quality gate status (pass/fail + conditions) |
| `sonarqube:sonar-coverage` | Files with low coverage + uncovered lines |
| `sonarqube:sonar-duplication` | Code duplication |
| `sonarqube:sonar-dependency-risks` | SCA — dependency risks |
| `sonarqube:sonar-integrate` | (Re)configure CLI + MCP + hooks |
