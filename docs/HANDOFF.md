# spareparts: почтовый сервер — план и передача в новую сессию

> **ПРАВИЛО (указание владельца, 30.12.2026):** spareparts — РАБОЧИЙ сервер. **Любые изменения на машине (сервер, файлы, конфиги, БД, пакеты, порты, сервисы, ipfw, fail2ban, права, cron, DNS и т.п.) — ТОЛЬКО с явного согласия владельца.** Диагностика без изменений (чтение логов, cat/ls/grep/ps/sockstat/postconf, curl-пробы) — свободно. Любое изменение: сначала анализ — что вижу, что предлагаю, последствия — потом разрешение, затем по одному шагу с проверкой результата.

Дата: 29.12.2026 (обновляется по ходу). Всё ниже — состояние на актуальный момент.

## 1. Где мы и как зайти

- Хост: FreeBSD 14.3-RELEASE-p16 CUSTOM (хост `furgon-center.ru` / `root@freebsd`), jail **`spareparts`** (JID меняется).
- Доступ (из джейла `openterminal`, где работает агент):
  ```
  ssh -i <REDACTED> \
      -o IdentitiesOnly=yes -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null \
      root@83.242.170.132
  ```
  Ключ ed25519; публичный ключ прописан в `/home/jail/spareparts/root/.ssh/authorized_keys` (на хосте).
  В `/home/jail/spareparts/etc/ssh/sshd_config` явно включено: `PermitRootLogin prohibit-password` (только ключ; пароль нельзя).
- Параметры джейла:
  - path: `/home/jail/spareparts` → ZFS `zdata/home/jail/spareparts` (quota=250G, refquota=200G, compression=zstd-7, mountpoint наследуется)
  - hostname: `spareparts.furgon-center.ru`
  - IP: `83.242.170.132/27`, defaultrouter `83.242.170.129`, resolv.conf `8.8.8.8`
  - сеть: vnet, `epair1b`; в хосте `epair1a` в мосту `bridge0` (члены: `ext`, `epair0a` (web), `epair1a`)
  - cpuset: `cpuset -l 17-32 -j spareparts` (web 0-16, openterminal 42-47) — проверять `cpuset -g -j spareparts` на хосте
  - `jail.conf`: блок `spareparts` (prestart: epair1 create + bridge0 addm epair1a; poststop: bridge0 deletem epair1a, epair1a destroy, arp -d 83.242.170.132; poststart: cpuset)
  - `jail_list="web openterminal spareparts"` в `/etc/rc.conf` хоста
- Соседи по `bridge0`: `web` (`.131`), `openterminal` (не-vnet, `int0`, 192.168.0.111).
- RCTL: `kern.racct.enable=0` (в ядре есть RACCT/RCTL но с `RACCT_DEFAULT_TO_DISABLED`; в `/boot/loader.conf` правка была, но хост не перезагружался ~119 дней). **rctl-строки в `jail.conf` закомментированы — не включать до ребута хоста.**

## 2. Текущее состояние джейла spareparts

- Корень установлен из `/usr/src`: `make installworld DESTDIR=...` + `make distribution` (FreeBSD 14.3-RELEASE-p16), ~908 МБ.
- `/etc/rc.conf` джейла:
  ```
  ifconfig_epair1b="inet 83.242.170.132 netmask 255.255.255.224"
  defaultrouter="83.242.170.129"
  sshd_enable="YES"
  ```
- `/etc/resolv.conf`: `nameserver 8.8.8.8`.
- Работают: `sshd` (порт 22), `syslogd`. Пользователей (кроме root) нет.
- `/usr/ports` — дерево **main (head)**, скачано 29.12.2026 tarball'ом `https://github.com/freebsd/freebsd-ports/archive/refs/heads/main.tar.gz` и распаковано (294 МБ, без `.git`).
- `/etc/make.conf`: `WRKDIRPREFIX=/var/obj`; каталог `/var/obj` создан.
- `pkg` НЕ установлен; порты не собирались; `postfixadmin` и пр. отсутствуют.
- Свободно на датасете: ~199 ГБ (refquota 200G).

## 3. Решения владельца (согласовано)

- Всё ставим **из портов** (сборка из исходников), дерево **main (head)**, только внутри джейла; хост не трогаем.
- Стек (вместо sendmail):
  - **Postfix** — MTA (virtual mailbox domains, SQL-карты)
  - **Dovecot** — IMAP/POP3 + SASL для Postfix
  - **PostgreSQL** — самая свежая стабильная в портах (**19.0**)
  - **PostfixAdmin** — веб-панель (домены/ящики/алиасы/квоты) — **веб-интерфейс для сотрудника-не-админа**
  - **Roundcube** — вебмейл
  - **SpamAssassin** — антиспам (свой, внутри джейла; per-user настройки; хостовый милтер НЕ пробрасывать)
  - **OpenDKIM** — DKIM-подпись (opendkim-genkey, milter)
  - **Apache 2.4 MPM worker + PHP (ZTS) + mod_php**
  - **TLS — Let's Encrypt** (acme.sh), для Apache (веб-интерфейс/вебмейл), далее и для почтовых сервисов
- Позже можно переехать с mod_php на php-fpm + `mod_proxy_fcgi` (ZTS тогда не нужен).
- Смысл: сервер отдадут сотруднику (он не админ) — он сам заводит домены/ящики/алиасы через панель; root-обслуживание (сертификаты, DKIM, конфиги) — на владельце.
- **Ansible** — управление конфигурацией из нашего джейла `openterminal` (python 3.12 + venv, `ansible-core`), цель — `spareparts` по SSH. На цель первым портом ставим **`lang/python312`** (без python на цели у Ansible доступны только `raw`/`shell`). Плейбуки и шаблоны — в `spareparts-mail/ansible/`.
- **Админы PostfixAdmin** (суперадмины): `ighor@ighor.ru`, `i@ttm-c.ru` (логины могут быть с любых доменов, не обязательно почтовых). Пароли (сгенерированы 30.12.2026):
  - `ighor@ighor.ru` — `<REDACTED>`
  - `i@ttm-c.ru` — `<REDACTED>`
- **Веб-интерфейсы** (Apache, HTTPS): `https://spareparts.furgon-center.ru/postfixadmin/` — панель доменов/ящиков; `/roundcube/` — вебмейл; сертификат Let's Encrypt на `spareparts.furgon-center.ru`.
- **Почтовые домены/ящики** — создаются с нуля; переносить старую почту не нужно (её нет). Старый почтовый хост (куда раньше смотрели MX доменов вроде ttm-part.ru и раскладывали их письма по локальным папкам) — забыть, не трогаем. Теперь эти домены (ttm-part.ru, stoopt.ru и др.) будут самостоятельными виртуальными доменами на `spareparts`: их MX → `spareparts.furgon-center.ru`, а записи MX/SPF/DKIM/DMARC — в их DNS-зонах. В PostfixAdmin можно создавать разные ящики с одинаковым локальным именем в разных доменах (логин = полный email; Maildir: `/var/vmail/<domain>/<local>/Maildir`).

## 4. Версии в дереве портов (проверено 29.12.2026)

| Порт | Версия | Примечание |
|---|---|---|
| databases/postgresql19-server | 19.0 | есть также 16.16 / 17.12 / 18.7. `PGSQL_DEFAULT=18` в `Mk/bsd.default-versions.mk` → нужно `DEFAULT_VERSIONS+=pgsql=19` в make.conf **до** сборки |
| mail/postfix | 3.11.8 | опции: MYSQL, **PGSQL**, SASL, SQLITE, TLS, PCRE2, NIS, TEST, TLSRPT (нужны PGSQL, SASL, TLS, PCRE2) |
| mail/dovecot | 2.3.21.1 | есть `mail/dovecot24` 2.4.5 (решить, что берём; классика — 2.3); `mail/dovecot-pigeonhole` 0.5.21.1 (Sieve) |
| mail/postfixadmin | 3.4.dev.20211018 | старый снапшот; **лучше `mail/postfixadmin33` 3.3.15** (IGNORE_WITH_PHP=86 → не php86) |
| mail/roundcube | 1.7.7 | USE_PHP: mbstring session iconv dom xml intl zip filter fileinfo exif ctype |
| mail/spamassassin | 4.0.3 | — |
| mail/opendkim | 2.10.3 | есть `opendkim-devel` |
| security/acme.sh | 3.1.8 | есть `py-certbot` и плагины |
| www/apache24 | 2.4.x | MPM опции порта: `MPM_PREFORK`, `MPM_WORKER`, `MPM_EVENT`, `MPM_SHARED` |
| lang/php82..php86 | `PHP_DEFAULT=8.5` | опции: CLI CGI FPM ZTS DTRACE EMBED IPV6 LINKTHR MYSQLND PCRE PHPDBG; для mod_php — `www/mod_php8x` |

## 5. План работ (порядок)

0. **`lang/python312`** — собрать первым (нужен Ansible-модулям на цели; без него только `raw`/`shell`).
1. **make.conf**: добавить `DEFAULT_VERSIONS+=pgsql=19 php=85 python=3.12` (php-версию уточнить под postfixadmin33/roundcube). Зафиксировать опции портов через `make -C /usr/ports/<путь> config` (или `/var/db/ports/<path>/options`).
2. **ports-mgmt/pkg** — собрать (нужен для регистрации installworld-портов): `make -C /usr/ports/ports-mgmt/pkg -DBATCH install clean`.
3. **PostgreSQL 19**: `databases/postgresql19-server` (+client libs, если не подтянутся). initdb, `postgresql_enable="YES"` в rc.conf джейла, старт, создать роль/БД `postfix` (и при необходимости `roundcube`).
4. **Apache 2.4 (MPM worker) + PHP 8.x (ZTS) + mod_php**:
   - `www/apache24` (MPM_WORKER; модули: ssl, headers, rewrite, proxy/proxy_http/proxy_fcgi заранее — пригодится; vhosts, dir, mime…).
   - `lang/php85` (или 84) с опциями **ZTS**, `CLI`, `FPM` (на будущее), плюс расширения для PostfixAdmin/Roundcube: pdo_pgsql, pgsql, mbstring, session, iconv, dom/xml, intl, zip, filter, fileinfo, exif, ctype, openssl, curl, gd (по потребности).
   - `www/mod_php85` (соберётся против ZTS-php; проверить, что модуль совместим с worker).
5. **Postfix 3.11.8** (PGSQL SASL TLS PCRE2): main.cf/master.cf — virtual_mailbox_domains/maps/aliases/uid_maps/gid_maps через `pgsql:`, SASL через Dovecot (`smtpd_sasl_type=dovecot`, `smtpd_sasl_path=private/auth`), milters: opendkim, spamass-milter; `postfix_enable="YES"`.
6. **Dovecot** (2.3.x, опция PGSQL; + pigeonhole/Sieve при желании): dovecot.conf — `mail_location=/var/vmail/%d/%n`, passdb/userdb SQL (postgres), сокет SASL для Postfix, IMAP/POP3 (+993), SSL; пользователь `vmail` (uid/gid), каталог `/var/vmail` — **в общем датасете джейла** (решение владельца: отдельный датасет/квота для почты не нужен — 200G refquota на всё, бэкапим датасет целиком). Если позже понадобится — почту можно вынести в отдельный дочерний датасет без переустановки: остановить postfix/dovecot, `zfs create zdata/home/jail/spareparts/var/vmail` (mountpoint `/home/jail/spareparts/var/vmail`), перенести каталог (`mv vmail vmail.old` → `zfs create` → `cp -Rp vmail.old/. vmail/` → `rm -rf vmail.old`), задать квоту; refquota родителя данные дочернего датасета не считает.
7. **PostfixAdmin 3.3.15**: PostgreSQL-схема (upgrade.php или SQL из пакета), vhost на apache, admin-пароль; вход в панель по HTTPS.
8. **Roundcube 1.7.7**: vhost, `config.inc.php` (IMAP/SMTP localhost, TLS), проверка php-расширений; при желании — хранение контактов/настроек в Postgres.
9. **SpamAssassin 4.0.3** + `spamass-milter` (проверить, что порт есть: `mail/spamass-milter`): milter в Postfix, `sa-update`, пороги, свои правила/per-user; всё внутри джейла.
10. **OpenDKIM 2.10.3**: `opendkim-genkey -D /usr/local/etc/opendkim/keys/<domain> -d <domain> -s default`, ключи/таблица ключей, milter в Postfix.
11. **Let's Encrypt (acme.sh)**: выпуск сертификата (webroot у Apache или standalone), установка в vhost'ы apache (веб-интерфейс и webmail), автопродление (acme.sh --install-cert ... --reloadcmd), позже — сертификаты для Postfix/Dovecot (SMTP/IMAP TLS).
12. **DNS** (вне джейла; зона на хосте `named`): A/MX/SPF/DKIM/DMARC для почтовых доменов.
13. **Проверки**: порты 25/587/143/993 (smtp/imap), отправка-приём, панель PostfixAdmin (создание ящика), вход в Roundcube, GTUBE-тест спама, DKIM-проверка, `openssl s_client` на TLS, перезагрузка джейла (сервисы поднимаются).

## 5.1. Ansible (решено)

- **Control node**: джейл `openterminal` — python 3.12, venv `/home/openterminal/venv` (pip 25.0.1), PyPI доступен. Установка (root не нужен):
  ```
  /home/openterminal/venv/bin/pip install ansible-core
  /home/openterminal/venv/bin/ansible-galaxy collection install community.general community.postgresql community.crypto ansible.posix
  ```
- **Target**: `spareparts` (root@83.242.170.132), ключ `<REDACTED>`.
- **Python на цели**: `lang/python312` из портов (первый порт). Пока его нет — плейбук `00-bootstrap` работает через `raw`/`shell`; после установки python — обычные модули (`template`, `copy`, `file`, `user`, `sysrc`, `service`, `community.postgresql` и т.д.; для postgres-модулей нужен `psycopg2` в python цели — ставить из портов `databases/py311-psycopg2`/`py312-psycopg2` или pip'ом в python цели).
- **Структура проекта** (создать):
  ```
  spareparts-mail/ansible/
    ansible.cfg
    inventory.ini
    playbooks/
      00-bootstrap.yml      # make.conf (DEFAULT_VERSIONS), /usr/ports, ports-mgmt/pkg, lang/python312 + ansible-нужный минимум
      10-postgres.yml       # postgresql19-server, initdb, роль/БД посфикс
      20-apache-php.yml     # apache24 (MPM worker), php85 ZTS, mod_php, расширения
      30-postfix.yml
      40-dovecot.yml
      50-postfixadmin.yml
      60-roundcube.yml
      70-spamassassin.yml
      80-opendkim.yml
      90-acme-tls.yml
    roles/  templates/  files/
  ```
- **Правила**: долгие сборки портов — `shell: make -C /usr/ports/... -DBATCH install clean` с `async`/`poll` и логом в `/var/log/ports-<name>.log`; секреты (пароли БД, PostfixAdmin) — `ansible-vault` или вне git; шаблоны конфигов — в репозитории; повторный прогон должен быть идемпотентен.
- **Не автоматизируется**: DNS-записи (вне джейла), первичная выдача сертификата Let's Encrypt (нужен доступ к верификации домена), ответ на интерактивные вопросы мастера PostfixAdmin (делать SQL/CLI-путём).

## 6. Грабли и замечания

- **`PGSQL_DEFAULT=18`** в `Mk/bsd.default-versions.mk` → если хотим 19, `DEFAULT_VERSIONS+=pgsql=19` надо прописать **до** сборки всего, иначе клиентские библиотеки соберутся 18-е.
- **PHP_DEFAULT=8.5**; postfixadmin33 объявляет `IGNORE_WITH_PHP=86` (не 86). Совместимость 8.5 с postfixadmin33 / roundcube 1.7.7 проверить; при проблемах — php84/83.
- **mod_php + mpm-worker** требует ZTS-сборки PHP (порт `php*` сам об этом предупреждает). Нужно проверить, что `www/mod_php8x` собирается против ZTS-php.
- **postfixadmin vs postfixadmin33**: `mail/postfixadmin` — `3.4.dev.20211018`, лучше брать `mail/postfixadmin33` (3.3.15).
- **dovecot 2.3.21.1 vs dovecot24 2.4.5** — решить до сборки; по умолчанию `mail/dovecot` = 2.3.
- `WRKDIRPREFIX=/var/obj` — work-каталоги вне дерева портов (в датасете); следить за местом (refquota 200G).
- Сборка из портов — долго (часы на всё); делать ssh-командами с `nohup` и логами в `/var/log/`, чтобы не терялось при обрыве сессии.
- **RCTL выключен** (`kern.racct.enable=0`) — `rctl`-строки в `jail.conf` закомментированы, не включать (иначе `jail` не стартует из-за ошибки `exec.poststart`).
- **Хост не трогать** (кроме DNS-зон, если нужно). Всё внутри джейла.
- Хостовый SpamAssassin/milter НЕ использовать (изоляция per-user данных).

## 7. Полезные команды

```
# шпаргалка для логов/проверок внутри джейла
jexec spareparts sockstat -4 -l | grep -E ':(25|587|143|993|80|443|5432) '
tail -n 50 /home/jail/spareparts/var/log/auth.log

# сборка порта
make -C /usr/ports/mail/postfix -DBATCH install clean
make -C /usr/ports/www/apache24 config          # выбрать MPM worker
make -C /usr/ports/lang/php85 config            # включить ZTS
```

## 8. Статус (обновлено 30.12.2026, ~00:15 UTC)

- [x] jail spareparts создан, сеть/SSH работают, root-ключ настроен
- [x] корень из /usr/src (FreeBSD 14.3-RELEASE-p16)
- [x] /usr/ports (main) в `/usr/ports`
- [x] `/etc/make.conf`: `WRKDIRPREFIX=/var/obj`, `DEFAULT_VERSIONS+=pgsql=19`, `ALLOW_UNSUPPORTED_SYSTEM=yes`, `MAKE_JOBS_NUMBER=8`
  (важно: порты main уже не поддерживают 14.3 — без `ALLOW_UNSUPPORTED_SYSTEM=yes` сборка падает)
- [x] `ports-mgmt/pkg` 2.10.0 собран из портов и установлен
- [x] `lang/python312` 3.12.16_1 собран из портов (`/usr/local/bin/python3.12`)
- [x] Ansible на control node (venv `/home/openterminal/venv`): `ansible-core 2.21.7`, установлен pip-бандл `ansible` (коллекции: community.general 13.5.2, community.postgresql 4.2.2, community.crypto 3.6.0, ansible.posix 2.2.2; galaxy.ansible.com отдавал 503 — обошли через pip-бандл)
- [x] проект `spareparts-mail/ansible/`: `ansible.cfg`, `inventory.ini` (группа `[jails]`, хост `spareparts`), `playbooks/10-postgres.yml`, `20-apache-php.yml`, `30-postfix.yml`, `40-dovecot.yml`; `ansible ... -m ping` и `setup` работают
- [~] **PostgreSQL 19.0**: СДЕЛАНО — собран из портов (LLVM/DOCS off), initdb прошёл, `postgresql_enable=YES`, слушает `127.0.0.1:5432`. Нюанс: в джейле нужен `allow.sysvipc = 1;` в jail.conf на хосте (иначе initdb падает на shmget). Владелец добавил `allow.sysvipc = 1` и расширил cpuset до `17-40` (вместо 17-32), джейл перезапущен. Пользователь/БД для почты ещЁ не созданы.
- [ ] опции портов (заготовлены плейбуками): apache24 — `MPM_WORKER`, без `MPM_PREFORK`/`MPM_SHARED`; php85 — `ZTS`; php85-extensions — `MBSTRING INTL EXIF FILEINFO ZIP ZLIB PDO_PGSQL PGSQL CURL SOCKETS GD`; postfix — `PGSQL`; dovecot — `PGSQL`, без `LDAP`
- [x] **Apache 2.4.72 (mpm_worker, static) + PHP 8.5.14 (ZTS) + php85-extensions + mod_php85**: собраны и установлены; apache24_enable=YES, сервис запущен (порт 80, HTTP 200 на 127.0.0.1), php_module (shared) загружен; расширения: curl, exif, gd, intl, mbstring, pdo_pgsql, pgsql, zip (+ штатные). **Нюанс**: для mod_php85 надо тоже включить опцию ZTS (`/var/db/ports/www_mod_php85/options`) — иначе configure падает (pthreads_working не передан), т.к. apache2handler сам включает ZTS при threaded MPM.
- [x] **Postfix 3.11.8** (PGSQL) — установлен, настроен (main.cf: virtual_* через proxy:pgsql, LMTP в dovecot, SASL dovecot, TLS с LE-сертификатом, submission 587 / smtps 465 в master.cf); запущен.
- [x] **Dovecot 2.3.21.1** (PGSQL) — установлен, настроен (SQL passdb/userdb, Maildir /var/vmail/%d/%n/Maildir, LMTP и auth-сокеты в /var/spool/postfix/private/, TLS, IMAP/POP3 +993/995); запущен.
- [x] **PostfixAdmin 3.3.15** — установлен в /usr/local/www/postfixadmin33 (public — docroot алиаса /postfixadmin), config.local.php (pgsql, php_crypt:SHA512:5000), схема БД создана через setup.php, суперадмины созданы.
- [x] **Roundcube 1.7.7** — установлен (/usr/local/www/roundcube → /roundcube), БД roundcube (pgsql) + схема, config.inc.php (IMAP ssl://localhost:993, SMTP tls://localhost:587).
- [x] **TLS (Let's Encrypt)**: acme.sh 3.1.8, сертификат spareparts.furgon-center.ru (ECC) выдан (webroot /usr/local/www/spareparts), установлен в /usr/local/etc/ssl/spareparts/{fullchain,privkey}.pem, --reloadcmd "service apache24 reload"; Apache: 443 вкл (mod_ssl, rewrite, socache_shmcb), 80 — ACME + редирект на https.
- [x] **Проверено end-to-end**: создан тестовый домен/ящик (test.furgon-center.ru / test@), письмо через SMTP→LMTP→Maildir доставлено, IMAP-логин по TLS работает. (тестовый домен/ящик потом удалить!)
- [x] **SpamAssassin 4.0.3 + spamass-milter 0.4.0**: установлены, правила sa-update (? /var/db/spamassassin/4.000003), local.cf (required_score 5.0, rewrite_header, X-Spam-Flag/Status); rc.conf: spamd_enable=YES (флаги по умолчанию -c -u spamd -H /var/spool/spamd), spamass_milter_enable=YES, socket_owner/group=postfix, mode=660, localflags="-a"; Postfix: smtpd_milters=unix:/var/run/spamass-milter.sock, milter_default_action=accept. Тест GTUBE через SMTP: X-Spam-Flag: YES, score=999, tests=ALL_TRUSTED,GTUBE, тема *****SPAM*****. Не забыть: для локально отправленного через /usr/local/sbin/sendmail milter не работает (нужен non_smtpd_milters, если понадобится).
- [x] **OpenDKIM 2.10.3**: установлен; rc script `milter-opendkim` (имя `milteropendkim`), rc.conf: `milteropendkim_enable=YES`, `milteropendkim_socket=local:/var/run/opendkim/opendkim.sock`, `milteropendkim_socket_perms=0770` (**важно**: скрипт применяет эти права и к каталогу — с 0660 нет x и opendkim не стартует), `uid/gid=postfix`; `/usr/local/etc/mail/opendkim.conf` (Mode s, relaxed/simple, rsa-sha256, KeyTable/SigningTable/TrustedHosts → refile:/usr/local/etc/opendkim/...); ключи — `/usr/local/etc/opendkim/keys/<domain>/default.private`; таблицы KeyTable/SigningTable ПОКА ПУСТЫЕ (тестовый домен удалён). Postfix: `smtpd_milters = unix:/var/run/spamass-milter.sock local:/var/run/opendkim/opendkim.sock` (сначала SA, потом DKIM), `milter_default_action=accept`, `milter_protocol=6`. Тест подписи прошёл (DKIM-Signature).
- [x] Очистка: `pkg autoremove` (удалено 75 сборочных пакетов, осталось ~139), `/var/obj` пуст; тестовый домен/ящик/ключ удалены.
- [ ] осталось владельцу: добавить реальные домены/ящики в панели, прописать DNS (MX/SPF/DKIM/DMARC). PTR уже есть: 83.242.170.132 → spareparts.furgon-center.ru

## 8.1. Журнал

- 29.12.2026 вечер: всё подготовлено (jail, порты, pkg, python312, ansible).
- 30.12.2026 ~00:00 UTC: сборка postgres прервана из-за LLVM; опции `LLVM=off DOCS=off`; добавлен `MAKE_JOBS_NUMBER=8`; сборка перезапущена.
- 30.12.2026 ~00:15 UTC: PostgreSQL 19.0 запущен (после `allow.sysvipc=1` на хосте и рестарта джейла); запущена сборка apache+php.
- 30.12.2026 ~01:15 UTC: apache24 (worker) + php85 ZTS + расширения + mod_php85 установлены; apache запущен (порт 80, 200 OK). Сборка postfix — в процессе.
- 30.12.2026 ~01:40 UTC: postfix/dovecot/roundcube/postfixadmin/acme — установлены и настроены; LE-сертификат получен; почта проверена end-to-end (SMTP→LMTP→IMAP). Идёт сборка spamassassin.
- 30.12.2026 ~02:15 UTC: spamassassin + spamass-milter + opendkim настроены и проверены (GTUBE → spam, DKIM-подпись); тестовый домен удалён; выполнен pkg autoremove (75 пакетов) и чистка /var/obj. Всё готово к добавлению реальных доменов.
- В САМОМ КОНЦЕ работ (после установки всего): почистить work-каталоги в `/var/obj` (остатки llvm и др.) и выполнить `pkg autoremove` (сначала `pkg autoremove -n` — проверить список).
- 30.12.2026 13:30–13:37 MSK: джейл перезапускали в 13:13; домен `ttmparts.ru` (ящики info/orders/price/robot, DKIM) уже работает, письмо на 6,2 МБ доставлено. Внесены мелкие правки (см. раздел 8.2): `newaliases` → `/etc/aliases.db`; spamc: `--max-size=10485760 -u spamd` (в rc.conf). Патч spamass-milter (глушение `warnmacro`) был сделан и ОТКАЧЕН к стоковому порту (13:37). Все сервисы перепроверены — работают, тестовые письма удалены из info@ttm-part.ru.

## 8.2. Мелкие правки 30.12.2026 (13:30–13:37 MSK)

1. **`/etc/aliases.db`**: не был скомпилирован → `postfix/submission/smtpd: error: open database /etc/aliases.db` на каждом подключении. Сделано: `/usr/local/bin/newaliases` (это ссылка на postfix sendmail → postalias), создан `/etc/aliases.db` (131072 байт root:wheel 644).
2. **Предупреждение spamass-milter `Could not retrieve sendmail macro "i"`** — ОСТАВЛЕНО КАК ЕСТЬ (стоковый порт). Причина: spamass-milter 0.4.0 просит `{i}` (queue ID) на стадии MAIL FROM, а Postfix (MILTER_README) отдаёт `i` только с DATA/EOH/EOM; макросы `b`, `r`, `Z` Postfix не эмулирует вовсе. `warnmacro()` пишет только ОДИН раз на процесс милтера (не на письмо); queueid в 0.4.0 дальше нигде не используется (в `mlfi_envrcpt` эти макросы идут в синтезируемый для SA заголовок `Received:`, fallback'и корректные: дата/`SMTP`/`8.13.0`). Пробовали заглушить: патч `files/patch-warnmacro-silent` + пересборка порта — решено НЕ тащить локальный патч на проде и откачено (патч-файл удалён, порт пересобран стоковый, `pkg check -s` чисто). `milter_macro_defaults = i=unknown` в main.cf тоже не подходит (не покрывает b/r/Z и подсовывает фиктивные значения). → При обновлении порта ничего лишнего не сопровождаем.
3. **`spamc: skipped message, greater than max message size (512000 bytes)`** — крупные письма (напр., 6,2 МБ) не проверялись антиспамом. Решение: в `/etc/rc.conf` (бэкап `/etc/rc.conf.bak-20261230`) `spamass_milter_localflags="-a -- --max-size=10485760 -u spamd"` (10 МБ; аргументы после `--` уходят в spamc). Проверено: письмо 600 КБ → `identified spam (999.0/5.0) ... GTUBE`, письмо пропущено через сканирование.
4. **`spamd: failed to create readable default_prefs: /root/.spamassassin/user_prefs` и `bayes: ... Permission denied`** — spamc запускался без `-u`, поэтому spamd обрабатывал письмо под пользователем `root` (у spamc по умолчанию «текущий пользователь» = root), а spamd (uid 58) писать в `/root` не может; Bayes-обучение не работало. Решение: тот же `-u spamd` в аргументах spamc (дом. каталог `/var/spool/spamd`, `.spamassassin` принадлежит spamd). Теперь в логе `for spamd:58`, `user_prefs` создан в `/var/spool/spamd/.spamassassin/user_prefs`, ошибок нет. **Замечание:** пер-ящиковые настройки SA при этом не ведутся (все ящики под одним профилем spamd); для настоящих per-user настроек нужен `user_scores_dsn` (SQL) — отдельная задача, если понадобится.
5. Бэкапы конфигов: `/usr/local/etc/postfix/main.cf.bak-20261230` (main.cf фактически вернулся к исходному), `/etc/rc.conf.bak-20261230`.
6. **fail2ban: наша подсеть и свои IP не банятся** (30.12.2026 14:09–14:10 MSK, по указанию владельца): в `/usr/local/etc/fail2ban/jail.local` `[DEFAULT]` → `ignoreip = 127.0.0.1/8 ::1 83.242.170.128/27 31.134.165.194/32 31.40.98.2/32` (бэкап `jail.local.bak-20261230`; то же в Ansible-шаблоне `ansible/templates/fail2ban/jail.local.j2`), `fail2ban-client reload`; проверено `fail2ban-client get <jail> ignoreip` — у всех 7 джейлов всё на месте (127.0.0.0/8, 83.242.170.128/27, ::1, 31.134.165.194, 31.40.98.2). В /27 входят: шлюз .129, хост .130, web .131, spareparts .132, офисный выход .138, gashirka .156 — раньше roundcube-auth дважды банил gashirka (.156). Параметры бана: bantime 1h, increment ×2 до 1w, findtime 10m, maxretry 5 (sshd 4), dbpurgeage 1d.
7. **ИСПРАВЛЕНО (30.12.2026 14:12 MSK): бан теперь режет ВСЕ порты.** Раньше был только `00111 unreach port ip from table(1) to me 22` (создавал bsd-ipfw для sshd) — почтовые/веб-баны не блокировали 25/443/587/993 и т.п. Сделано: в `/usr/local/etc/ipfw.rules` добавлено правило `$IPF 150 deny ip from "table(1)" to any` до `established` (бэкап `ipfw.rules.bak-20261230`; скобки в двойных кавычках — иначе sh ругается); то же в Ansible `playbooks/91-ipfw.yml`. В живом ipfw: `ipfw add 150 deny ip from "table(1)" to any` (без flush), `ipfw delete 111`, удалён `/var/run/fail2ban/ipfw-started-table_1`, `service fail2ban restart` → actionstart видит `table(1)` в `ipfw show` и своё правило с портом 22 больше не создаёт. Проверено `fail2ban-client set sshd banip 192.0.2.99` → IP в table(1), `unbanip` → пусто; в ipfw одно правило 150.

### 8.4. Аудит прав файлов (30.12.2026 18:12 MSK, выполнено в джейле)

Снимок старых прав: `/root/perms-before-20261230.txt`. Всё сделано только внутри джейла spareparts.

- `chown root:postfix`, `chmod 640` → `/usr/local/etc/postfix/pgsql/virtual_{alias,domains,mailbox}_maps.cf` (были 644 root:wheel, внутри пароль БД postfix); каталог `postfix/pgsql` → 750 root:postfix. Проверено: postmap и SMTP RCPT работают (250 для info@ttm-part.ru, 550 для несуществующего).
- `/usr/local/www/postfixadmin33/config.inc.php` → 640 root:www (секретов реальных нет — дефолты, перекрытые config.local.php 640 root:www).
- `/usr/local/www/roundcube/logs` → 750 www:www, файлы → 640 www:www (`userlogins.log` и др.).
- `/usr/local/www/roundcube/temp` → 700 www:www; `/usr/local/www/postfixadmin33/templates_c` → 700 www:www, файлы → 600 www:www.
- `/var/log/apache24-spareparts-{access,error}.log`, `httpd-{access,error}.log`, `messages`, `ports-*.log`, `utx.log`, `utx.lastlogin` → 640 root:wheel (были 644).
- `/root` → 700 (было 750 root:wheel, а ighor в wheel — мог листать).
- Удалены: `/usr/local/etc/postfix/main.cf.bak-20261230` (идентичен main.cf) и `/root/default.private` (остаток тестового DKIM-ключа).
- Бэкапы `ipfw.rules.bak-20261230`, `fail2ban/jail.local.bak-20261230`, `/etc/rc.conf.bak-20261230` → 640.
- Проверено: веб 200/302, access.log пишется, httpd-error/php_errors без новых ошибок; почта/карты работают.
- НЕ трогали (уже правильно): dovecot-sql.conf.ext 600, roundcube config.inc.php 640 root:www, ssl 700/privkey 600, DKIM 600, /root/.ssh 700, acme 600, fail2ban.sqlite3 600, php_errors.log 640 www, auth.log/dovecot.log/fail2ban.log 600, vmail 700.
- Веб-проверка: config.local.php/config.inc.php/логи roundcube → 404 (не отдаются).
- **Установочные страницы: только для авторизованных (30.12.2026 18:31 MSK):** в `public/setup.php` и `public/upgrade.php` PostfixAdmin после `require_once('common.php');` добавлен гард: `if (!authentication_has_role("admin")) { header("Location: login.php"); exit(0); }` (бэкапы оригиналов: `/root/pa-backup-20261230/`, 700; при обновлении порта postfixadmin33 правку надо повторить). Из `spareparts.conf` IP-ограничение для setup/upgrade убрано; `installer.php` (Roundcube) остаётся `Require all denied`. Проверено: без сессии setup.php/upgrade.php → 302 (на login.php), installer.php → 403, login.php → 200; с логином админа (curl-сессия) setup.php → 200 (страница «Postfix Admin - Setup», видна форма «Login with setup_password») и main.php → 200; `php -l` чист; БД не менялась. Ранее (18:25) setup/upgrade также перекрывались Apache-правилом `Require ip` — оно снято (заменено гардом в PHP).
- **Порт в логе (30.12.2026 18:43 MSK):** в `master.cf` для сервиса `smtp inet` (порт 25) добавлена строка `-o syslog_name=postfix/smtp25` (бэкап `/root/master.cf.bak-20261230`, 600); `postfix check` + `postfix reload`. Теперь в maillog порт виден по префиксу: `postfix/smtp25/smtpd[...]` (25), `postfix/submission/smtpd[...]` (587), `postfix/submissions/smtpd[...]` (465). Fail2ban не сломался: в filter.d/postfix.conf `_daemon = postfix\b([^\[\s]+)?` — подходит любое `postfix/...`; проверено `fail2ban-regex` (82 matched) и реальным reject-ом: `[postfix] Ignore 83.242.170.138 by ip` — джейл увидел строку. Ansible master.cf не управляет — правка только на сервере.
- **Хост (сделано 30.12.2026 ~18:15 MSK):** на хосте `chmod 700 /home/jail` (владелец root:wheel; внутри old/openterminal/spareparts/web). Проверено: джейл spareparts по ребуту с хоста поднялся штатно (все сервисы, ipfw с правилом 150, fail2ban без лишнего правила, права и ignoreip на месте), openterminal работает (свой rootfs-датасет, пути /home/jail внутри нет). Откат при нужде: `chmod 755 /home/jail`.

### 8.3. TODO: проверка Bayes (решение 30.12.2026)

**Решение владельца:** пока ничего не трогаем — ждём, пока наберётся достаточно писем (автообучение Bayes само), потом проверить.

- Состояние на 30.12.2026 13:39 MSK: `use_bayes=1`, `bayes_auto_learn=1` (дефолты SA, в `local.cf` не переопределены); права после `-u spamd` исправны (ошибок `bayes ... Permission denied` в логе нет). База Bayes пуста: в `/var/spool/spamd/.spamassassin/` только `user_prefs` (1912 Б) и два zero-byte dnsblock-файла; файлов `bayes_toks` / `bayes_seen` нет.
- Автообучение стартует не раньше, чем накопится `bayes_min_spam_num=200` и `bayes_min_ham_num=200` при уверенных вердиктах (`bayes_auto_learn_threshold_spam`=12.0, `..._nonspam`=0.1). До этого `BAYES_*` не применяются (`autolearn=no` в `spamd: result`).
- **Как проверить потом:**
  1. Появились ли файлы базы: `ls -la /var/spool/spamd/.spamassassin/` (должны быть `bayes_toks`, `bayes_seen`).
  2. Статистика обучения (от root, БД принадлежит spamd): `sa-learn --dump magic` (с `--dbpath /var/spool/spamd/.spamassassin`, если без HOME): смотреть `nspam` / `nham` и `non-spam since expiry`/`spam since expiry` — понять, идёт ли обучение и сколько набралось (цель 200+200 для включения классификатора).
  3. В `spamd: result:` должна появляться `autolearn=ham/spam` (а не только `no`); в `X-Spam-Status` — правила `BAYES_00`/`BAYES_50`/`BAYES_99`.
  4. `grep -i bayes /var/log/maillog` — нет ли ошибок/`Permission denied`/`locker` (если есть — проверить права `/var/spool/spamd/.spamassassin` и то, что милтер стартует с `-u spamd`).
- **Если сами не наберётся:** (а) `bayes_auto_learn 0` в `local.cf` (чтобы не писались попытки в лог) или (б) обучить вручную `sa-learn --ham/--spam` по папкам Maildir (например, INBOX vs Junk) с `--dbpath /var/spool/spamd/.spamassassin` от `spamd` (запись — только с разрешения владельца).
- **Отдельная тема (не Bayes):** пер-ящиковые настройки SA (сейчас все ящики под одним профилем `spamd`) — `user_scores_dsn` в PostgreSQL (БД `postfix`), делать только по запросу.

## 9. Пароли и доступы (конфигурация почты)

- PostgreSQL: роль/БД `postfix`, пароль `<REDACTED>`; роль/БД `roundcube`, пароль `<REDACTED>`.
- PostfixAdmin setup_password: `<REDACTED>` (хеш в config.local.php).
- Админы: `ighor@ighor.ru` / `<REDACTED>`; `i@ttm-c.ru` / `<REDACTED>` (суперадмины).
- vmail: uid/gid 5000, каталог /var/vmail.
- Сертификат: /usr/local/etc/ssl/spareparts/{fullchain,privkey}.pem (acme.sh, /root/.acme.sh).
- URL: https://spareparts.furgon-center.ru/postfixadmin/ , https://spareparts.furgon-center.ru/roundcube/ .

## 10. Как добавить новый почтовый домен (после настройки)

1. В PostfixAdmin (https://spareparts.furgon-center.ru/postfixadmin/) — добавить домен, ящики, алиасы. (MX домена должен указывать на `spareparts.furgon-center.ru`.)
2. DKIM (на джейле, под root):
   ```
   mkdir -p /usr/local/etc/opendkim/keys/<domain>
   /usr/local/sbin/opendkim-genkey -b 2048 -h sha256 -r -s default \
       -d <domain> -D /usr/local/etc/opendkim/keys/<domain>
   chown -R postfix:postfix /usr/local/etc/opendkim
   # KeyTable:
   echo "default._domainkey.<domain> <domain>:default:/usr/local/etc/opendkim/keys/<domain>/default.private" >> /usr/local/etc/opendkim/KeyTable
   # SigningTable:
   echo "*@<domain> default._domainkey.<domain>" >> /usr/local/etc/opendkim/SigningTable
   service milter-opendkim reload
   ```
3. DNS зоны домена: MX → `spareparts.furgon-center.ru`; TXT `default._domainkey` — из `keys/<domain>/default.txt`; SPF (`v=spf1 ip4:83.242.170.132 ~all` или шире); DMARC (`_dmarc`).
4. PTR: **уже настроен** — 83.242.170.132 → spareparts.furgon-center.ru (проверено `host 83.242.170.132`; у .130/.131 тоже есть).

## 11. ttm-part.ru (первый боевой домен) — 30.12.2026

- В PostfixAdmin добавлен домен `ttm-part.ru` (limits aliases=0, mailboxes=0 = без лимита), ящик **`info@ttm-part.ru`** (пароль `<REDACTED>`); при создании домена PostfixAdmin создал 4 ролевых алиаса (`abuse@`, `hostmaster@`, `postmaster@`, `webmaster@`) — все переведены на `info@ttm-part.ru`.
- DKIM: ключ `/usr/local/etc/opendkim/keys/ttm-part.ru/default.private`, KeyTable/SigningTable (selector default), opendkim перезагружен; `opendkim-testkey` → key OK; DKIM-подпись проверена (`Mail::DKIM::Verifier` → pass); исходящее через :587 (AUTH STARTTLS) подписано, входящее :25 доставляется.
- DNS (named на freebsd): MX `10 spareparts.furgon-center.ru` (старый `300 mail.furgon-center.ru` убран), `default._domainkey` TXT (ключ из default.txt, разбит на 2 строки в кавычках), `_dmarc` TXT `v=DMARC1; p=none; rua=mailto:...`; SPF уже включал 83.242.170.128/27 — не менялся.
- Настройки панели: `php.ini` = php.ini-production (display_errors=Off, log_errors=On, error_log=/var/log/php_errors.log, date.timezone=Europe/Moscow); в config.local.php: admin_email=ighor@ighor.ru, footer_text/footer_link.
- Веб: Roundcube перенесён в корень (`DocumentRoot /usr/local/www/roundcube/public_html`), `/postfixadmin` — алиас; Roundcube 1.7 требует DocumentRoot на public_html.
- Firewall/fail2ban: ipfw только в vnet `spareparts` (`firewall_enable=YES` + `/usr/local/etc/ipfw.rules`: вх. 22,25,587,465,80,443,143,993,110,995; исх. DNS/NTP/TCP; остальное deny); host и `web` vnet — ipfw выключен (`/etc/sysctl.conf`, `/home/jail/web/etc/sysctl.conf`); на хосте `ipfw_load="YES"` в `/boot/loader.conf`; fail2ban 1.1.1 (7 джейлов: sshd, postfix, dovecot, apache-auth, apache-badbots, apache-botsearch, roundcube-auth; banaction=bsd-ipfw).

### Домены на сервере (30.12.2026, все сделаны одинаково)

| Домен | Ящик | Пароль | DKIM |
|---|---|---|---|
| ttm-part.ru | info@ttm-part.ru | `<REDACTED>` | pass |
| gruzovik-part.ru | info@gruzovik-part.ru | `<REDACTED>` | pass |
| kz77.ru | info@kz77.ru | `<REDACTED>` | pass |
| stoopt.ru | info@stoopt.ru | `<REDACTED>` | pass |

Для каждого: домен в PostfixAdmin (aliases=0, mailboxes=0 — без лимита), ящик info@, ролевые алиасы abuse@/hostmaster@/postmaster@/webmaster@ → info@, DKIM-ключ (selector default, 2048) в KeyTable/SigningTable, DNS: MX 10 spareparts.furgon-center.ru, TXT default._domainkey (ключ из default.txt, разбит на 2 кавычки), TXT _dmarc `v=DMARC1; p=none; rua=mailto:info@<домен>`, SPF не менялся (уже включал 83.242.170.128/27). Проверено: opendkim-testkey key OK, вх. :25 и исх. :587 (AUTH) доставляются, DKIM=pass.

### TLS-сертификат (один на все сервисы)

- Файлы: `/usr/local/etc/ssl/spareparts/{fullchain,privkey}.pem` (Let's Encrypt ECC, домен spareparts.furgon-center.ru). Используется одинаково: Apache (SSLCertificateFile/KeyFile), Postfix (smtpd_tls_cert_file/key_file), Dovecot (ssl_cert/ssl_key).
- acme.sh: `--reloadcmd "service apache24 reload; service postfix reload; service dovecot reload"` (чтобы при продлении перечитали все три).
- Автопродление: root crontab `17 4 * * * /usr/local/sbin/acme.sh --cron --home /root/.acme.sh > /dev/null 2>&1`; следующий renewal ~ 2027-02-27 (ARI).
