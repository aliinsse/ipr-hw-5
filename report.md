# Отчет по ДЗ 5

Я решала на **10**

## 4. Готовый инструмент на localhost

**`initialize`**

```bash
curl -i -sS -X POST [http://127.0.0.1:8000/mcp](http://127.0.0.1:8000/mcp) \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  --data '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-11-25",
      "capabilities": {},
      "clientInfo": { "name": "curl-client", "version": "1.0.0" }
    }
  }'
```

Ответ (сервер вернул предложенную версию протокола `2025-11-25`):

```text
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 17:16:01 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

**`notifications/initialized`**

```bash
curl -i -sS -X POST [http://127.0.0.1:8000/mcp](http://127.0.0.1:8000/mcp) \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  --data '{
    "jsonrpc": "2.0",
    "method": "notifications/initialized"
  }'
```

Ответ:

```text
HTTP/1.1 202 Accepted
date: Sat, 19 Dec 2026 17:16:54 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

**`tools/list`**

```bash
curl -i -sS -X POST [http://127.0.0.1:8000/mcp](http://127.0.0.1:8000/mcp) \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  --data '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/list",
    "params": {}
  }'
```

Ответ:

```text
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 17:17:20 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

**`tools/call`**

```bash
curl -i -sS -X POST [http://127.0.0.1:8000/mcp](http://127.0.0.1:8000/mcp) \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  --data '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
      "name": "ping",
      "arguments": {}
    }
  }'
```

Ответ:

```text
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 17:17:44 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

**Выбор аргументов по `inputSchema`**

У инструмента `ping` поле `inputSchema` имеет вид `{"properties":{},"type":"object","title":"pingArguments"}` — объект `properties` пуст, обязательные параметры (`required`) не указаны. Значит, аргументы не нужны, поэтому в `tools/call` передан пустой объект `"arguments": {}`.

## 6. Поиск аудитории на localhost

Реализация в `starter/tools.py` (точное совпадение `club_id` с учётом регистра, без исключения при отсутствии записи):

```python
def lookup_club_room(club_id: str) -> str:
    """Найти аудиторию клуба по точному идентификатору"""
    for club in SCHEDULE:
        if club["club_id"] == club_id:
            return club["room"]
    return "Клуб не найден"
```

Регистрация в `starter/server.py` рядом с `ping`:

```python
from tools import lookup_club_room, ping
...
    mcp.tool()(ping)
    mcp.tool()(lookup_club_room)
```

**Вывод тестов** (`.venv/bin/python -m unittest discover -s tests -v`):

```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.001s

OK
```

**Список инструментов после регистрации поиска (`tools/list`)**

```bash
curl -sS -X POST [http://127.0.0.1:8000/mcp](http://127.0.0.1:8000/mcp) \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  --data '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

```json
{"jsonrpc":"2.0","id":1,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

**Вызовы `lookup_club_room` для `orbit` и `ORBIT`**

```bash
curl -sS -X POST [http://127.0.0.1:8000/mcp](http://127.0.0.1:8000/mcp) \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'

curl -sS -X POST [http://127.0.0.1:8000/mcp](http://127.0.0.1:8000/mcp) \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

Оба ответа (без ошибки инструмента, `"isError":false`):

```json
{"jsonrpc":"2.0","id":2,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

## 8. Контейнер на ВМ

Контейнер развёрнут на облачной ВМ `hw5-mcp-vm` (Yandex Cloud, зона `ru-central1-a`, Ubuntu `26.04.1 LTS`, Docker `29.1.3, build 29.1.3-0ubuntu4.1`). Файлы `Dockerfile`, `requirements.txt`, `server.py`, `tools.py`, `schedule.json` и `.dockerignore` перенесены по `scp` в `~/mcp_server/starter/`. Внутри контейнера сервер слушает `0.0.0.0:8000`, на хосте ВМ опубликован только на loopback (`127.0.0.1:8000:8000`); наружу порт `8000` не открывался.

**`starter/Dockerfile`**

```dockerfile
FROM python:3.14-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY server.py tools.py schedule.json ./

EXPOSE 8000

CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
```

**Команды сборки и запуска**

```bash
cd ~/mcp_server/starter
docker build -t hw5-mcp:latest .
docker run -d --name hw5-mcp -p 127.0.0.1:8000:8000 hw5-mcp:latest
```

**Вывод одного сеанса на ВМ** (`docker ps`, `initialize`, `notifications/initialized`, `tools/list`, вызовы поиска для `orbit` и `ORBIT`):

```text
=== docker ps ===
CONTAINER ID   IMAGE            COMMAND                  CREATED         STATUS         PORTS                      NAMES
ad7bab9ad379   hw5-mcp:latest   "python server.py --…"   8 seconds ago   Up 7 seconds   127.0.0.1:8000->8000/tcp   hw5-mcp

=== initialize ===
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 09:27:44 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}

=== notifications/initialized ===
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 09:27:44 GMT
server: uvicorn
content-type: application/json
content-length: 0

=== tools/list (VM Docker) ===
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}

=== tools/call orbit (VM Docker) ===
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}

=== tools/call ORBIT (VM Docker) ===
{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

## 10. Вопрос ассистенту

**Клиент и подключение к серверу на ВМ**

Локальный MCP-клиент на Python `3.14` (стандартная библиотека `urllib.request`, вне репозитория) с моделью Gemini `gemini-3.8-flash` (Google AI Studio API; ключ передавался через переменную окружения `GEMINI_API_KEY` и в код/репозиторий не сохранялся). Подключение к контейнеру `hw5-mcp` на учебной ВМ Yandex Cloud выполнялось по Streamable HTTP (протокол `2025-11-25`) на адрес `http://127.0.0.1:18000/mcp` через локальный SSH-туннель:

```bash
ssh -i <путь-к-SSH-ключу> -N -L 127.0.0.1:18000:127.0.0.1:8000 <user>@<VM_IP>
```

Клиент выполнил `initialize`, `notifications/initialized` и `tools/list`, передал модели схемы инструментов (`ping`, `lookup_club_room`), по полученному `functionCall` вызвал `tools/call` через туннель на ВМ и передал результат обратно модели для формирования ответа.

**Запись диалога и скриншот**

```text
MCP URL: [http://127.0.0.1:18000/mcp](http://127.0.0.1:18000/mcp)
Протокол MCP: 2025-11-25
Модель Gemini: gemini-3.8-flash
Доступные инструменты: ['ping', 'lookup_club_room']

Вопрос пользователя: В какой аудитории проходит заседание клуба с идентификатором orbit?

[Вызов инструмента 1.1]
Имя инструмента: lookup_club_room
Аргументы: {"club_id": "orbit"}
Результат MCP: {"content": [{"text": "Б-204", "type": "text"}], "isError": false, "structuredContent": {"result": "Б-204"}}

Итоговый ответ ассистента:
Заседание клуба с идентификатором `orbit` проходит в аудитории **Б-204**.
```

![Вызов инструмента lookup_club_room через Gemini](image.png)
