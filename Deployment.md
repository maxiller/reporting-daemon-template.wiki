# CI/CD и деплой

## Схема

```
push в main
  │
  ├─ test    (ubuntu-latest)  pip install .[dev] && pytest
  ├─ build   (ubuntu-latest)  podman build → ghcr.io/<owner>/<repo>:{latest,<sha>}
  └─ deploy  (self-hosted, vars.DEPLOY_RUNNER || uveon) ── ssh ──► хост:
        1. podman login + pull (GITHUB_TOKEN этого запуска)
        2. <app> --check с ~/.config/<app>/config.yaml
        3. install-units.sh: quadlet-юниты + таймер, Image= на свежий образ
        4. systemctl --user daemon-reload, enable + restart <app>.timer
        5. (workflow_dispatch + dry_run) разовый --dry-run
```

| Событие | Что запускается |
| --- | --- |
| `pull_request` | только `test` |
| `push` в `main` | `test` → `build` → `deploy` |
| `workflow_dispatch` | то же, опционально с `dry_run` |
| сам репозиторий-шаблон | только `test` (`repository.is_template`) |

## Почему так

- **Сборка не на in-house раннере:** он контейнерный, в нём нет podman и sudo.
  От него нужен только `ssh` до хоста.
- **GHCR и `GITHUB_TOKEN`:** токен с `packages: write` живёт только во время run.
  Он же логинит хост на pull, отдельный PAT для реестра не нужен.
- **Исходников на хосте нет:** код только в образе, в `~/.config` лежат юниты и конфиг.
- **`--check` до установки юнитов:** битый конфиг или протухший токен не
  ломают работающий таймер.

## Секреты и переменные

Заливаются через `scripts/set-secrets.sh` (нужен `gh` с правами на репозиторий):

```bash
./scripts/set-secrets.sh --host HOST --user USER --key ~/.ssh/<app>_deploy \
    [--port N] [--known-hosts FILE]
./scripts/set-secrets.sh --list
```

| Секрет | Обязательный | Назначение |
| --- | --- | --- |
| `DEPLOY_HOST` | да | Адрес хоста |
| `DEPLOY_USER` | да | Пользователь с rootless podman и linger |
| `DEPLOY_SSH_KEY` | да | Приватный ключ (отдельный на каждый демон) |
| `DEPLOY_PORT` | нет | Порт SSH, по умолчанию 22 |
| `DEPLOY_KNOWN_HOSTS` | нет | known_hosts; без него `accept-new` с warning |

| Переменная | По умолчанию | Назначение |
| --- | --- | --- |
| `DEPLOY_RUNNER` | `uveon` | Метка self-hosted раннера |
| `APP_NAME` | имя репозитория | Имя юнитов и `~/.config/<app>` |

Раннер с меткой должен быть доступен репозиторию: runner group организации
или раннер уровня репо. `set-secrets.sh` проверяет это и предупреждает.

## Требования к хосту

- Linux с systemd и rootless podman (≥ 4.4 для quadlet);
- `loginctl enable-linger <user>`, чтобы таймер работал без активной сессии;
- sshd, доступный с раннера; исходящий доступ к `ghcr.io`;
- `~/.config/<app>/config.yaml` создан оператором заранее.

## Пакет в GHCR

Первый push создаёт приватный пакет `ghcr.io/<owner>/<repo>`, связанный
с репозиторием. Если пакет создавался вручную или репозиторий переименовали,
проверьте в настройках пакета, что у репозитория есть доступ на запись
(Manage Actions access).

## Ручная установка (без CI)

```bash
podman login --authfile ~/.config/containers/auth.json ghcr.io -u USER
podman pull ghcr.io/<owner>/<repo>:latest
git clone … && cd <repo>
sh deploy/install-units.sh deploy <app> ghcr.io/<owner>/<repo>:latest
systemctl --user enable --now <app>.timer
```
