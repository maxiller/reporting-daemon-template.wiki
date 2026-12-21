# Решение проблем

## Деплой

| Симптом в логе job | Причина | Что сделать |
| --- | --- | --- |
| `DEPLOY_HOST is not set` | Секреты не залиты | `scripts/set-secrets.sh` |
| `does not look like a private key` | В `DEPLOY_SSH_KEY` попал `.pub` или ключ обрезан | Перезалить приватный ключ через `--key FILE` |
| `sshd refused the connection` | Неверный порт | `DEPLOY_PORT` |
| `deploy host unreachable` | Firewall или маршрут с раннера | `nc -vz HOST PORT` из сети раннера |
| `key rejected` | Нет ключа в `authorized_keys` | `ssh-copy-id -i KEY.pub USER@HOST` |
| `Host key verification failed` | Хост переустановлен, ключ хоста сменился | Обновить `DEPLOY_KNOWN_HOSTS` (`ssh-keyscan`) |
| `config.yaml not found on the deploy host` | Оператор не создал конфиг | [[Быстрый старт|Quick-Start]], шаг 3 |
| `check: source …: 401/403` | Токен протух или нет прав | Обновить токен в `~/.config/<app>/config.yaml` |
| `check: template: …` | Ошибка в Jinja-шаблоне оператора | Исправить шаблон или убрать `template_file` |
| Job `deploy` висит в `Queued` | Нет онлайн-раннера с меткой | Проверить раннер и `DEPLOY_RUNNER`, доступ runner group |
| `denied` при push в GHCR | У репозитория нет write-доступа к пакету | Package settings → Manage Actions access |
| `unauthorized` при pull на хосте | Не тот auth-файл | Pull идёт с `--authfile ~/.config/containers/auth.json` |
| `Failed to connect to bus` | Нет user-сессии systemd | `loginctl enable-linger USER`, `XDG_RUNTIME_DIR` |

## Запуск на хосте

| Симптом | Причина | Что сделать |
| --- | --- | --- |
| `<app>.service` не найден после деплоя | Quadlet не сгенерировал юнит | `/usr/libexec/podman/quadlet -dryrun -user` — покажет ошибку в `.container` |
| `Permission denied` на `/etc/<app>/config.yaml` | Конфиг не читается uid 1001 | Должен стоять `UserNS=keep-id:uid=1001,gid=1001` |
| `could not write state` | `state_dir` указывает на bind mount | Использовать named volume `<app>-data.volume` |
| Таймер не срабатывает после ребута | Нет linger | `loginctl enable-linger USER` |
| Таймер сработал в другое время | Время хоста, плюс `RandomizedDelaySec` | `timedatectl`, `systemctl --user list-timers` |
| Код выхода `2` | Ошибка конфига | Текст ошибки в journal, все поля сразу |

## Шаблон и CI

| Симптом | Причина |
| --- | --- |
| В репозитории-шаблоне build/deploy `skipped` | Так задумано: `repository.is_template` |
| В новом репо build `skipped` | Новый репо создан как форк или тоже помечен шаблоном |
| После `init.sh` остался `mydaemon` | Файл не был в git на момент запуска — `git grep -n mydaemon` |
