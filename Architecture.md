# Архитектура

## Структура репозитория

```
AGENTS.md / CLAUDE.md        правила для агента (CLAUDE.md ссылается на AGENTS.md)
openspec/                    project.md, config.yaml, specs/, changes/ (+archive/)
src/<pkg>/
  cli.py                     точка входа: --check / --dry-run / --loop
  config.py                  YAML → dataclasses
  http.py                    общий HTTP-слой
  pipeline.py                collect → process → render → deliver
  templates/message.md.j2    встроенный шаблон вывода
tests/                       pytest + responses
config.example.yaml          документация всех параметров
deploy/                      Containerfile, quadlet-юниты, таймер, install-units.sh
scripts/                     init.sh, set-secrets.sh
.github/workflows/deploy.yml test → build → deploy
```

## Пайплайн

| Шаг | Функция | Что делает |
| --- | --- | --- |
| collect | `collect(cfg, session)` | Забирает данные из источника (Jira, Tempo, любой REST) |
| process | `process(items)` | Бизнес-логика: фильтры, агрегаты, LLM-анализ |
| render | `render(cfg, rows)` | Jinja2-шаблон: встроенный или `template_file` оператора |
| deliver | `deliver(cfg, message)` | Отправка в приёмник (Mattermost webhook, Confluence, …) |

`run_once()` выполняет шаги по очереди и при успехе пишет `state.json`
в `state_dir`. `check()` рендерит пустой шаблон и делает пробный `collect`,
ничего не отправляя.

## CLI-контракт

| Флаг | Поведение |
| --- | --- |
| *(нет)* | Одна итерация с доставкой |
| `--dry-run` | Итерация без доставки, результат в stdout |
| `--check` | Проверка конфига, шаблона и кредов без побочных эффектов |
| `--loop` | Бесконечный цикл с паузой `interval_seconds` (для отладки, не для прода) |
| `--config PATH` | Путь к конфигу (иначе `$<APP>_CONFIG`, иначе `./config.yaml`) |
| `--log-level` | DEBUG / INFO / WARNING / ERROR |

| Код выхода | Значение |
| --- | --- |
| `0` | Успех |
| `1` | Ошибка запуска или проверки (HTTP, данные, ФС) |
| `2` | Ошибка конфигурации |

На `--check` и кодах выхода держится деплой, их нельзя менять без change.

## HTTP-слой (`http.py`)

- Ретраи с экспоненциальной паузой на 429, 5xx и обрывы соединения;
  учитывает `Retry-After`.
- 401/403 → `AuthError` с понятным сообщением, без ретраев.
- В DEBUG-логах маскируются `Authorization` и токены.
- Все внешние вызовы идут только через `request()`, vendor SDK не используются.

## Контейнер

- `python:3.13-slim`, пакет ставится через `pip install .`, исходники из образа удаляются.
- Пользователь uid 1001 без shell, `ENTRYPOINT` = CLI.
- Пути задаются окружением: `<APP>_CONFIG=/etc/<app>/config.yaml`,
  `<APP>_STATE_DIR=/var/lib/<app>`.

## Рантайм на хосте

```
~/.config/containers/systemd/<app>.container   quadlet → <app>.service
~/.config/containers/systemd/<app>-data.volume quadlet → volume systemd-<app>-data
~/.config/systemd/user/<app>.timer             расписание → <app>.service
~/.config/<app>/config.yaml                    конфиг оператора (ro, chmod 600)
~/.config/<app>/templates/                     шаблоны оператора (ro)
```

`UserNS=keep-id:uid=1001,gid=1001` отображает пользователя контейнера на
пользователя деплоя, поэтому конфиг с токенами остаётся `chmod 600`.
Состояние хранится в named volume: bind mount под rootless podman был бы
недоступен на запись.
