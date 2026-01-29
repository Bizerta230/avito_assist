# avito_assist - n8n Automation for Avito Marketplace

> Автоматизация операций на маркетплейсе Avito с помощью n8n, Claude Code, и AI

## Описание

Проект для создания workflow автоматизации Avito marketplace с использованием:
- **n8n** - платформа для workflow автоматизации
- **Claude Code** - AI-ассистент для разработки
- **n8n-mcp** - Model Context Protocol для доступа к 1,084+ n8n nodes
- **n8n-skills** - 7 Claude Code skills для экспертного руководства
- **Avito API** - интеграция с маркетплейсом

## Возможности

- ✅ Автоматические ответы на сообщения клиентов
- ✅ Обработка заказов
- ✅ Ежедневные отчёты по объявлениям
- ✅ AI-powered генерация ответов
- ✅ Синхронизация с базой данных
- ✅ Webhook интеграция с Avito

## Структура проекта

```
avito_assist/
├── Claud.md              # Главный гайд для Claude Code
├── README.md             # Этот файл
├── .gitignore            # Игнорируемые файлы
└── .claude/
    └── settings.local.json  # Настройки Claude Code (не в git)
```

## Быстрый старт

### 1. Установка n8n-skills

```bash
git clone https://github.com/czlonkowski/n8n-skills.git
cd n8n-skills
xcopy /E /I skills "%USERPROFILE%\.claude\skills\"
```

### 2. Настройка n8n-mcp

Выберите один из вариантов:

**Вариант A: Hosted Service (рекомендуется)**
```
https://dashboard.n8n-mcp.com
```

**Вариант B: NPX Local**
```bash
npx n8n-mcp
```

### 3. Конфигурация Claude Code MCP

Отредактируйте `%APPDATA%\Claude\claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "n8n-mcp": {
      "command": "npx",
      "args": ["n8n-mcp"],
      "env": {
        "MCP_MODE": "stdio",
        "LOG_LEVEL": "error",
        "N8N_API_URL": "your-n8n-url",
        "N8N_API_KEY": "your-api-key"
      }
    }
  }
}
```

### 4. Настройка n8n

1. Включите API access: Settings > API
2. Сгенерируйте API key
3. Добавьте в MCP config выше

### 5. Настройка Avito API

1. Получите credentials: https://www.avito.ru/professionals/api
2. Добавьте в n8n как OAuth2 credential

## Документация

Полная документация доступна в [Claud.md](./Claud.md) - это главный гайд для Claude Code, содержащий:

- 📚 Полный справочник по n8n-mcp инструментам
- 🎯 Руководство по 7 n8n skills
- 🔗 Интеграция с Avito API
- 💡 Примеры workflows
- 🐛 Troubleshooting
- ⚡ Quick Reference

## Примеры использования

После настройки спросите Claude Code:

```
Claude, create a workflow that automatically responds to Avito messages
Claude, build a daily statistics report for my listings
Claude, set up AI-powered customer message handler
```

## Технологии

- [n8n](https://n8n.io/) - Workflow automation platform
- [n8n-mcp](https://github.com/czlonkowski/n8n-mcp) - MCP server (1,084+ nodes, 2,709 templates)
- [n8n-skills](https://github.com/czlonkowski/n8n-skills) - 7 Claude Code skills
- [Claude Code](https://claude.com/claude-code) - AI-assisted development
- [Avito API](https://developers.avito.ru/api-catalog) - Marketplace integration

## Требования

- n8n instance (self-hosted или cloud)
- Claude Code CLI (Claude Pro subscription)
- Node.js 18+
- Avito Developer Account
- Git

## Безопасность

⚠️ **Важно:** Никогда не коммитьте:
- API keys и credentials
- `.env` файлы
- `settings.local.json`
- Любые файлы с секретами

Используйте n8n credential system для хранения всех API ключей.

## Лицензия

MIT

## Контакты

- **Проект:** avito_assist
- **Создано:** 2026-01-29
- **Версия:** 1.0.0

---

**Powered by Claude Code** 🤖
