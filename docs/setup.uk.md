# SonarQube + Claude Code (MCP) — локальне налаштування

Інструкція, як підняти локальний **SonarQube Server** у Docker і підключити його до
Claude Code через **MCP**, щоб працювали скіли `sonarqube:*` (`sonar-analyze`,
`sonar-list-issues`, `sonar-quality-gate`, `sonar-coverage`, `sonar-duplication`,
`sonar-dependency-risks`, `sonar-fix-issue`).

> Цей файл — для людини **і** для агента (Claude). Якщо ти агент і тобі доручили
> «налаштувати SonarQube / прогнати сонар», пройди кроки нижче по порядку.

---

## Що потрібно на старті

- Запущений **Docker** (Docker Desktop на Windows/macOS, або нативний на Ubuntu).
- Браузер на хості (для інтерактивного логіну CLI).
- Claude Code.

---

## ⚠️ Важливо для агента: sandbox

Shell-інструменти агента (`Bash`/`PowerShell`) можуть виконуватись у **пісочниці**,
файлова система якої **ізольована від хоста** (запис у `~/...` не потрапляє на реальну
машину). Ознака: агент бачить встановлений `sonar`, а `Test-Path`/`ls` у терміналі
користувача його не бачить.

Наслідки:
- **`sonar auth login` та `sonar integrate claude` має виконувати КОРИСТУВАЧ у своєму
  терміналі на хості** — не агент. CLI прямо блокує агентський логін:
  *"Must be run manually — agents cannot authenticate themselves."*
- **Docker зазвичай спільний** (демон доступний через socket/pipe, не через ФС), тож
  контейнер SonarQube, піднятий агентом, реально доступний користувачу на `localhost`.
- **MCP-сервер підключається лише на старті сесії Claude Code.** Після
  `sonar integrate claude` треба **перезапустити сесію**, інакше інструменти
  `mcp__sonarqube__*` не зʼявляться.

---

## Крок 1 — Підняти SonarQube в Docker (compose)

З кореня цього проєкту:

```bash
docker compose up -d
```

Це піднімає `sonarqube:community` і публікує його на **http://localhost:9001**
(порт хоста **9001** обрано навмисно: `9000` часто зайнятий іншими локальними
застосунками, напр. management-портом Spring Boot Actuator. Якщо `9000` вільний —
зміни маппінг у `docker-compose.yml` на `"9000:9000"`).

- **Тільки Ubuntu / нативний Linux Docker:** вбудований Elasticsearch впаде без
  достатнього `vm.max_map_count`. Виконати ДО `docker compose up`:
  ```bash
  sudo sysctl -w vm.max_map_count=262144
  echo 'vm.max_map_count=262144' | sudo tee -a /etc/sysctl.conf   # постійно
  ```
  На **macOS / Windows (Docker Desktop)** цього не треба.

Дочекатися готовності:
```bash
docker compose logs -f sonarqube   # чекати рядок: "SonarQube is operational"
```

Відкрити **http://localhost:9001**, увійти `admin` / `admin`, **змінити пароль**
(обовʼязково — інакше CLI-логін не пройде).

> Якщо SonarQube вже піднятий раніше через `docker run --name sonarqube`, спершу
> прибери старий контейнер, щоб імʼя не конфліктувало: `docker rm -f sonarqube`.
> Volumes (`sonarqube_data`/`sonarqube_extensions`/`sonarqube_logs`) переʼіспользуються —
> дані й пароль збережуться.

Зупинити / прибрати:
```bash
docker compose down            # зупинити (дані у volumes лишаються)
docker compose down -v         # + видалити дані (повний ресет)
```

---

## Крок 2 — Встановити `sonarqube-cli`

| ОС | Команда |
|----|---------|
| **Windows (PowerShell)** | `irm https://raw.githubusercontent.com/SonarSource/sonarqube-cli/refs/heads/master/user-scripts/install.ps1 \| iex` |
| **Ubuntu / macOS** | `curl -o- https://raw.githubusercontent.com/SonarSource/sonarqube-cli/refs/heads/master/user-scripts/install.sh \| bash` |

Після встановлення **відкрити новий термінал** (або `source ~/.bashrc` / `~/.zshrc`),
щоб `sonar` підхопився з PATH. Перевірка: `sonar --help`.

Якщо CLI вже стоїть — оновити: `sonar self-update`.

---

## Крок 3 — Залогінити CLI (робить користувач, інтерактивно)

```bash
sonar auth login -s http://localhost:9001   # self-hosted server
sonar auth status                             # має показати успіх
```

Варіанти для SonarQube Cloud:
- EU: `sonar auth login -o <org-key>`
- US: `sonar auth login -o <org-key> -s https://sonarqube.us`

Логін відкриває браузер; токен зберігається у системному keychain і не потрапляє в чат.

### Headless / CI (без браузера)

Якщо браузера нема, для self-hosted сервера — через змінні середовища
(User Token, згенерований у UI: *My Account → Security*):
```bash
export SONARQUBE_CLI_TOKEN=<UserToken>
export SONARQUBE_CLI_SERVER=http://localhost:9001
```

---

## Крок 4 — Підключити MCP до Claude Code

```bash
sonar integrate claude            # тільки поточний проєкт
sonar integrate claude --global   # глобально (усі проєкти)
```

Це встановлює **MCP-сервер** (`~/.claude.json`) і **secret-scanning хуки**
(`~/.claude/settings.json`, `~/.claude/hooks/sonar-secrets/...`).

---

## Крок 5 — Перезапустити сесію Claude Code

Закрити й відкрити Claude Code заново. У новій сесії зʼявляться інструменти
`mcp__sonarqube__run_advanced_code_analysis` / `mcp__sonarqube__analyze_code_snippet`
/ `mcp__sonarqube__analyze_file_list`, і скіли `sonarqube:*` запрацюють.

Перевірка з боку агента: якщо жоден із `mcp__sonarqube__*` не доступний —
інтеграцію не завершено або сесію не перезапущено.

---

## Швидка перевірка справності

```bash
docker compose ps                                   # контейнер піднятий
sonar auth status                                    # автентифікація ок
curl -sf http://localhost:9001/api/system/status     # {"status":"UP"}
```

---

## ⚠️ CLI `sonar analyze` НЕ робить Java-аналіз проти self-hosted Server

**Перевірено емпірично:** проти локального SonarQube **Server** (community, Docker)
команда `sonar analyze` **не запускає Java-правила якості**. Вона робить лише listing
файлів + secrets-скан, а quality-пас завжди повертає `✅ No issues found` — навіть на файлі
з очевидними проблемами (дубльований літерал S1192, `==` на рядках, невживана змінна).

Причина: движок якості `analyze` заточений під SonarQube **Cloud** — усі суміжні фічі
позначені «Cloud only» (`agentic`, `remediate`, Vortex), а `--project` описаний як
«SonarQube **Cloud** project key». Проти self-hosted Server мовні аналізатори не
підвантажуються → Java-правила мовчки не працюють.

> ❌ **Не покладайся на `sonar analyze` як на повну перевірку якості коду.**
> «0 issues» від CLI тут **нічого не гарантує**. Для порівняння: `SonarQube for IDE` на тому
> самому сервері знаходить десятки issues (S1710, S1192, S3776, S1128, S4502, S5122 тощо).

Що з CLI реально працює проти Server: `analyze secrets` (скан секретів), `list issues` /
`list projects`, `api` (сирі API-виклики). Для http-сервера секрет-скану потрібне
`SONAR_SECRETS_ALLOW_UNSECURE_HTTP=true` (інакше `⚠️ Authentication was not successful`).
Рядок `⚠️ Vortex agentic analysis skipped` — нормальний (Vortex лише Cloud).

### Чим робити реальний повний аналіз

| Спосіб | Що дає | Ціна |
|--------|--------|------|
| **SonarQube for IDE** (плагін IntelliJ) | Повний Java-аналіз (бере зкомпільований classpath IDE + профіль сервера). Це те, що знаходить усі issues. | Вже стоїть; звіт у вкладці *Findings* |
| **Серверний скан через Gradle** (`org.sonarqube` + JaCoCo) | Дашборд на `localhost:9001`, quality gate, coverage, дублювання | Зміни в `build.gradle.kts` + `libs.versions.toml` |

---

## Типові проблеми

| Симптом | Причина / фікс |
|---------|----------------|
| `sonar: command not found` після install | Не відкрито новий термінал / PATH не оновлено. Відкрити новий термінал або `source` профілю. |
| Контейнер стартує і одразу падає (Ubuntu) | Замалий `vm.max_map_count` → `sudo sysctl -w vm.max_map_count=262144`. |
| `docker compose up` → `container name "sonarqube" is already in use` | Лишився старий контейнер від `docker run`. Прибрати: `docker rm -f sonarqube`. |
| Порт `9001`/`9000` зайнятий | Змінити маппінг у `docker-compose.yml`: `"<вільний>:9000"`. |
| Логін не проходить на свіжому сервері | Не змінено дефолтний пароль `admin`/`admin` у веб-UI. |
| `mcp__sonarqube__*` не зʼявляються | Не перезапущено сесію Claude Code після `sonar integrate claude`. |
| Агент бачить `sonar`, а користувач ні | Sandbox агента ізольований від хоста — інтеграцію робити в терміналі користувача (див. розділ про sandbox). |
| `sonar analyze` завжди пише `No issues found` | Проти self-hosted Server CLI не ганяє Java-правила (Cloud-only движок). Користуйся SonarQube for IDE або серверним Gradle-сканом — див. розділ вище. |
| `analyze secrets` пише `⚠️ Authentication was not successful` | Сервер на `http://` — виставити `SONAR_SECRETS_ALLOW_UNSECURE_HTTP=true` (або перейти на `https://`). |
| `⚠️ Vortex agentic analysis skipped` | Не помилка: Vortex лише для SonarQube **Cloud**, на self-hosted Server його нема. Ігнорувати. |

---

## Скіли SonarQube (після підключення MCP)

| Скіл | Призначення |
|------|-------------|
| `sonarqube:sonar-analyze` | Аналіз файлу/сніпета на quality & security issues |
| `sonarqube:sonar-list-issues` | Пошук/фільтр issues по проєкту, гілці, PR |
| `sonarqube:sonar-fix-issue` | Фікс конкретного issue за rule key + локацією |
| `sonarqube:sonar-quality-gate` | Статус quality gate (pass/fail + умови) |
| `sonarqube:sonar-coverage` | Файли з низьким покриттям + непокриті рядки |
| `sonarqube:sonar-duplication` | Дублювання коду |
| `sonarqube:sonar-dependency-risks` | SCA — ризики залежностей |
| `sonarqube:sonar-integrate` | (Пере)налаштування CLI + MCP + хуків |
