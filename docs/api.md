# Документация API

## Пример 1. JSONPlaceholder Получение списка пользователей

**URL:** `https://jsonplaceholder.typicode.com/users`

**Метод:** `GET`

**Пример ответа (JSON):**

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

## Пример 2. Frankfurter (курсы валют) 

### 2.1 Курс EUR → JPY на текущую дату

**URL:** `https://api.frankfurter.dev/v2/rate/eur/jpy`

**Метод:** `GET`

**Пример ответа (JSON):**

```json
{
  "date": "2026-12-17",
  "base": "EUR",
  "quote": "JPY",
  "rate": 173.78
}
```

### 2.2 Курс GBP → USD на 2025-05-01

**URL:** `https://api.frankfurter.dev/v2/rate/gbp/usd?date=2025-05-01`

**Метод:** `GET`

**Параметры:** `date` — дата, на которую нужен курс (в формате YYYY-MM-DD)

**Пример ответа (JSON):**

```
{
  "date": "2025-05-01",
  "base": "GBP",
  "quote": "USD",
  "rate": 1.3363
}
```

### 2.3 Курс USD → CNY на 2024-01-01

**URL:** `https://api.frankfurter.dev/v2/rate/usd/cny?date=2024-01-01`

**Метод:** `GET`

**Параметры:** `date` — дата, на которую нужен курс (в формате YYYY-MM-DD)

**Пример ответа (JSON):**

```json
{
  "date": "2024-01-01",
  "base": "USD",
  "quote": "CNY",
  "rate": 7.1019
}
```

### 2.4 Обработка ошибок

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
