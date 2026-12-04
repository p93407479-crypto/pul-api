# pul-api

Этот репозиторий хранит исходники REST API-контрактов проекта **Pul** в формате `OpenAPI 3.1` YAML и является источником истины для публичного API. Здесь лежат схема, правила её написания и проверки качества перед публикацией. Реализация backend/frontend, generated SDK, server stubs и закоммиченные mock-артефакты в этот репозиторий не входят.

## Где что находится

- `openapi/` — исходники схемы
- `docs/` — правила написания, процесс работы с контрактом и принятые решения
- `mise.toml` — фиксированная версия `Node.js` и кроссплатформенные задачи проверки
- `.spectral.yaml`, `.redocly.yaml`, `package.json` — локальные проверки и tooling для контракта

## Проверки перед публикацией схемы

- валидация и lint через `Redocly`
- lint через `Spectral`
- bundle в `dist/openapi.yaml` и `dist/openapi.json`
- сборка статической HTML-документации `dist/swagger.html`
- проверка на breaking changes относительно базовой ветки

## Локальная работа

Для фиксации версии `Node.js` и запуска задач на Windows, macOS и Linux используется [`mise`](https://mise.jdx.dev).

### Установка `mise`

- Windows (PowerShell):
  ```powershell
  winget install jdx.mise
  ```
- macOS:
  ```bash
  brew install mise
  ```

### Команды

После установки `mise` в корне репозитория выполните:

```bash
# Разрешить конфиг репозитория (один раз) и установить нужную версию Node.js
mise trust
mise install

# Установить npm-зависимости
mise run install

# Прогнать линтеры и собрать артефакты OpenAPI в dist/
mise run check

# Посмотреть список всех доступных задач
mise tasks
```

Если `mise` не используется, те же команды можно запускать напрямую через установленный `Node.js` (>= 20.19 или >= 22.12):

```bash
npm ci
npm run check
```
