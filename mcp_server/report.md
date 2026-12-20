# Отчет по ДЗ 5

Я нарешал на 8

## 4. Готовый инструмент на localhost

- `initialize`: моя команда и ответ

Сервер запущен из starter/ командой python server.py --host 127.0.0.1 --port 8000.

[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
$url = 'http://127.0.0.1:8000/mcp'
$headers = @('-H', 'Content-Type: application/json', '-H', 'Accept: application/json, text/event-stream')

'{"jsonrpc":"2.0","id":101,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"club-room-check","version":"1.0"}}}' | curl.exe --max-time 10 -sS -i @headers --data-binary '@-' $url

HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:51:27 GMT
server: uvicorn
content-type: application/json
content-length: 277

{"jsonrpc":"2.0","id":101,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}

$protocol = 'MCP-Protocol-Version: 2025-11-25'

- `notifications/initialized`: моя команда и HTTP-статус

'{"jsonrpc":"2.0","method":"notifications/initialized"}' | curl.exe --max-time 10 -sS -i @headers -H $protocol --data-binary '@-' $url

HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 19:51:27 GMT
server: uvicorn
content-type: application/json
content-length: 0

Тело ответа пустое.

- `tools/list`: моя команда и ответ

'{"jsonrpc":"2.0","id":102,"method":"tools/list"}' | curl.exe --max-time 10 -sS -i @headers -H $protocol --data-binary '@-' $url

HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:51:27 GMT
server: uvicorn
content-type: application/json
content-length: 336

{"jsonrpc":"2.0","id":102,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}

- `tools/call`: моя команда и ответ

'{"jsonrpc":"2.0","id":103,"method":"tools/call","params":{"name":"ping","arguments":{}}}' | curl.exe --max-time 10 -sS -i @headers -H $protocol --data-binary '@-' $url

HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:51:27 GMT
server: uvicorn
content-type: application/json
content-length: 133

{"jsonrpc":"2.0","id":103,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}

- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:

У ping в inputSchema пустой properties и нет обязательных полей, поэтому arguments: {}.

## 6. Поиск аудитории на localhost

- Вывод тестов:

python -m unittest discover -s tests -v

test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.001s

OK

- Список инструментов после регистрации поиска:

'{"jsonrpc":"2.0","id":102,"method":"tools/list"}' | curl.exe --max-time 10 -sS -i @headers -H $protocol --data-binary '@-' $url

HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:51:50 GMT
server: uvicorn
content-type: application/json
content-length: 769

{"jsonrpc":"2.0","id":102,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}

- Мои вызовы для `orbit` и `ORBIT` и оба результата:

'{"jsonrpc":"2.0","id":104,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' | curl.exe --max-time 10 -sS -i @headers -H $protocol --data-binary '@-' $url

HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:51:50 GMT
server: uvicorn
content-type: application/json
content-length: 137

{"jsonrpc":"2.0","id":104,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}

'{"jsonrpc":"2.0","id":105,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}' | curl.exe --max-time 10 -sS -i @headers -H $protocol --data-binary '@-' $url

HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:51:50 GMT
server: uvicorn
content-type: application/json
content-length: 177

{"jsonrpc":"2.0","id":105,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}

## 8. Контейнер на ВМ

- Мои команды сборки и запуска:

Запускал на локальном ПК с Windows через Docker Desktop. Команды из starter/:

docker build -t hw5-club-rooms .
docker run -d --name hw5-club-rooms -p 127.0.0.1:8000:8000 hw5-club-rooms
docker ps --filter name=hw5-club-rooms

- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:

1ee3cd8dd7df56b9707cdb0a3b73a748bd53acab31ebbc3ec80939023ab6c513
CONTAINER ID   IMAGE            COMMAND                  CREATED         STATUS        PORTS                      NAMES
1ee3cd8dd7df   hw5-club-rooms   "python server.py --…"   2 seconds ago   Up 1 second   127.0.0.1:8000->8000/tcp   hw5-club-rooms

После initialize и notifications/initialized повторил запросы на том же адресе.

'{"jsonrpc":"2.0","id":102,"method":"tools/list"}' | curl.exe --max-time 10 -sS -i @headers -H $protocol --data-binary '@-' $url

HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:52:18 GMT
server: uvicorn
content-type: application/json
content-length: 769

{"jsonrpc":"2.0","id":102,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}

'{"jsonrpc":"2.0","id":104,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' | curl.exe --max-time 10 -sS -i @headers -H $protocol --data-binary '@-' $url

HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:52:18 GMT
server: uvicorn
content-type: application/json
content-length: 137

{"jsonrpc":"2.0","id":104,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:
