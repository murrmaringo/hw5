# Отчёт по ДЗ 5. Свой инструмент для ассистента

## 4. Готовый инструмент на localhost

Для запуска MCP-сервера использовалась команда:

```bash
python server.py --host 127.0.0.1 --port 8000
```

Сервер успешно запустился и был доступен по адресу `http://127.0.0.1:8000/mcp`.

### Инициализация

Команда:

```bash
curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl-client","version":"1.0"}}}'
```

Результат: `HTTP/1.1 200 OK`.

В ответе сервер вернул информацию о себе:
- название: `Клубное расписание`;
- версия: `0.1.0`;
- версия протокола: `2025-11-25`.

### Подтверждение инициализации

Команда:

```bash
curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

Результат: `HTTP/1.1 202 Accepted`.

### Получение списка инструментов

Команда:

```bash
curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
```

В ответе получен список зарегистрированных инструментов:
- `ping` — проверка связи с сервером;
- `lookup_club_room` — поиск аудитории клуба по идентификатору.

### Проверка инструмента ping

Команда:

```bash
curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
```

Результат: `HTTP/1.1 200 OK`, ответ инструмента — `pong`.

### Анализ inputSchema

У инструмента `lookup_club_room` в `inputSchema` указано:

```json
{
  "properties": {
    "club_id": {
      "title": "Club Id",
      "type": "string"
    }
  },
  "required": ["club_id"],
  "type": "object"
}
```

Из схемы следует, что инструмент принимает один обязательный аргумент `club_id` строкового типа. Поэтому при вызове инструмента в `arguments` передаётся объект с полем `club_id`.



---

## 6. Поиск аудитории на localhost

### Вывод тестов

Для проверки реализации были запущены тесты:

```bash
python -m unittest discover -s tests -v
```

Результат:

```text
Ran 4 tests in 0.000s

OK
```

Все четыре теста пройдены успешно.

### Список инструментов после регистрации поиска

После регистрации `lookup_club_room` в MCP-сервере команда `tools/list` вернула два инструмента: `ping` и `lookup_club_room`.

У инструмента поиска обязательный аргумент `club_id` типа `string`.

### Проверка поиска

Вызов для идентификатора `orbit`:

```bash
curl -s http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

Результат:

```json
{
  "result": {
    "content": [{"text": "Б-204", "type": "text"}],
    "isError": false,
    "structuredContent": {"result": "Б-204"}
  }
}
```

Вызов для идентификатора `ORBIT`:

```bash
curl -s http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

Результат:

```json
{
  "result": {
    "content": [{"text": "Клуб не найден", "type": "text"}],
    "isError": false,
    "structuredContent": {"result": "Клуб не найден"}
  }
}
```

Поиск выполняется с учётом регистра символов. При передаче правильного идентификатора возвращается аудитория клуба, при отсутствии совпадения — сообщение `Клуб не найден`. В обоих случаях `isError` имеет значение `false`.

---

## 8. Контейнер на локальном компьютере

Для запуска MCP-сервера в Docker был создан Dockerfile:

```dockerfile
FROM python:3.14-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY server.py .
COPY tools.py .
COPY schedule.json .

EXPOSE 8000

CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
```

В Dockerfile используется базовый образ Python 3.14-slim. Устанавливаются зависимости из `requirements.txt`, копируются файлы сервера, инструмента и расписания. Сервер запускается на `0.0.0.0`, чтобы принимать подключения извне контейнера.

### Сборка Docker-образа

Команда:

```bash
docker build -t club-mcp-server .
```

Результат: образ `club-mcp-server:latest` успешно собран.

### Запуск контейнера

Команда:

```bash
docker run -d --name club-mcp -p 8000:8000 club-mcp-server
```

Контейнер был успешно создан и запущен.

### Проверка контейнера

Команда:

```bash
docker ps
```

В выводе присутствовал контейнер `club-mcp` со статусом `Up` и опубликованным портом `8000:8000`.

### Проверка доступности сервера

Команда:

```bash
curl http://127.0.0.1:8000/healthz
```

Ответ:

```json
{"status":"ok"}
```

### Проверка инструмента в Docker

Команда:

```bash
curl -s http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

Ответ:

```json
{
  "result": {
    "content": [{"text": "Б-204", "type": "text"}],
    "isError": false,
    "structuredContent": {"result": "Б-204"}
  }
}
```

Таким образом, MCP-сервер успешно запущен в Docker, доступен через опубликованный порт, а инструмент поиска аудитории работает внутри контейнера.

### Остановка контейнера

```bash
docker stop club-mcp
```

Для повторного запуска существующего контейнера:

```bash
docker start club-mcp
```

---

## Итог

Реализован и зарегистрирован MCP-инструмент `lookup_club_room`, который находит аудиторию клуба по точному идентификатору. Успешно пройдены четыре теста, проверены вызовы инструмента с существующим и несуществующим идентификаторами. MCP-сервер собран в Docker-образ, запущен в контейнере и проверен через HTTP-запросы.
