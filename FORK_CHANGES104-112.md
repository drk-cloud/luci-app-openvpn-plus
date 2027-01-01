# Изменения форка luci-app-openvpn-plus (v1.1.0-r4 .. актуальная сборка)

## Реализованные изменения

| Раздел | Что сделано | Где (файлы) |
| :--- | :--- | :--- |
| **Сборка CI/CD** | Перевод на быструю (~15–20 сек) прямую сборку OpenWrt 25.12 `.apk` (`APKv3`, `arch:noarch`) через `alpine:edge` `apk mkpkg` без скачивания 250 МБ SDK. Автоверсия `1.1.0-r<run_number>`, бейдж в LuCI, прямой `.apk` в артефактах. | `.github/workflows/build.yml` |
| **Шаблон сервера** | Снижен `max-clients` с `4096` до `512` в шаблоне, чтобы OpenVPN 2.7 не выдавал предупреждения про `nofile` limit. | `server.default.conf` |
| **Внешний импорт** | Отдельная кнопка верхнего уровня **`Import external profiles`** рядом с *Wizard* (штатные *Wizard* и *Add Client Instance* для родных профилей не задеты). | `openvpn.js`, `openvpn-wizard.js` |
| **Парсер сторонних профилей** | Импорт `.ovpn` / `.conf` (серверы и клиенты, pfSense и др.): извлечение `<ca>/<cert>/<key>/<tls-crypt-v2>/<dh>`, очистка FreeBSD/resolv-conf строк, разбор `lport` и протокола 3-м аргументом `remote`, выделение `tun50+`. | `openvpn.js`, `openvpn-wizard.js` |
| **Имена и ID инстансов** | Поле имени профиля (с автозаполнением из имени файла), транслитерация кириллицы, санитизация короткого UCI ID (`[a-z0-9_]`, до 12 символов, защита от коллизий). Поправлены `Imported Server`, бейджи, кнопка сохранения. | `openvpn-wizard.js`, `openvpn.js`, `luci-app-openvpn-plus` (`ucisortovpn`) |
| **Режимы Firewall при импорте** | Выбор режима: *Auto S2S (no NAT)*, *Auto + Masquerade* (`vpn_masq='1'`), *Manual Firewall* (`manual_fw='1'`, скрыт технический суффикс, не ломает ручные зоны при Save, отключена правка `lan.masq`). | `openvpn-wizard.js`, `openvpn.js` |
| **Multi-WAN при импорте сервера** | Автоопция бинда к IP `br-lan` (`local <IP>`) без автосоздания port-forward + автосоздание папки `/etc/openvpn/ccd_<id>` (`mkdirccd`) с заменой пути `client-config-dir`. | `openvpn-wizard.js`, `openvpn.js`, `luci-app-openvpn-plus` |
| **Изолированные папки серверов** | Новые серверы из Wizard / *Add Server* хранят всё в `/etc/openvpn/<id>/keys/` (`0700`) и `/etc/openvpn/<id>/ccd/` (`0755`) через `mkdirserver`. Поддержка `keymeta` и `keygen` + совместимость со старыми серверами в `/etc/openvpn/keys/`. | `luci-app-openvpn-plus`, `openvpn-keygen.js`, `openvpn.js` |
| **Коллизии подсетей и `tun`** | `getNextInstanceNumber` и `getServerSubnetFromInstNum` проверяют реально занятые `tun0..49` и подсети `10.X.0.0` (кастомные имена без цифр больше не пересекаются на `tun0` / `10.8.0.0`). Статус пишется в `openvpn.<id>.status`. | `openvpn.js`, `openvpn-status.js` |
| **Срок действия сертификатов** | Выбор срока **`1 / 2 / 3 / 5 / 10` лет** (по умолчанию **10 лет** для CA/сервера и **5 лет** для клиентов) в Wizard, KeyGen и модалке выпуска клиента вместо жёстких 100 лет. | `openvpn-wizard.js`, `openvpn-keygen.js`, `openvpn.js` |
| **Реестр клиентов и повторный экспорт** | Полное сохранение ключей клиента (`.crt`, `.key`, `.tls2.key`) в `clients/` + реестр `clients.json` (даты выдачи и истечения, защита от дубликатов). Мгновенный повторный экспорт `.ovpn` / QR со старыми ключами + фикс пропадавшего `<ca>` при первом экспорте. | `openvpn.js`, `openvpn-keygen.js` |
| **Initial Clients в Wizard** | Необязательный блок добавления начальных клиентов прямо в шаге 2 Wizard (*For Phones & Laptops*) с обязательным паролем и сроком действия. | `openvpn-wizard.js`, `openvpn-keygen.js` |
| **MFA (Сертификат + Пароль)** | Обязательный пароль при создании клиента, хранение солёных SHA-256 хешей в `users.db` (`0600`), серверная проверка `authverify` (`via-file`) + `auth-gen-token 43200`, автодобавление `auth-user-pass` в `.ovpn`. Смена пароля в LuCI без перевыпуска `.ovpn` + кнопка *Enable MFA*. | `luci-app-openvpn-plus`, `openvpn.js` |
| **Карточка сервера (`Issued Clients`)** | Блок с таблицей выданных клиентов (`CN`, `Issued`, `Expires`, `Password`, `CCD`), кнопками `Password`, `CCD`, `Export / QR`, `Delete` и **`Issue New / Export Client`**. | `openvpn.js` |
| **Редактор CCD** | Команда `listccd` и доступ к `/etc/openvpn/*/ccd/*` и `/etc/openvpn/ccd_*/*`. Кнопка `CCD` для каждого клиента RA + блок *Client Overrides (CCD)* для S2S и импортированных серверов (`s2s_ola` и др.). | `luci-app-openvpn-plus`, `openvpn.js` |
| **Маршрутизация и Firewall (`fw4`)** | Фикс **Split Tunnel** в Wizard (автоматически пушит `route <LAN> <MASK>` и убирает Quad9 DNS); авто-forwarding `vpn_zone_<id> -> wan` для **Full Tunnel**; при `local <br-lan>` не создаётся лишнее правило `WAN Input` и показываются реальные Port Forwards. | `openvpn.js` |
| **Flood Guard и оформление UI** | Тумблер **`Flood Guard`** в шапке сервера (для `tls-crypt-v2`). Цветные заголовки и полосы карточек (`Server` / `Client` / `Disabled` / `Error`), цветные бейджи `Type` в Status. | `openvpn.js`, `openvpn-status.js` |
| **Исправления Status** | Сквозная нумерация `#1, #2, ...`, 24-часовая дата `DD.MM.YYYY, HH:MM:SS`, отображение реального `local` IP привязки в *Local IP / Port*, отключение сброса кэша по часам браузера. | `openvpn-status.js` |

## Отложено / откачено

| Пункт | Статус | Причина |
| :--- | :--- | :--- |
| **Кнопка `Disconnect` в Status** | Откачено (`78d2c27`) | Штатный пакет `openvpn-openssl` в OpenWrt собран с `--disable-management` (бинарник не поддерживает `management`). |
| **Автосоздание Port Forward при `local <br-lan>`** | Отложено | Пробросы с `wan` и `wan2` на `br-lan` настраиваются вручную в *Firewall -> Port Forwards*. |
| **Единый общий CA на все серверы** | Не делалось | Оставлен отдельный CA на каждый сервер для строгой изоляции туннелей (RA и S2S). |
| **Отзыв сертификатов через CRL (`crl-verify`)** | Пока не делалось | Блокировка доступа выполняется сменой/удалением пароля клиента в таблице *Issued Clients* (для мгновенного отзыва уже подключённой сессии до истечения 12-часового `auth-token` при желании можно добавить CRL). |