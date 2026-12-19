# Отчёт по ДЗ 5

Пункты на **8 баллов** проверены локально в Windows с Python 3.14.10 и Docker Desktop. В конце отчёта приведена демонстрация для пункта на 10.

## 4. Готовый инструмент на localhost

В первом терминале из папки `starter` запускаю сервер. Эти команды рассчитаны на Python 3.14 в `PATH`.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe server.py --host 127.0.0.1 --port 8000
```

Во втором терминале один раз задаю адрес, заголовки и кодировку. `--data-binary '@-'` читает JSON из конвейера и отправляет его POST-запросом. Ключ `-i` показывает статус и заголовки HTTP.

```powershell
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
$url = 'http://127.0.0.1:8000/mcp'
$headers = @('-H', 'Content-Type: application/json', '-H', 'Accept: application/json, text/event-stream')
$version = 'MCP-Protocol-Version: 2025-11-25'
```

### 1. `initialize`

```powershell
'{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl-homework","version":"1.0"}}}' |
    curl.exe -sS -i @headers --data-binary '@-' $url
```

Сервер ответил `HTTP/1.1 200 OK` и согласовал версию `2025-11-25`.

```json
{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

### 2. `notifications/initialized`

```powershell
'{"jsonrpc":"2.0","method":"notifications/initialized"}' |
    curl.exe -sS -i @headers -H $version --data-binary '@-' $url
```

У уведомления нет `id`. Сервер подтвердил приём пустым HTTP-ответом.

```http
HTTP/1.1 202 Accepted
content-length: 0
```

### 3. `tools/list`

```powershell
'{"jsonrpc":"2.0","id":2,"method":"tools/list"}' |
    curl.exe -sS -i @headers -H $version --data-binary '@-' $url
```

Сервер ответил `HTTP/1.1 200 OK` и перечислил один инструмент.

```json
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

В `inputSchema` у `ping` пустой `properties`, поэтому в вызове передаю `arguments: {}`.

### 4. `tools/call` для `ping`

```powershell
'{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}' |
    curl.exe -sS -i @headers -H $version --data-binary '@-' $url
```

Ответ `HTTP/1.1 200 OK`.

```json
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

## 6. Поиск аудитории на localhost

В `starter/tools.py` функция перебирает записи `SCHEDULE`, загруженные из `schedule.json`. При точном совпадении идентификатора она возвращает аудиторию. Если цикл закончился без совпадений, возвращает `Клуб не найден`.

```python
def lookup_club_room(club_id: str) -> str:
    """Найти аудиторию клуба по точному идентификатору"""
    for club in SCHEDULE:
        if club["club_id"] == club_id:
            return club["room"]
    return "Клуб не найден"
```

В `starter/server.py` поменял импорт на `from tools import lookup_club_room, ping` и добавил `mcp.tool()(lookup_club_room)` рядом с регистрацией `ping`.

### Тесты

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.001s

OK
```

### Список инструментов

Перезапустил сервер с изменённым кодом и повторил `initialize`, `notifications/initialized` и `tools/list` из первой части. Теперь в ответе `HTTP/1.1 200 OK` есть оба инструмента.

```json
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

### Вызовы поиска

По схеме у `lookup_club_room` один обязательный строковый аргумент `club_id`.

```powershell
'{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' |
    curl.exe -sS -i @headers -H $version --data-binary '@-' $url
```

Ответ `HTTP/1.1 200 OK`.

```json
{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

```powershell
'{"jsonrpc":"2.0","id":5,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}' |
    curl.exe -sS -i @headers -H $version --data-binary '@-' $url
```

Ответ `HTTP/1.1 200 OK`.

```json
{"jsonrpc":"2.0","id":5,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

Оба ответа содержат `isError: false`. Для `ORBIT` инструмент нормально завершил поиск и вернул сообщение об отсутствии клуба.

## 8. Запуск в Docker

Контейнер собран и проверен на локальном ПК. В [Dockerfile](starter/Dockerfile) серверу задан адрес `0.0.0.0:8000` внутри контейнера. На ПК порт доступен через `127.0.0.1:8000`.

Из папки `starter`:

```powershell
docker build --progress plain -t ipr5-mcp .
docker run --rm -d --name ipr5-mcp -p 127.0.0.1:8000:8000 ipr5-mcp
docker ps --filter 'name=^/ipr5-mcp$'
```

```text
CONTAINER ID   IMAGE      COMMAND                  CREATED         STATUS        PORTS                      NAMES
223af06166bf   ipr5-mcp   "python server.py --…"   2 seconds ago   Up 1 second   127.0.0.1:8000->8000/tcp   ipr5-mcp
```

В том же сеансе повторил запросы на `http://127.0.0.1:8000/mcp`. `initialize` согласовал версию `2025-11-25`, а `notifications/initialized` вернул `202 Accepted` с пустым телом.

- `tools/list` → `200 OK`, инструменты `ping` и `lookup_club_room`.
- `tools/call` с `lookup_club_room` и `{"club_id":"orbit"}` → `200 OK`, `Б-204`, `isError: false`.

После проверки остановил контейнер командой `docker stop ipr5-mcp`.

## 10. Диалог с ассистентом

Для диалога использован клиент **OpenAI Codex CLI**. Сервер запущен в контейнере внутри локальной Linux-ВМ Docker Desktop (WSL 2). Проверка выполнена на этом ПК. Облачная учебная ВМ из ДЗ №4 была удалена после предыдущего задания.

Адрес MCP передан параметром запуска `-c 'mcp_servers.ipr5.url="http://127.0.0.1:8000/mcp"'`. Запрос вызова `lookup_club_room` подтверждён один раз в клиенте.

Диалог из режима Transcript в Codex CLI:

```text
› Где встречается клуб с идентификатором orbit? Проверь через доступный справочник.
• Проверю в доступном справочнике, где встречается клуб с идентификатором orbit.
• Called ipr5.lookup_club_room({"club_id":"orbit"})
  └ Б-204
• По данным справочника, клуб orbit встречается в аудитории Б-204.
```
