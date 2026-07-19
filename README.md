# SonarQube + Claude Code (MCP) — local setup

A self-contained kit to run a **local SonarQube Server** in Docker and connect it to
**Claude Code** via **MCP**, so the `sonarqube:*` skills (`sonar-analyze`,
`sonar-list-issues`, `sonar-quality-gate`, `sonar-coverage`, `sonar-duplication`,
`sonar-dependency-risks`, `sonar-fix-issue`) work.

> 🇺🇦 Українська інструкція: [`docs/setup.uk.md`](docs/setup.uk.md)
> 🇬🇧 English guide: [`docs/setup.en.md`](docs/setup.en.md)

## What's here

| File | Purpose |
|------|---------|
| `docker-compose.yml` | Brings up `sonarqube:community` on `http://localhost:9001` |
| `docs/setup.en.md` | Full step-by-step setup (English) |
| `docs/setup.uk.md` | Повна покрокова інструкція (українською) |

## Quick start

```bash
# 1. Start SonarQube (first boot takes ~1-2 min)
docker compose up -d
docker compose logs -f sonarqube   # wait for: "SonarQube is operational"

# 2. Open http://localhost:9001, log in admin / admin, change the password.

# 3. Install the CLI, log in, connect MCP, then restart Claude Code.
#    See docs/setup.en.md (or docs/setup.uk.md) for the exact commands.
```

> **Linux hosts only:** SonarQube's embedded Elasticsearch needs a higher mmap limit.
> Run `sudo sysctl -w vm.max_map_count=262144` before `docker compose up`. Not needed
> on Docker Desktop (macOS/Windows).

> ⚠️ **`sonar analyze` does not run Java quality rules against a self-hosted Server** —
> use *SonarQube for IDE* (IntelliJ plugin) or a Gradle server scan for the real
> analysis. Details in the setup docs.

---

# SonarQube + Claude Code (MCP) — локальне налаштування

Готовий набір, щоб підняти локальний **SonarQube Server** у Docker і підключити його до
**Claude Code** через **MCP** — щоб працювали скіли `sonarqube:*`.

## Швидкий старт

```bash
# 1. Підняти SonarQube (перший старт ~1-2 хв)
docker compose up -d
docker compose logs -f sonarqube   # чекати рядок: "SonarQube is operational"

# 2. Відкрити http://localhost:9001, увійти admin / admin, змінити пароль.

# 3. Встановити CLI, залогінитись, підключити MCP, перезапустити Claude Code.
#    Точні команди — у docs/setup.uk.md.
```

Повна інструкція: [`docs/setup.uk.md`](docs/setup.uk.md).
