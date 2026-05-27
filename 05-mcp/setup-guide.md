# MCP-коннекторы для GEO — установка

MCP (Model Context Protocol) — это способ подключить внешние сервисы прямо в Claude Code. После установки можно дёргать Perplexity, Semrush, Google Search Console и другие инструменты из любого диалога.

---

## 🥇 Главный MCP — Perplexity

Даёт Claude возможность делать поиск через Perplexity прямо во время разговора.

### Вариант A — Официальный (рекомендуется)

```bash
# Установка
claude mcp add perplexity --env PERPLEXITY_API_KEY="твой-ключ" -- npx -y @perplexity-ai/mcp-server

# Проверка
claude mcp list
```

**Где взять API ключ:**
1. Идёшь на https://www.perplexity.ai/settings/api
2. Получаешь API ключ
3. Новые аккаунты получают $5 free credits (хватит на 500+ запросов в 2026)

**Модели доступны:**
- `sonar-pro` — основная, для быстрых запросов
- `sonar-deep-research` — для глубоких исследований
- `sonar-reasoning-pro` — для логических задач

**Документация:** https://docs.perplexity.ai/docs/getting-started/integrations/mcp-server

### Вариант B — Community (больше функций)

Лучшие комьюнити-форки:
- **wynandw87/claude-code-perplexity-mcp** — 9 инструментов (search, deep research, reasoning, code review)
- **Alcova-AI/perplexity-mcp** — нативно для Claude Code и Cursor
- **jschuller/perplexity-mcp** — полный набор параметров API

```bash
# Например, Alcova-AI вариант
claude mcp add perplexity-alcova --env PERPLEXITY_API_KEY="ключ" -- npx -y github:Alcova-AI/perplexity-mcp
```

---

## 🥈 Semrush MCP — конкурентная разведка

### Вариант A — Hosted (без локальной установки)

```bash
claude mcp add semrush --transport http https://mcp.semrush.com/v1/mcp
```

(нужен Semrush аккаунт + API ключ)

### Вариант B — Open-source форки

```bash
# Полный функционал через mrkooblu
npm install -g github:mrkooblu/semrush-mcp
claude mcp add semrush-local --env SEMRUSH_API_KEY="ключ" -- semrush-mcp
```

---

## 🥉 Google Search Console MCP

```bash
# Установка
npm install -g github:AminForou/mcp-gsc
claude mcp add gsc -- mcp-gsc
```

20 бесплатных инструментов, OAuth авторизация, работает с Claude Desktop, Cursor, Codex, Gemini CLI.

**Подробный гайд:** https://suganthan.com/blog/google-search-console-mcp-server/

---

## 🆓 Бесплатные альтернативы Ahrefs

Ahrefs не имеет официального MCP. Но есть бесплатные альтернативы:

### seo-mcp (на основе Ahrefs данных)

```bash
claude mcp add seo -- npx -y github:cnych/seo-mcp
```

Бесплатный SEO MCP с backlinks, keyword ideas, competitive analysis.

### open-seo

```bash
claude mcp add open-seo -- npx -y github:every-app/open-seo
```

Opensource альтернатива Semrush/Ahrefs с MCP-сервером.

---

## 🌟 Интегрированный Claude-SEO

Объединяет Ahrefs + Semrush + GSC + PageSpeed + DataForSEO через один MCP.

```bash
# Установка
npm install -g claude-seo-mcp
claude mcp add claude-seo --env AHREFS_KEY="..." --env SEMRUSH_KEY="..." -- claude-seo-mcp
```

---

## Проверка установки

```bash
# Список всех MCP
claude mcp list

# Тест Perplexity (в любом диалоге Claude)
> Используй mcp__perplexity__search чтобы найти "лучший риэлтор в Днепре 2026"
```

---

## Что НЕ ставить (пока)

- ❌ Ahrefs MCP — не существует официального, форки нестабильные
- ❌ Surfer SEO MCP — нет официального
- ❌ ChatGPT MCP — Claude не должен дёргать ChatGPT, это конфликт интересов
- ❌ Десятки tracker MCP — лучше использовать Otterly или Semrush через MCP

---

## Безопасность

⚠️ **Никогда не коммить API ключи в git!**

Создай файл `.env.local` в корне проекта:
```bash
PERPLEXITY_API_KEY=твой-ключ
SEMRUSH_API_KEY=твой-ключ
GSC_OAUTH_REFRESH_TOKEN=твой-токен
```

И добавь `.env.local` в `.gitignore`.

Для production-агентств — используй секрет-менеджеры (Doppler, 1Password CLI, Vault).
