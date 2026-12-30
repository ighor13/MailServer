# MailServer — почтовый сервер spareparts.furgon-center.ru

Стек почтового сервера, собранный **из портов FreeBSD** внутри джейла `spareparts`
(FreeBSD 14.3, vnet, ipfw, PostgreSQL 19). Управление — Ansible из соседнего джейла.

## Стек

| Компонент | Версия | Роль |
|---|---|---|
| PostgreSQL | 19.0 | база: PostfixAdmin + Roundcube |
| Postfix | 3.11.8 (PGSQL) | MTA: virtual mailbox domains, SASL через Dovecot, TLS, milters |
| Dovecot | 2.3.21.1 (PGSQL) | IMAP/POP3, LMTP-доставка, SASL-сокет для Postfix |
| PostfixAdmin | 3.3.15 | веб-панель домены/ящики/алиасы (`/postfixadmin/`) |
| Roundcube | 1.7.7 | вебмейл в корне `/` |
| SpamAssassin | 4.0.3 + spamass-milter 0.4.0 | антиспам (milter) |
| OpenDKIM | 2.10.3 | DKIM-подпись (milter) |
| Apache | 2.4.72 (mpm_worker) + PHP 8.5.14 ZTS + mod_php85 | веб |
| Let's Encrypt | acme.sh 3.1.8 | TLS-сертификат (Apache/Postfix/Dovecot) |
| fail2ban | 1.1.1 (banaction `bsd-ipfw`) | 7 джейлов: sshd, postfix, dovecot, apache-auth, apache-badbots, apache-botsearch, roundcube-auth |
| ipfw | — | только в vnet spareparts; баны — `deny ip from table(1) to any` |

## Порты

- **25** — MX (приём входящей почты, STARTTLS)
- **587** — submission (STARTTLS + AUTH), **465** — submissions (implicit TLS + AUTH)
- **143/993** — IMAP/IMAPS, **110/995** — POP3/POP3S
- **80/443** — ACME + редирект на HTTPS / Roundcube + PostfixAdmin
- локально: **5432** (PostgreSQL), **783** (spamd)

## Структура репозитория

```
ansible/            — плейбуки и шаблоны (Ansible core, target — джейл spareparts)
  ansible.cfg
  inventory.ini
  playbooks/
    10-postgres.yml       # PostgreSQL 19 + БД postfix/roundcube
    20-apache-php.yml     # Apache (mpm_worker), PHP 8.5 ZTS, mod_php85, расширения
    30-postfix.yml        # Postfix (PGSQL, SASL, milters, submission/submissions)
    40-dovecot.yml        # Dovecot (SQL passdb/userdb, LMTP, SASL сокет, TLS)
    50-postfixadmin.yml   # PostfixAdmin 3.3.15
    60-roundcube.yml      # Roundcube 1.7.7
    70-spamassassin.yml   # SpamAssassin + spamass-milter
    80-opendkim.yml       # OpenDKIM
    90-fail2ban.yml       # fail2ban (7 джейлов)
    91-ipfw.yml           # ipfw для vnet-джейла
  templates/fail2ban/jail.local.j2
docs/
  HANDOFF.md    — полный журнал работ: решения, грабли, состояние (пароли вырезаны)
  MEMO.md       — памятка для пользователя панели (без паролей)
  postfixadmin.png — скриншот панели
```

## Требования к хосту

- FreeBSD 14.3 с установленным `/usr/src` (корень джейла ставится `make installworld` + `make distribution`)
- ZFS-датасет под джейл (в примере — quota 250G, refquota 200G)
- vnet-джейл + `epair` в `bridge0`
- на хосте: `allow.sysvipc = 1` в `jail.conf` (нужно PostgreSQL), `kldload ipfw` (ipfw в vnet-джейле)
- в джейле:
  - `/usr/ports` (main; `ALLOW_UNSUPPORTED_SYSTEM=yes` — порты main требуют новее 14.3)
  - `/etc/make.conf`: `WRKDIRPREFIX=/var/obj`, `DEFAULT_VERSIONS+=pgsql=19`, `MAKE_JOBS_NUMBER`
  - `ports-mgmt/pkg`, `lang/python312` (для Ansible-модулей)

## Развёртывание (Ansible)

```
cd ansible
ansible -i inventory.ini spareparts -m ping
ansible-playbook -i inventory.ini playbooks/10-postgres.yml
...
ansible-playbook -i inventory.ini playbooks/91-ipfw.yml
```

`inventory.ini` — адрес джейла (поправьте под себя), `ansible.cfg` — путь к приватному
SSH-ключу (`~/.ssh/id_ed25519_spareparts`).

## Пароли и секреты

**В репозитории секретов нет.** В документации все пароли заменены на `<REDACTED>`,
путь к SSH-ключу — на `<SSH_KEY_PATH>`. При развёртывании задайте свои:
- PostgreSQL: роли `postfix` и `roundcube` (используются в `postfix/pgsql/*.cf`, `dovecot-sql.conf.ext`, `config.local.php`, `roundcube/config/config.inc.php`);
- PostfixAdmin `setup_password` (bcrypt-хеш в `config.local.php`), суперадмины;
- пароли ящиков — задаются в панели.

## Особенности реализации (коротко)

- Доставка: Postfix `virtual_mailbox_domains` (pgsql-карты) → `virtual_transport = lmtp:unix:private/dovecot-lmtp` → Maildir `/var/vmail/<domain>/<local>/Maildir` (uid/gid 5000).
- SASL: Postfix → Dovecot (`smtpd_sasl_type=dovecot`, `smtpd_sasl_path=private/auth`).
- Milters: `smtpd_milters = unix:/var/run/spamass-milter.sock local:/var/run/opendkim/opendkim.sock` (сначала SA, потом DKIM).
- spamass-milter запускается с `--max-size=10485760 -u spamd`: крупные письма (>512 КБ по умолчанию) тоже сканируются, а prefs/bayes пишутся в `/var/spool/spamd/.spamassassin` (а не в недоступный `/root`).
- 25-й порт в логах виден как `postfix/smtp25/smtpd` (`-o syslog_name=postfix/smtp25` в master.cf), 587 — `postfix/submission/smtpd`, 465 — `postfix/submissions/smtpd`.
- fail2ban: `ignoreip` включает localhost, подсеть сервера и свои IP; бан = IP в `ipfw table(1)` → правило `150 deny ip from "table(1)" to any` (все порты, включая уже установленные сессии).
- PostfixAdmin `setup.php` и `upgrade.php` требуют авторизации админа (guard `authentication_has_role('admin')`), `installer.php` Roundcube закрыт в vhost.
- TLS: один Let's Encrypt-сертификат на Apache/Postfix/Dovecot, автопродление acme.sh по cron.

Подробности, грабли и история изменений — в [`docs/HANDOFF.md`](docs/HANDOFF.md).
