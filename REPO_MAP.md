# claude-secure-network — карта репозитория

Спецификация изолированного сетевого профиля Android и проверка состояния устройства. Карта охватывает основные точки входа ветки `main`.

## Где искать по задаче

| Задача | С чего начать |
|---|---|
| Требования и ограничения | [PROJECT.md](PROJECT.md) → [TECHNICAL_SPECIFICATION.md](docs/TECHNICAL_SPECIFICATION.md) |
| Проверка устройства | [DEVICE_AUDIT.md](docs/DEVICE_AUDIT.md) → [device_audit.sh](scripts/device_audit.sh) → [device_audit_smoke.sh](tests/device_audit_smoke.sh) |
| Критерии проверки | [TESTING-LEVELS.md](TESTING-LEVELS.md) → [VERIFICATION.md](templates/VERIFICATION.md) |

## Дерево ключевых файлов

- [docs/](docs)
  - [DEVICE_AUDIT.md](docs/DEVICE_AUDIT.md)
  - [TECHNICAL_SPECIFICATION.md](docs/TECHNICAL_SPECIFICATION.md)
- [PROJECT.md](PROJECT.md)
- [README.md](README.md)
- [scripts/device_audit.sh](scripts/device_audit.sh)
- [templates/VERIFICATION.md](templates/VERIFICATION.md)
- [TESTING-LEVELS.md](TESTING-LEVELS.md)
- [tests/device_audit_smoke.sh](tests/device_audit_smoke.sh)

## Как продолжить работу

Чтобы посмотреть остальные отслеживаемые файлы выбранной части проекта, выполните из корня:

```sh
git ls-files -- .
```

Структура сверена с коммитом `c612a31df04f`. При продолжении в другой ревизии проверьте, какие пути добавились, исчезли или переехали:

```sh
git diff --name-status --diff-filter=ADR -M c612a31df04f HEAD
```

При переносе указанного файла или появлении нового основного модуля обновите его маршрут в этой карте вместе с изменением.
