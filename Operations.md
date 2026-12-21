# Эксплуатация

Все команды выполняются на хосте под пользователем деплоя.
Если вы зашли через `su` или `sudo -iu`, сначала выполните
`export XDG_RUNTIME_DIR=/run/user/$(id -u)`.

## Ежедневное

```bash
systemctl --user list-timers <app>.timer          # когда следующий запуск
systemctl --user start <app>.service              # запустить сейчас
journalctl --user -u <app> -n 100 --no-pager      # логи последних запусков
journalctl --user -u <app> --since today -p err   # только ошибки
systemctl --user status <app>.service             # результат последнего запуска
```

## Проверки

```bash
# конфиг и креды, без отправки
podman run --rm --userns=keep-id:uid=1001,gid=1001 \
  -v ~/.config/<app>/config.yaml:/etc/<app>/config.yaml:ro,Z \
  -v ~/.config/<app>/templates:/etc/<app>/templates:ro,Z \
  ghcr.io/<owner>/<repo>:latest --check

# посмотреть результат, ничего не отправляя: те же опции, но --dry-run вместо --check
```

Тот же `--dry-run` можно запустить из GitHub: Actions → Deploy → Run workflow → `dry_run`.

## Расписание

Расписание задаётся в `deploy/<app>.timer` в репозитории и применяется
следующим деплоем: таймер перезапускается.

```bash
systemd-analyze calendar 'Mon..Fri *-*-* 09:00:00'
```

`Persistent=true`: если хост был выключен в момент запуска, демон запустится
сразу после загрузки. `RandomizedDelaySec` разносит запуски нескольких
демонов во времени.

## Конфиг и шаблоны

Редактируются прямо на хосте и подхватываются следующим запуском, деплой не нужен:

```bash
$EDITOR ~/.config/<app>/config.yaml
systemctl --user start <app>.service && journalctl --user -u <app> -n 30
```

## Состояние

```bash
podman volume inspect systemd-<app>-data
podman unshare cat "$(podman volume inspect systemd-<app>-data --format '{{.Mountpoint}}')/state.json"
podman volume rm systemd-<app>-data   # сброс; при следующем запуске volume создастся заново
```

## Откат на предыдущую версию

Каждый образ дополнительно тегируется SHA коммита:

```bash
sed -i 's|^Image=.*|Image=ghcr.io/<owner>/<repo>:<sha>|' ~/.config/containers/systemd/<app>.container
podman pull ghcr.io/<owner>/<repo>:<sha>
systemctl --user daemon-reload
```

Правильный откат — revert в `main`: следующий деплой вернёт `:latest`
и перезапишет ручную правку.

## Остановка и удаление

```bash
systemctl --user disable --now <app>.timer
rm ~/.config/containers/systemd/<app>.{container,volume} ~/.config/systemd/user/<app>.timer
systemctl --user daemon-reload
podman volume rm systemd-<app>-data
podman rmi ghcr.io/<owner>/<repo>:latest
# ~/.config/<app>/ с конфигом удаляется вручную
```
