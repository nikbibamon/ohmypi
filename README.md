# ohmypi

Tvijo-форма Oh My Pi-агента (оператор: nikbibamon). Здесь живёт версионируемая
часть конфигурации агента для коротких реактивных задач на общем хосте:
провайдеры моделей, роли и пресеты. Секреты не хранятся.

## Состав

| Файл | Что |
|---|---|
| `models.example.yml` | провайдеры Oh My Pi: `deepseek-official` (официальный DeepSeek API, `deepseek-flash` = **DeepSeek V4.1 Flash 1214**, ds41f) и `deepinfra` (BYOK `ds41f` / `glm53f`) |
| `config.example.yml` | роли и пресеты: дефолт `deepseek-official/deepseek-flash`, пресет `ds41f-official`, плюс `ds41fgo` |

## Установка на хост

```bash
mkdir -p ~/.omp/agent
cp models.example.yml ~/.omp/agent/models.yml
cp config.example.yml ~/.omp/agent/config.yml
```

Ключи в git не входят и читаются из окружения:

- `DEEPSEEK_API_KEY` — официальный DeepSeek API (`deepseek-official`). На biba2
  лаунчер `omp-tvijo` подгружает его из `/root/.config/aios/agent-keys/ohmypi.env`
  (chmod 600);
- `DEEPINFRA_API_KEY` — DeepInfra BYOK.

## Официальный DeepSeek API (`deepseek-official`)

Oh My Pi подключён к официальному `https://api.deepseek.com` (без `/v1`)
провайдером `deepseek-official`; конфиг в `models.example.yml` собран по
`deepseek-ai/awesome-deepseek-agent/docs/oh-my-pi.md`:

- модель `deepseek-flash` = **DeepSeek V4.1 Flash 1214** (badge `1214`, ds41f),
  context 1M, max output 384K, thinking `low`/`high`/`max`, вход `text`+`image`;
- `thinking`: `minLevel: low`, `maxLevel: xhigh`, `mode: effort`;
- `compat`: `supportsDeveloperRole: false`, `supportsReasoningEffort: true`,
  `maxTokensField: max_tokens`, `reasoningEffortMap: {low: low, high: high,
  xhigh: max}`, `supportsToolChoice: false`,
  `requiresReasoningContentForToolCalls: true`,
  `requiresAssistantContentForToolCalls: true`, `extraBody.thinking.type: enabled`;
- три критичных поля (`supportsToolChoice: false`,
  `requiresReasoningContentForToolCalls: true`,
  `requiresAssistantContentForToolCalls: true`) обязательны: без них DeepSeek
  возвращает 400 в thinking-режиме с инструментами;
- цена в метре — консервативная пиковая ставка официального API:
  $0.30 in / $1.20 out за 1M, cache-hit $0.006 (off-peak вдвое дешевле).

Встроенный провайдер `deepseek` в Oh My Pi не содержит этих compat-полей —
используется именно `deepseek-official`. Официально API принимает имена
`deepseek-flash` и `deepseek-v4-pro` (`deepseek-v4.1-flash` отклоняет).

Проверка:

```bash
omp models deepseek-official
omp-tvijo --model deepseek-official/deepseek-flash -p --no-session \
  --max-cost 0.05 --thinking low "reply exactly: ok"   # → ok, rc=0
omp-tvijo ds41f-official -p --no-session --max-cost 0.05 --thinking low \
  "reply exactly: ok"                                  # alias → ok, rc=0
```

`/model` показывает только провайдеров, для которых найден ключ, поэтому
`DEEPSEEK_API_KEY` должен быть в окружении запуска (на biba2 это делает
`omp-tvijo`).

Официальный DeepSeek API и DeepInfra BYOK — платные маршруты, только по явному
слову оператора.

## Границы

- Репозиторные `AGENTS.md`/`CLAUDE.md` других проектов (в первую очередь
  `ai-os`) остаются главными; эта конфигурация их не ослабляет.
- Ключи, `auth.json`, `.env`, `sessions/`, `*.db` — никогда в git.
