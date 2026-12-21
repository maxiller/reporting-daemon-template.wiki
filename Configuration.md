# Конфигурация

## Где лежит конфиг

| Среда | Путь |
| --- | --- |
| Хост деплоя | `~/.config/<app>/config.yaml` (chmod 600), в контейнере `/etc/<app>/config.yaml:ro` |
| Локально | `./config.yaml` (в `.gitignore`) или `--config PATH` |

Порядок поиска: `--config` → `$<APP>_CONFIG` → `./config.yaml`.

## Параметры шаблона

```yaml
source:
  url: https://source.example.com/api   # обязательно
  token: your-token                     # обязательно
  timeout: 30
sink:
  url: https://chat.example.com/hooks/x # обязательно
  token: ""                             # опционально, Bearer
log_level: INFO
interval_seconds: 3600                  # только для --loop
state_dir: /var/lib/<app>               # по умолчанию из $<APP>_STATE_DIR
template_file: /etc/<app>/templates/message.md.j2
```

Все пропущенные обязательные значения выводятся одной ошибкой, код выхода `2`.

## Добавление параметров

1. Поле в dataclass в `config.py` и разбор в `load_config()`.
2. Обязательные поля добавляются в список `missing`.
3. Пример с комментарием в `config.example.yaml`.
4. Тест на отсутствие или невалидность поля.
5. Если параметр — кред, его проверка добавляется в `check()`.

## Переменные окружения

| Переменная | Назначение |
| --- | --- |
| `<APP>_CONFIG` | Путь к конфигу (в образе `/etc/<app>/config.yaml`) |
| `<APP>_STATE_DIR` | Каталог состояния (в образе `/var/lib/<app>`) |

Секреты через переменные окружения не передаются, только через конфиг.

## Шаблоны вывода

- Встроенный шаблон: `src/<pkg>/templates/message.md.j2`.
- Шаблон оператора кладётся в `~/.config/<app>/templates/` на хосте и
  указывается в `template_file: /etc/<app>/templates/<file>.j2`.
- Jinja2 с `StrictUndefined`: опечатка в переменной даёт ошибку, а не пустую
  строку. `--check` ловит её до деплоя.
- В шаблоне доступны `rows` (результат `process`) и `generated_at`.
