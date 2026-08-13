# main1c — 1C:Enterprise AI Development Workspace

Рабочее пространство для разработки на платформе 1С:Предприятие 8.3 с использованием opencode.

## Структура проекта

```
.
├── .opencode/          — навыки (skills) и документация по форматам 1С
│   ├── docs/           — спецификации XML-форматов, DSL, гайды
│   └── skills/         — 55 навыков (meta-compile, form-compile, db-*, web-* и др.)
├── src/                — исходники конфигурации (XML-выгрузка, не версионируется)
├── ext/                — исходники расширения конфигурации
├── dist/               — готовые артефакты (CFE/CF/EPF/ERF)
├── openspec/           — спецификации изменений (changes/specs/archive)
├── tmp/                — временные файлы
├── AGENTS.md           — правила разработки и Skills-First подход
└── opencode.json       — конфигурация opencode (MCP-серверы)
```

## Требования

- 1С:Предприятие 8.3.24+
- Windows PowerShell 5.1+
- Git
- Docker (для `bsl-lsp-bridge` MCP)

## Подключённые MCP-серверы

| Сервер | Назначение |
|---|---|
| `rlm-tools-bsl` | Поиск и навигация по коду 1С/BSL |
| `bsl-lsp-bridge` | Анализ BSL через LSP (Docker) |
| `playwright` | Веб-клиент 1С, UI-тесты |
| `context-mode` | Контекст-менеджер сессии |

## Быстрый старт

1. Откройте проект в `opencode`.
2. Инициализируйте проект: `/1c-project-init`.
3. Выгрузите конфигурацию: `/db-dump-xml`.
4. Добавляйте объекты через `/meta-compile`, формы — `/form-compile`, отчёты — `/skd-compile`.

## Git-заметки

- `src/`, `tmp/`, `.env`, `.v8-project.json` исключены из версионирования.
- Артефакты `dist/` версионируются.
- `mcp-bsl-lsp-bridge/` — отдельный проект с собственным репозиторием.
