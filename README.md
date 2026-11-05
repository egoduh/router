# Proxy Router Config

Единый конфиг маршрутизации для обхода блокировок на роутерах и устройствах.

## Архитектура

```
iPhone/MacBook ──→ RU Relay VPS (r.dushenkov.ru:443) ──→ NL VPS ──→ интернет
                    VLESS + WebSocket + TLS                VLESS + Reality + Vision
                    российский IP, Let's Encrypt           нидерландский IP

GL-MT6000 (дача) ──→ RU Relay VPS ──→ NL VPS ──→ интернет
                      (основной)       (fallback: напрямую)
```

Все устройства подключаются через **RU relay** — DPI видит обычный HTTPS на российский сервер. При недоступности relay роутер автоматически переключается на прямое подключение к NL VPS.

## Структура файлов

| Файл | Описание |
|---|---|
| `rules.yaml` | Правила маршрутизации (единый источник) |
| `shadowrocket-rules.list` | Авто-генерация для Shadowrocket |
| `shadowrocket.conf` | Полный конфиг Shadowrocket (серверы + правила) |
| `podkop-domains.lst` | Авто-генерация доменов для Podkop |
| `podkop-subnets.lst` | Авто-генерация подсетей для Podkop |
| `config.yaml` | Локальный шаблон для Clash Verge (не в git, секреты) |

Файлы `shadowrocket-rules.list`, `podkop-domains.lst`, `podkop-subnets.lst` генерируются автоматически из `rules.yaml` через GitHub Action при каждом push.

## Устройства

| Устройство | Софт | Подключение |
|---|---|---|
| GL-MT6000 (дача) | Nikki (Mihomo) на ImmortalWrt | RU Relay (fallback: NL VPS) |
| Cudy WR3000 (дом) | OpenWrt + Podkop | через podkop-domains/subnets |
| MacBook | Clash Verge | `config.yaml` |
| iPhone x4 | Shadowrocket | через RU relay |

## Telegram-прокси — ДЕМОНТИРОВАНЫ (2026-11-04)

**Telegram забанил прокси-идентичность NL-IP** (DC принимают TCP и режут любые
соединения по proxy-secret; обычные клиенты с того же IP работают). 4 ноября всё
демонтировано: tproxy-server, MTProxy, mtg остановлены и disabled, SNI-маршруты
cdn/t3/mt/swcdn и dokodemo-инбаунды удалены, QR и ссылки изъяты. Семья ходит в
Telegram через Shadowrocket/VLESS (`r.dushenkov.ru`) — работает, включая звонки.

Восстановление (если бан снимут): бэкапы `/root/*.bak-*` на обоих серверах
(sni-dispatch, xray config, profiles.json, mtg.toml, vhost'ы), профили tproxy
`family` (websocket) и `default` (https). Ниже — историческая карта.

**Уроки:** (1) звонки не идут через WEB-прокси by design — нужен MTProto-вход;
(2) `dd` в C-MTProxy = random padding, fake-TLS делает только mtg; (3) секрет
MTProto-ссылки — строго base64url; (4) fake-TLS клиент шлёт SNI домена из секрета;
(5) Мегафон душит https-carrier — websocket держит ~600 КБ/с; (6) один IP на все
телеграм-прокси семьи = риск скорого бана при активном использовании.

---

### ИСТОРИЯ: Telegram WEB proxy + MTProto (2026-10-31, снято с эксплуатации)

### Почему две ссылки

- WEB-прокси (tproxy) **не переносит звонки** — клиенты его исключают (IOS.md: «Calls remain
  SOCKS5-only»). Нужен отдельный MTProto-вход.
- `dd`-префикс в официальном C-MTProxy = random padding, **не** fake-TLS → звонковый вход
  терминирует **mtg** (нативный fake-TLS, сертификат маскируется под Apple).
- Мегафон душил длинные HTTPS-запросы https-carrier (большие файлы вставали на ~2 МБ).
  Carrier **websocket** у того же tproxy-server даёт ~600 КБ/с. Поэтому единый профиль — websocket.

### Карта маршрутов

**MSK (91.237.249.125), nginx stream SNI-диспетчер :443** (`streams-enabled/sni-dispatch.conf`):

| SNI | Upstream | Что это |
|---|---|---|
| `r.dushenkov.ru` | 127.0.0.1:8444 → xray vless-ws | основной VPN |
| `cdn.dushenkov.ru` | 127.0.0.1:8445 → tproxy-server | WEB-прокси Telegram |
| `t3.dushenkov.ru`, `mt.dushenkov.ru`, **`swcdn.apple.com`** | 127.0.0.1:2397 (xray dokodemo) → VLESS `nl-dacha` → NL mtg:8443 | MTProto для звонков |
| `t1`/`t2.dushenkov.ru` | Турция 82.26.136.119 | легаси |

⚠️ Клиент fake-TLS шлёт SNI **домена из секрета** (`swcdn.apple.com`), не адреса прокси —
поэтому этот SNI прописан в диспетчере.

**Профили tproxy-server (MSK)** `/etc/tproxy-server/profiles.json`, оба backend `127.0.0.1:2399`
(dokodemo → VLESS → NL → C-MTProxy :2398):

- `family` — carrier **websocket** — раздаём всем (секрет также в `-S` MTProxy на NL)
- `default` — carrier https — запасной (ссылка остаётся рабочей)

**NL (151.242.88.69), nginx stream SNI-диспетчер :443** (`streams-enabled/sni-dispatch.conf`,
http-vhost'ы переехали на `127.0.0.1:8447`):

| SNI | Upstream | Что это |
|---|---|---|
| `mt.dushenkov.online`, `swcdn.apple.com` | 127.0.0.1:8443 (**mtg**) | запасной MTProto-вход |
| default | 127.0.0.1:8447 (nginx TLS) | `cdn.dushenkov.online` (tproxy NL), `r.dushenkov.online` (ws-relay) |

### Эксплуатация

- MTProxy на NL: два `-S` секрета (`/etc/mtproxy/mtproxy.env`, drop-in `two-secrets.conf`).
  **Секрет профиля tproxy обязан совпадать с одним из `-S` MTProxy** — иначе рукопожатия
  MTProto молча падают (диагностика: стримы чурнятся, dial_failures=0).
- Секрет MTProto-ссылки — **base64url** от mtg (`mtg access /etc/mtg.toml`); hex-вариант iOS не принимает.
- Ротация секрета WEB: NL `/etc/mtproxy/mtproxy.env` + profiles.json на обеих машинах → рестарт
  `mtproxy` (NL) и `tproxy-server` (MSK).
- Метрики tproxy: `curl 127.0.0.1:8081/metrics` (MSK) — sessions/streams_live, bytes_up/down,
  dial_failures. Застой байтов при живых сессиях = режет DPI.
- ⚠️ На RU-relay `refresh-mtproxy-config.timer` отключён (core.telegram.org недоступен из РФ).
- Наружу открыты 80/443 (+8443 на NL — mtg, легаси-порт); прочее — loopback-only.

### Известные хвосты

- Обрыв WEB-websocket после ~86 МБ (наблюдался у Мегафона): соединение живо, качает 600 КБ/с,
  потом умирает и пересоздаётся. Ловушка FIN/RST ещё не поймала момент.
- `mt.dushenkov.ru` разъезжается по DNS до 3 ч (отрицательный кэш резолверов); `t3` работает сразу.

## Серверы

### CA VPS (третий exit + Telegram, AS400992 ZhouyiSat) — 2026-11-05

- **IP**: 185.214.102.47, Debian 13, SSH порт 10032 (key-only)
- **Роль**: третий exit-нод в другом AS (страховка от блокировок подсетей Hostkey) + **mtg** (MTProto fake-TLS) на свежем IP для Telegram-звонков (NL-IP забанен Telegram'ом как прокси 04.11)
- **Inbound 1 — XHTTP** (:443): VLESS+Reality+XHTTP (mode auto, xmux≤3, xPaddingBytes 100-1000) — транспорт 2026 года против поведенческого анализа ТСПУ; dest `www.microsoft.com`
- **Inbound 2 — Vision** (:24575): VLESS+Reality+Vision-TCP — совместим со всеми клиентами
- **Xray-core v26.10.31 (пинен!)**: сервер требует X25519MLKEM768 в ClientHello → клиенту нужен Shadowrocket ≥2.2.93 (PQ) или mihomo ≥1.19.30 / свежий Xray. mihomo 1.19.25 и стоковый sing-box НЕ подключатся (см. SagerNet/sing-box#4520)
- **mtg**: :8449, secret с fake-доменом www.samsung.com, `tolerate-time-skewness=1h`; наружу доступен **только с MSK** (UFW from 91.237.249.125) — прямой probing TG-сканеров невозможен; чужие TLS-пробы получают настоящий сертификат samsung (fallback mtg)
- **Маршрут клиентов**: `t3.dushenkov.ru:443` (MSK SNI-диспетчер, SNI из секрета = www.samsung.com) → CA mtg
- **Канарейка**: `/usr/local/bin/tg-canary` каждые 10 мин (mtg alive + DC reachability + flood ошибок в journal = ранний детект FIN-churn-бана) → алерты ntfy
- **Анти-бан дисциплина**: не регистрировать в @MTProxybot; ramp — неделя только egoduh; прокси = режим «VPN выключен»/звонки, не весь TG-трафик семьи
- **Hardening**: UFW (10032/443/24575 + 8449 только с MSK), fail2ban, unattended-upgrades, sysctl — по плейбуку SECURITY-AUDIT.md
- **Клиентские конфиги**: живые UUID/ключи — НЕ в этом публичном репо; раздача через `https://r.dushenkov.ru/c/e7f3a1b9/{name}.conf` (сейчас CA-ноги только в egoduh.conf)

### NL VPS (основной)

- **Протокол**: VLESS + Reality + TCP, flow: xtls-rprx-vision
- **Порт**: 24575; также WireGuard :51820, nginx 80/443 (`r.dushenkov.online`, `cdn.dushenkov.online`)
- **SSH**: `ssh -p 10030 root@151.242.88.69`
- **Безопасность**:
  - SSH: нестандартный порт, только ключ, пароль отключён
  - UFW: открыты только SSH и Xray
  - fail2ban: активен
  - 3x-ui панель закрыта снаружи, доступ только через SSH-туннель

### RU Relay VPS

- **SSH**: `ssh -p 2222 root@91.237.249.125` (только напрямую, не через Clash)
- **Домен**: `r.dushenkov.ru`; SNI-диспетчер на 443: `/etc/nginx/streams-enabled/sni-dispatch.conf` (t1/t2.dushenkov.ru → Турция 82.26.136.119, cdn.dushenkov.ru → :8445)
- **Протокол**: VLESS + WebSocket + TLS (Let's Encrypt)
- **Path**: `/ws`
- **Назначение**: relay для всех устройств, чтобы DPI не видел подключение к зарубежному IP
- **Маршрутизация**: каждый клиент relay → свой UUID на NL VPS (разделение трафика)
- **Безопасность**:
  - SSH: нестандартный порт, только ключ, пароль отключён
  - UFW: открыты только SSH, HTTP, HTTPS
  - fail2ban: активен
  - nginx: сайт-заглушка на главной, WS proxy на секретном path

### Сводка безопасности

| | RU Relay | NL VPS |
|---|---|---|
| SSH порт | нестандартный | нестандартный |
| SSH авторизация | только ключ | только ключ |
| Firewall (UFW) | да | да |
| fail2ban | да | да |
| Панель управления | нет | закрыта, SSH-туннель |
| Лишние порты | нет | нет |

## Настройка iPhone (Shadowrocket)

### Способ 1: полный конфиг (рекомендуется)

Скачай `shadowrocket.conf` и импортируй: **Config → + → Import from file**

Конфиг включает сервер RU-Relay и все правила маршрутизации.

### Способ 2: по ссылке

Отправь себе ссылку и открой на iPhone — Shadowrocket добавит сервер автоматически:
```
vless://UUID@r.dushenkov.ru:443?encryption=none&security=tls&sni=r.dushenkov.ru&type=ws&host=r.dushenkov.ru&path=%2Fws#RU-Relay
```

Затем добавь правила: **Config → Edit Plain Text → [Rule]**:
```
[Rule]
RULE-SET,https://raw.githubusercontent.com/egoduh/router/main/shadowrocket-rules.list,PROXY
FINAL,DIRECT
```

## Как обновить правила маршрутизации

1. Отредактируй **только `rules.yaml`** в этом репо
2. Сделай `git push`
3. GitHub Action автоматически сгенерирует `shadowrocket-rules.list`, `podkop-domains.lst`, `podkop-subnets.lst`
4. Роутер подтянет автоматически (раз в сутки) или вручную: перезапустить Nikki
5. Shadowrocket подтянет при переподключении или вручную: Config → Update
6. Podkop подтянет при перезагрузке или по расписанию

## На роутере (GL-MT6000)

1. Открой **http://192.168.1.1** → **Services → Nikki → Editor**
2. Выбери файл `/etc/nikki/profiles/main`
3. Роутер настроен с двумя прокси: RU-Relay (основной) и NL-Direct (fallback)
4. Переключение автоматическое (режим fallback, проверка каждые 5 мин)

## Dashboard роутера

- **URL:** http://192.168.1.1:9090/ui/
- **Secret:** см. `uci get nikki.mixin.api_secret` на роутере
