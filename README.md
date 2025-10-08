# Демонстрация: Два Docker контейнера (БД + точка входа API)

Проект демонстрирует работу двух контейнеров:
- `db` — контейнер с PostgreSQL и инициализацией таблицы `items`.
- `web` — контейнер с FastAPI приложением, предоставляющим HTTP API для чтения/добавления данных.

Данные сохраняются между перезапусками за счёт использования *docker volume* (`db_data`).

## Структура
```
├── app
│   ├── Dockerfile
│   ├── main.py
│   └── requirements.txt
├── db
│   ├── Dockerfile
│   └── init.sql
├── docker-compose.yml
└── README.md
```

## Запуск
Собрать и запустить в фоне:
```bash
docker compose up -d --build
```
Проверить статус сервисов:
```bash
docker compose ps
```

## Тестирование API
После старта откройте:
- Swagger UI: http://localhost:1337/docs
- Список элементов:
```bash
curl http://localhost:1337/items
```
Добавить элемент:
```bash
curl -X POST "http://localhost:1337/items?name=Новый"
```
Проверить что приложение живо:
```bash
curl http://localhost:1337/health
```

## Демонстрация сохранения данных
1. Посмотреть текущие элементы:
```bash
curl http://localhost:1337/items
```
2. Добавить новый:
```bash
curl -X POST "http://localhost:1337/items?name=Persist"
```
3. Перезапустить контейнеры (БЕЗ удаления volume):
```bash
docker compose restart
```
4. Данные на месте:
```bash
curl http://localhost:1337/items
```
