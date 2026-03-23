# API Overview

## Базовый URL

https://api.tasktracker.example.com/v1

## Аутентификация
Все запросы требуют API-ключ в заголовке:

Authorization: Bearer <your_api_token>

## Основные эндпоинты

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| GET | `/tasks` | Получить список задач |
| POST | `/tasks` | Создать новую задачу |
| GET | `/tasks/{id}` | Получить задачу по ID |
| PUT | `/tasks/{id}` | Обновить задачу |
| DELETE | `/tasks/{id}` | Удалить задачу |

## Пример запроса

```bash
curl -X GET https://api.tasktracker.example.com/v1/tasks \
  -H "Authorization: Bearer your_token"