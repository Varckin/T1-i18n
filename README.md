# T1 i18n

Universal localization library for Python (sync + async).

## Features

- JSON-based translations with nested keys
- Fallback chain (primary + any number of fallbacks)
- Pluralization (Russian, English + extensible)
- Auto‑reload of translation files
- CLI tools: init, validate, scan, sync, extract
- **Async support** (without external dependencies)
- Framework‑agnostic

## Install

```bash
pip install t1-i18n
```

## Usage
### Synchronous

```python
from t1_i18n import Translator

t = Translator(locale="ru", path="locales", fallbacks=["en"])
print(t.t("auth.login"))
print(t.plural("messages", 5))
```

### Asynchronous

```python
import asyncio
from t1_i18n import AsyncTranslator

async def main():
    t = AsyncTranslator(locale="ru", path="locales")
    print(await t.t("auth.login"))
    print(await t.plural("messages", 5))

asyncio.run(main())
```

## Translation file structure
```
locales/
  en/
    default.json
  ru/
    default.json
```

Example ru/default.json:

```json
{
  "auth": {
    "login": "Вход",
    "logout": "Выход"
  },
  "greeting": "Привет, {name}!",
  "messages": {
    "one": "{count} сообщение",
    "few": "{count} сообщения",
    "many": "{count} сообщений"
  }
}
```

## CLI

```bash

# Initialize locale structure
t1-i18n init --path locales --locales en,ru

# Validate consistency
t1-i18n validate --path locales

# Scan code for translation keys
t1-i18n scan --path src

# Sync missing keys (fills empty strings)
t1-i18n sync --path locales

# Extract keys to template (planned)
t1-i18n extract --path src --output locales/template.json
```