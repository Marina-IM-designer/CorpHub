# Окружение контейнера

Пользователь: m.latysheva@infomaximum.com

## Внешние хосты

- a2.ch.corp.infomaximum.com
- a2.ch.imteams.org

Любой из хостов можно использовать для доступа к портам контейнера.

## Порты

| Назначение | Внутренний порт | Внешний порт |
|---|---|---|
| IDE (HTTP) | 5577 | 44189 |
| SFTP | 22 | 57753 |

IDE: http://<хост>/?session=44189
SFTP: <хост>:57753

## Ресурсы контейнера

- Память: 6.0 ГБ hard, 1.0 ГБ reservation, swap отключён
- CPU: 4.0 ядра max
- PIDs: 4096
- Дескрипторов на процесс: 65536

При превышении hard-лимита памяти ядро убивает процесс-нарушитель внутри контейнера; supervisord (PID 1) перезапускает его, контейнер продолжает работу.

## MCP-сервер (corphub-aggregator)

В контейнере доступен корпоративный MCP-агрегатор `mcp-manager`. Через него видны MCP-серверы, разрешённые текущему пользователю (per-user реестр).

- **URL**: `http://next-portal.preview.imteams.org/mcp-manager/v1/mcp` (HTTP, JSON-RPC 2.0, только `POST`).
- **Аутентификация**: `Authorization: Bearer <token>`. Без заголовка → `401 {"error":"unauthorized"}`.
- **Token**: `/etc/claude-code/mcp.token` (64 hex-символа). Генерируется `corphub-agent` при первом provision'е контейнера.
- **Health (без auth)**: `curl http://next-portal.preview.imteams.org/mcp-manager/v1/health`.
- **Реестр пользователя**: `curl -H "Authorization: Bearer $(cat /etc/claude-code/mcp.token)" http://next-portal.preview.imteams.org/mcp-manager/v1/registry`.

### Подключение к Claude Code

Подключение настроено автоматически в managed-конфиге `/etc/claude-code/managed-mcp.json` — Bearer-токен подставляется прямо в `headers`. Свежий контейнер сразу после `claude` показывает в `claude mcp list`:

```
corphub-aggregator: http://next-portal.preview.imteams.org/mcp-manager/v1/mcp (HTTP) - ✓ Connected
```

Инструменты доступны под нативным префиксом `mcp__corphub-aggregator__<server>__<tool>`. Реестр upstream-серверов (`backup-manager`, …) подхватывается на следующем `tools/list` через TTL кеша агрегатора (5 мин), без пересоздания контейнера.

Если `claude mcp list` показывает `Failed to connect` — проверь:

```bash
cat /etc/claude-code/managed-mcp.json   # должно содержать "headers": {"Authorization": "Bearer …"}
cat /etc/claude-code/mcp.token          # должно содержать 64 hex-символа
curl http://next-portal.preview.imteams.org/mcp-manager/v1/health                 # должно вернуть {"status":"ok"}
```

### Срок жизни и авторотация

Токен живёт 30 дней. При каждом обращении к `/v1/mcp` сервер автоматически продлевает срок, если до истечения осталось меньше 25% TTL (≈ 7.5 дней) — значение токена при этом не меняется, обновляется только дата истечения. Поэтому при регулярном использовании Claude Code токен фактически бессрочен.

Если контейнером не пользоваться 30+ дней подряд, токен истечёт и сервер начнёт отвечать `401 unauthorized`. Публичной команды «перевыпустить токен» нет — нужно пересоздать контейнер.
