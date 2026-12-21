# Быстрый старт

Пример: новый демон `tempo-digest` в организации `Uveon-tools`.

## 1. Репозиторий из шаблона

**Use this template → Create a new repository** → `Uveon-tools/tempo-digest`
(приватный, если в нём будет внутренняя логика).

Имя репозитория — это имя демона: юниты, `~/.config/<app>` и образ
`ghcr.io/<owner>/<repo>`. Если имена должны различаться, задайте переменную
репозитория `APP_NAME`.

## 2. Переименование плейсхолдера

```bash
git clone git@github.com:Uveon-tools/tempo-digest.git && cd tempo-digest
./scripts/init.sh tempo-digest "Еженедельный дайджест по Tempo"
python3 -m venv .venv && . .venv/bin/activate
pip install -e ".[dev]" && pytest
git add -A && git commit -m "init: tempo-digest" && git push
```

`init.sh` заменяет `mydaemon` → `tempo-digest` (CLI, образ, юниты),
`mydaemon` → `tempo_digest` (Python-пакет) и `MYDAEMON_` → `TEMPO_DIGEST_`
(переменные окружения), переименовывает файлы и удаляет сам себя.

Первый push прогонит тесты, соберёт образ и упадёт на деплое: секретов ещё нет.
Это ожидаемо.

## 3. Хост деплоя

```bash
loginctl enable-linger "$USER"
mkdir -p ~/.config/tempo-digest/templates
$EDITOR ~/.config/tempo-digest/config.yaml   # по образцу config.example.yaml
chmod 600 ~/.config/tempo-digest/config.yaml
```

## 4. Секреты репозитория

```bash
ssh-keygen -t ed25519 -f ~/.ssh/tempo-digest_deploy -C tempo-digest-deploy -N ''
ssh-copy-id -i ~/.ssh/tempo-digest_deploy.pub USER@HOST
ssh-keyscan HOST > /tmp/known_hosts
./scripts/set-secrets.sh --host HOST --user USER \
    --key ~/.ssh/tempo-digest_deploy --known-hosts /tmp/known_hosts
```

Подробности — на странице [[CI/CD и деплой|Deployment]].

## 5. Первая задача агенту

```text
Прочитай AGENTS.md. Демон должен <что собирать, откуда, что считать, куда слать>.
1. Опиши назначение в openspec/project.md.
2. Создай change `bootstrap-digest`: proposal.md, tasks.md и дельту спеки
   openspec/changes/bootstrap-digest/specs/digest/spec.md.
3. Покажи change на ревью, затем реализуй по tasks.md, заменив заглушки
   collect/process/deliver в pipeline.py. Тесты с фикстурами API обязательны.
```

## 6. Проверка и выкатка

```bash
cp config.example.yaml config.yaml   # реальные креды, файл в .gitignore
python -m tempo_digest --check
python -m tempo_digest --dry-run
```

Merge в `main` → деплой. Разовый прогон на хосте:
Actions → Deploy → Run workflow → `dry_run`.
