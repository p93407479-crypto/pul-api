# OpenAPI Style Guide

## Цель

Этот документ фиксирует правила написания REST-контрактов в этом репозитории.

## Базовый стандарт

- Используем `OpenAPI 3.1`.
- Пишем в YAML, а не в JSON.
- Контракт — это описание публичного поведения API, а не зеркало внутренних DTO или таблиц БД.
- Схема должна быть читаемой для людей, а уже затем валидируемой машинами.

## Структура файлов

```text
openapi/
├── openapi.yaml                        # корневой файл
├── media/                              # домен загрузки медиафайлов в S3
│   ├── paths/
│   │   └── media-uploads.yaml
│   └── schemas/
│       ├── enums/
│       │   └── MediaUploadPurpose.yaml
│       ├── CreateMediaUploadRequest.yaml
│       └── CreateMediaUploadResponse.yaml
├── ingredients/                        # домен ингредиентов
│   ├── paths/
│   │   ├── ingredients.yaml
│   │   └── ingredients-id.yaml
│   ├── schemas/
│   │   ├── enums/
│   │   │   ├── BaseUnit.yaml
│   │   │   └── MeasurementUnit.yaml
│   │   ├── Ingredient.yaml
│   │   ├── IngredientListItem.yaml
│   │   ├── IngredientsListResponse.yaml
│   │   ├── CreateIngredientRequest.yaml
│   │   ├── UpdateIngredientRequest.yaml
│   │   ├── Nutrition.yaml
│   │   └── ServingSize.yaml
│   └── parameters/
│       ├── IngredientId.yaml
│       ├── IngredientSort.yaml
│       ├── FilterCategoryId.yaml
│       └── FilterQuery.yaml
├── ingredient-categories/              # домен категорий ингредиентов
│   ├── paths/
│   │   ├── ingredient-categories.yaml
│   │   └── ingredient-categories-id.yaml
│   ├── schemas/
│   │   ├── Category.yaml
│   │   ├── CategoryListItem.yaml
│   │   ├── CategoriesListResponse.yaml
│   │   ├── CreateCategoryRequest.yaml
│   │   └── UpdateCategoryRequest.yaml
│   └── parameters/
│       └── CategoryId.yaml
└── common/                             # общие переиспользуемые части
    ├── errors/
    │   ├── ErrorResponse.yaml          # схема error envelope
    │   ├── ValidationErrorDetail.yaml  # схема элемента details[]
    │   ├── BadRequest.yaml             # готовый response-объект 400
    │   ├── Unauthorized.yaml           # готовый response-объект 401
    │   ├── Forbidden.yaml              # готовый response-объект 403
    │   ├── NotFound.yaml               # готовый response-объект 404
    │   ├── Conflict.yaml               # готовый response-объект 409
    │   ├── TooManyRequests.yaml        # готовый response-объект 429
    │   └── InternalServerError.yaml    # готовый response-объект 500
    ├── schemas/
    │   └── PaginationMetadata.yaml
    └── parameters/
        ├── IdempotencyKey.yaml
        ├── Limit.yaml
        ├── Cursor.yaml
        └── SortOrder.yaml
```

## Правила именования

| Что | Стиль | Пример |
|-----|-------|--------|
| Сегменты path | `kebab-case` | `/ingredient-categories`, `/media/uploads` |
| Коллекции | существительное во мн. числе | `/ingredients` |
| JSON-поля | `camelCase` | `categoryId`, `photoUploadId`, `isSystem` |
| Схемы (файлы) | `PascalCase` | `Ingredient.yaml`, `CreateMediaUploadRequest.yaml` |
| Теги операций | стабильные доменные имена | `Ingredients`, `Categories`, `Media` |
| `operationId` | `camelCase`, глагол+существительное | `listIngredients`, `createMediaUpload` |

## Required, Optional и Nullable

- В ответах nullable-поля (например, `photoUrl`, `nextCursor`) объявляются через OpenAPI 3.1 union type (`type: [string, "null"]`) и **добавляются в `required`**, чтобы клиент всегда получал предсказуемую структуру (`string | null`, а не `undefined`).
- В `PATCH`-запросах отсутствие поля означает «не менять», а явный `null` (для nullable-полей вроде `photoUploadId`) означает «очистить значение».

## Мутации и идемпотентность

- `POST` (`201`) и `PATCH` (`200`) возвращают полную сущность.
- На `POST`-операциях подключается опциональный заголовок `Idempotency-Key` (UUID, TTL 24 часа).
- Все операции подключают стандартный ответ `429 Too Many Requests` (`Retry-After`).

## Пагинация, фильтрация и сортировка

- Фильтры: `filter[fieldName]`.
- Поиск `filter[query]` работает совместно с `filter[categoryId]`, `sort` и `order`; пустой `filter[query]` не ограничивает выдачу.
- Сортировка: `sort` + `order`. Если дефолтное направление `order` зависит от `sort`, оно явно описывается в `description` операции и параметра.
- Для cursor-based пагинации сервер гарантирует стабильный детерминированный порядок (с tie-breaker по `id`).

## Модель ошибок

Единый `ErrorResponse` (`code`, `message`, опционально `requestId`, `details`). Коды ошибок в `SCREAMING_SNAKE_CASE`. Ошибки никогда не возвращаются через `200 OK`.

## Правила совместимости

Breaking changes (требуют отдельного согласования):
- удаление endpoint или поля из response
- изменение типа поля
- перевод поля из optional в required в request
- ужесточение допустимых значений в request
- изменение семантики HTTP status code
