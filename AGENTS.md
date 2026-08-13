# AGENTS.md — 1C:Enterprise AI Development (opencode)

Портативная AI-конфигурация для разработки на 1С:Предприятие 8.3 на базе
1C AI Development Kit. Навыки (skills) подключены в `.opencode/skills/`,
документация по форматам 1С — в `.opencode/docs/`.

## Skills-First (обязательно)

**Перед написанием любого скрипта, кода или решения — сначала проверь, есть ли подходящий skill.**

- Задача → найди skill → вызови через `Skill` tool.
- Skill нет → только тогда пиши свой код.
- НЕ генерируй свои PowerShell/BAT скрипты и XML руками, если операцию покрывает skill
  (meta-compile, form-compile, skd-compile, epf-expert, db-*, web-* и т.д.).

### Ключевые skills

| Задача | Skill |
|---|---|
| Создание/правка объектов метаданных | `meta-compile`, `meta-edit`, `meta-remove` |
| Управляемые формы | `form-compile`, `form-edit`, `form-add`, `form-remove`, `form-patterns` |
| Обработки / отчёты (EPF/ERF) | `epf-expert`, `erf-expert` |
| СКД | `skd-compile`, `skd-edit` |
| Макеты (MXL) | `mxl-expert` |
| Роли | `role-expert` |
| Подсистемы | `subsystem-expert` |
| Расширения (CFE) | `cfe-init`, `cfe-borrow`, `cfe-patch-method`, `cfe-diff` |
| Инспекция / валидация | `inspect`, `validate` |
| База данных 1С | `db-create`, `db-list`, `db-dump-cf`, `db-load-cf`, `db-update`, `db-run` |
| Веб-клиент / публикация | `1c-web-session`, `web-publish`, `web-unpublish`, `web-info`, `web-stop`, `web-test` |
| Планирование работ | `brainstorm`, `write-plan`, `subagent-dev` |
| Оптимизация запросов | `1c-query-opt` |
| Инициализация 1С-проекта | `1c-project-init` |

## MCP-First (в 1С-проектах, где MCP подключены)

| Ситуация | MCP-инструмент |
|---|---|
| Анализ кодовой базы 1С (BSL), поиск модулей/методов | `rlm-tools-bsl` (rlm_start/rlm_help/rlm_execute, 62 хелпера) |
| Синтаксис/диагностика BSL, навигация, граф вызовов | `bsl-lsp-bridge` (document_diagnostics, call_graph, definition) |
| Веб-клиент 1С, UI-тесты в браузере | `playwright` |
| Контекст-менеджер сессии | `context-mode` |
| Синтаксис/методы платформы | `1c-help` (helpsearch) — ПЕРЕД написанием кода *(требует подписки vibecoding1c.ru)* |
| Подсистемы БСП | `1c-ssl` (ssl_search) *(требует подписки vibecoding1c.ru)* |
| Шаблон кода | `1c-templates` (template_search) *(требует подписки vibecoding1c.ru)* |
| Написал BSL-код | `1c-syntax-checker` (check_syntax) *(требует подписки vibecoding1c.ru)* |
| Сложная логика/архитектура | `1c-code-checker` *(требует подписки vibecoding1c.ru)* |
| Управляемые формы XML | `1c-forms` (get_form_schema) *(требует подписки vibecoding1c.ru)* |

- Если MCP-сервер недоступен — скажи об этом явно, не «тихо» переключайся на импровизацию.
- Платные серверы vibecoding (1c-help, 1c-ssl, 1c-templates, 1c-syntax-checker,
  1c-code-checker, 1c-forms) в `opencode.json` отключены (`enabled: false`) — до покупки
  подписки используй документацию из `.opencode/docs/`.
- Локальные серверы: `rlm-tools-bsl` — Windows-служба (http://127.0.0.1:9000/mcp),
  `bsl-lsp-bridge` — Docker-контейнер `mcp-lsp-dev1c` (stdio через `docker exec`).
  Перед запуском 1С-сессии проверь их доступность.

## Правила кодирования 1С

- Следовать стандартам БСП и ITS.
- Кириллица для кода 1С (BSL), латиница для инфраструктуры (скрипты, пути).
- Табы для отступов в BSL-коде.
- UTF-8 BOM для PowerShell-скриптов с кириллицей; только ASCII-вывод в консоли.

## Workflow доработок

- Любые доработки: `/brainstorm` (сам выберет express/standard/full).
- Одна точка согласования: дизайн+план → «ок» → автономное выполнение.
- После одобрения НЕ спрашивать разрешения на каждый шаг.

## Git безопасность

- Никогда force push на main/master.
- Не коммитить .env, credentials, ключи, `~/.claude/1c-creds.json`.
- Предупреждать перед деструктивными операциями.

## Среда

- Требования: 1С:Предприятие 8.3.24+, Windows PowerShell 5.1+, Git.
- Скрипты skills вызываются как `powershell.exe -NoProfile -File .opencode/skills/<name>/scripts/<script>.ps1`.
