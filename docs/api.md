# Документация API

## Получение списка пользователей

**URL:** `https://jsonplaceholder.typicode.com/users`
**Метод:** `GET`

### Пример ответа (JSON)

```json
[
  {
    "id": 1,
    "name": "Leanne Graham",
    "username": "Bret",
    "email": "Sincere@april.biz"
  }
]
```

## Обработка ошибок

### Ошибка 404 Not Found

Если запросить валюту, которая не поддерживается API (например, RUB), сервер вернет ошибку.

**Пример запроса:**
`GET https://api.frankfurter.app/latest?from=USD&to=RUB`

**Код ответа:** `404 Not Found`

**Пример ответа (JSON):**

```json
{
  "message": "not found"
}
```

## Интерактивная спецификация (Swagger UI)

<swagger-ui src="../openapi.yaml"/>
