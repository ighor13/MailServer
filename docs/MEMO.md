# Почта на spareparts — памятка

## 1. Входы

| Что | Адрес | Логин | Пароль |
|---|---|---|---|
| **Вебмейл** (Roundcube) | https://spareparts.furgon-center.ru/ | свой ящик (см. п.2) | пароль ящика |
| **Панель управления почтой** (PostfixAdmin) | https://spareparts.furgon-center.ru/postfixadmin/ | `i@ttm-c.ru` | `<REDACTED>` |

Логин `i@ttm-c.ru` — **суперадмин**: может управлять всеми почтовыми доменами и ящиками.

## 2. Уже существующие ящики

| Домен | Ящик | Пароль |
|---|---|---|
| ttm-part.ru | `info@ttm-part.ru` | `<REDACTED>` |
| gruzovik-part.ru | `info@gruzovik-part.ru` | `<REDACTED>` |
| kz77.ru | `info@kz77.ru` | `<REDACTED>` |
| stoopt.ru | `info@stoopt.ru` | `<REDACTED>` |

В каждом домене есть ролевые алиасы `abuse@`, `hostmaster@`, `postmaster@`, `webmaster@` → они пересылают на `info@<домен>`.

## 3. Настройки для почтовых программ (Outlook, Thunderbird, телефон)

| Параметр | Значение |
|---|---|
| IMAP (входящая почта) | `spareparts.furgon-center.ru`, порт **993**, SSL/TLS |
| POP3 (входящая почта) | `spareparts.furgon-center.ru`, порт **995**, SSL/TLS |
| SMTP (исходящая почта) | `spareparts.furgon-center.ru`, порт **465** (SSL/TLS) **или 587** (STARTTLS) |
| Имя пользователя | **полный адрес** (например `info@ttm-part.ru`) |
| Пароль | пароль этого ящика |

## 4. Как что делать в панели

Вход: https://spareparts.furgon-center.ru/postfixadmin/ (логин `i@ttm-c.ru`).

- **Добавить домен:** Domain List → «Add Domain». Поля «Aliases» и «Mailboxes» ставить `0` (без ограничения).
- **Добавить ящик:** Virtual List → выбрать домен → «Add Mailbox» (логин — полный адрес, напр. `info@домен`).
- **Сделать пересылку (алиас):** Virtual List → «Add Alias» → «Alias» — адрес, «Target» (Кому) — куда пересылать.
- **Сменить пароль ящика:** Virtual List → «редактировать» у ящика → поле пароля.
- **Посмотреть/изменить ролевые алиасы** (`postmaster@` и т.п.): Virtual List → таблица «Алиасы» → «редактировать», поле «Кому».

## 5. Чего в панели не сделать (только админ)

- **DNS для нового домена:** MX `10 spareparts.furgon-center.ru`, TXT `default._domainkey` (ключ DKIM), TXT `_dmarc`. Для существующих 4 доменов уже прописано.
- **DKIM-ключ** для нового домена генерируется на сервере — попросить админа.
- Сервер/SSH, файрвол, антиспам, fail2ban — настроены, не трогать.

Админ: ighor@ighor.ru
