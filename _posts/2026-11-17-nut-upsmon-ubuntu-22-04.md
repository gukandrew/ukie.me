---
layout: post
title: "NUT/upsmon налаштування з нуля на Ubuntu 22.04"
date: 2026-11-17 17:50:04 +0200
tags: nut ups upsmon ubuntu linux server
---

Якщо до сервера підключений один локальний ДБЖ через USB-послідовний адаптер, NUT можна налаштувати так, щоб сервер вимикався, коли живлення не повертається протягом **300 секунд**. Я покажу конфігурацію для Ubuntu 22.04 і поясню, як `upssched` запускає таймер за подією `ONBATT` та скасовує його за `ONLINE`. Це окрема логіка від штатного вимкнення при низькому заряді.

### 1. Встановіть NUT і перевірте порт адаптера

```sh
sudo apt update
sudo apt install nut
ls -l /dev/ttyUSB0
ls -l /dev/serial/by-id/
```

Після встановлення подивіться, як система бачить адаптер. Якщо є стабільне посилання в `/dev/serial/by-id/`, я раджу використовувати його замість `/dev/ttyUSB0`: номер `ttyUSB` може змінитися після перезавантаження. Якщо драйвер не має доступу до порту, перевірте власника й групу пристрою. Не варто відкривати доступ для всіх через `chmod 666`.

### 2. Укажіть режим роботи

Спершу вкажемо режим роботи у `/etc/nut/nut.conf`:

```conf
MODE=standalone
```

У режимі `standalone` на цьому комп'ютері запускаються драйвер ДБЖ, сервер NUT і локальний монітор. Для одного сервера це саме той режим, який нам потрібен.

### 3. Налаштуйте драйвер ДБЖ

Тепер налаштуємо драйвер у `/etc/nut/ups.conf`. Залиште одну активну секцію для свого ДБЖ:

```conf
[myups]
    driver = nutdrv_qx
#    port = /dev/ttyUSB0
    port = /dev/serial/by-id/usb-1a86_USB_Serial-if00-port0
    desc = "CH340-based UPS"
    pollinterval = 2
    default.battery.voltage.low = 10.5
    default.battery.voltage.high = 13.5
    default.battery.voltage.nominal = 12
    override.battery.packs = 6
```

У прикладі ДБЖ має ім'я `myups`, використовується драйвер `nutdrv_qx`, а порт заданий стабільним шляхом із `/dev/serial/by-id/`. Якщо вирішили використовувати `/dev/ttyUSB0`, вкажіть цей шлях у `port` замість шляху з прикладу.

### 4. Створіть облікові дані NUT

Для монітора NUT створимо окремого користувача у `/etc/nut/upsd.users`:

```conf
[monmaster]
    password = CHANGEME_PASSWORD
    upsmon master
```

Замість тексту-заповнювача придумайте унікальний пароль і використайте його також у наступному кроці. Це пароль NUT, а не системного користувача Linux.

### 5. Обмежте сервер NUT локальним доступом

Якщо цей ДБЖ не потрібно моніторити з інших комп'ютерів, обмежимо доступ локальними адресами у `/etc/nut/upsd.conf`:

```conf
LISTEN 127.0.0.1 3493
LISTEN ::1 3493
```

Замініть наявні активні директиви `LISTEN`, а не додавайте дублікати. Порт `3493` не варто відкривати в мережу, якщо для цього немає окремої потреби й налаштованого доступу.

### 6. Налаштуйте `upsmon`

Далі налаштуємо монітор у `/etc/nut/upsmon.conf`. Тут має бути **один** активний рядок `MONITOR` для нашого ДБЖ:

```conf
MONITOR myups@localhost 1 monmaster CHANGEME_PASSWORD master

MINSUPPLIES 1
SHUTDOWNCMD "/sbin/shutdown -h +0"
POLLFREQ 5
POLLFREQALERT 5
HOSTSYNC 15
DEADTIME 15
POWERDOWNFLAG /etc/killpower
FINALDELAY 5

NOTIFYCMD /usr/sbin/upssched
NOTIFYFLAG ONBATT SYSLOG+EXEC
NOTIFYFLAG ONLINE SYSLOG+EXEC
NOTIFYFLAG LOWBATT SYSLOG
NOTIFYFLAG FSD SYSLOG
```

У рядку `MONITOR` замініть `CHANGEME_PASSWORD` на пароль, який щойно вказали в `upsd.users`. Не залишайте текст-заповнювач у файлі.

Тут легко переплутати кілька різних затримок. `DEADTIME 15` визначає, коли NUT вважатиме зв'язок із ДБЖ втраченим; це не час роботи від батареї. `HOSTSYNC 15` — очікування інших моніторів, а `FINALDELAY 5` — пауза перед запуском `SHUTDOWNCMD`. Наш таймер на 300 секунд задається окремо — у `upssched`.

### 7. Додайте таймер у `upssched`

Ось тут і налаштуємо таймер. У `/etc/nut/upssched.conf` додайте:

```conf
CMDSCRIPT /bin/upssched-cmd
PIPEFN /run/nut/upssched.pipe
LOCKFN /run/nut/upssched.lock

AT ONBATT myups@localhost START-TIMER shutdown 300
AT ONLINE myups@localhost CANCEL-TIMER shutdown
```

У цій системі `/run/nut` належить `root:nut` і доступний групі `nut`, тому монітор NUT може створювати там потрібні файли. `PIPEFN` і `LOCKFN` потрібні самому `upssched`; розміщуйте їх у захищеному каталозі, де сторонні користувачі не можуть створювати файли.

### 8. Додайте дію таймера

Тепер додамо команду, яку виконає таймер. У `/bin/upssched-cmd` залиште інші потрібні вам дії, але додайте гілку `shutdown` усередині `case $1 in`:

```sh
#!/bin/sh

case "$1" in
    shutdown)
        logger -t upssched-cmd "UPS on battery for 300 seconds; requesting shutdown"
        /sbin/upsmon -c fsd
        ;;
    *)
        logger -t upssched-cmd "Unrecognized command: $1"
        ;;
esac
```

Задайте права:

```sh
sudo chown root:root /bin/upssched-cmd
sudo chmod 755 /bin/upssched-cmd
```

Коли таймер спрацює, `upsmon -c fsd` повідомить NUT про примусове вимкнення. Після цього `upsmon` виконає налаштовану команду вимкнення. Саме цю команду зазвичай і викликають зі скрипту `CMDSCRIPT`.

### 9. Захистіть файли й запустіть служби

Перед запуском перевіримо, що група `nut` існує:

```sh
getent group nut
```

Файли з паролями мають бути доступні лише `root` і групі `nut`:

```sh
sudo chown root:nut /etc/nut/upsd.users /etc/nut/upsmon.conf
sudo chmod 640 /etc/nut/upsd.users /etc/nut/upsmon.conf
```

Тепер перезапустимо служби й подивимося, чи вони запустилися без помилок:

```sh
sudo systemctl restart nut-driver nut-server nut-monitor
sudo systemctl status nut-driver nut-server nut-monitor --no-pager -l
```

Якщо служби працюють, перевірте дані ДБЖ і статус монітора:

```sh
upsc myups@localhost
sudo journalctl -u nut-driver -u nut-server -u nut-monitor --since "5 minutes ago" --no-pager
```

Коли є мережеве живлення, у `ups.status` зазвичай буде `OL`. Якщо від'єднати вхідне живлення ДБЖ, очікується `OB`.

### 10. Перевірте таймер без ризику раптового вимкнення

Залишилось перевірити таймер. Поки сервер працює від мережі, відкрийте журнал:

```sh
sudo journalctl -fu nut-monitor
```

Під час запланованого тесту від'єднайте **вхідне живлення ДБЖ від мережі**, але не сервер чи диск від виходів самого ДБЖ. Переконайтеся, що NUT побачив `OB`. Якщо повернути живлення до завершення 300 секунд, таймер має скасуватися. Щоб перевірити повне спрацювання, доведеться дозволити серверу вимкнутися, тож робіть це лише тоді, коли можна безпечно перервати його роботу й усі дані збережені. Не запускайте `upsmon -c fsd` вручну для тесту — ця команда одразу ініціює вимкнення.

Після наступного запуску можна переглянути журнал попереднього завантаження:

```sh
sudo journalctl -b -1 --no-pager | grep -Ei 'upsmon|upssched-cmd|on battery|line power|300 seconds|forced shutdown|shutdown'
```

У журналі шукайте повідомлення скрипту про 300 секунд роботи від батареї та записи `upsmon` про початок вимкнення.

Якщо вам потрібна детальнішa діагностика за останні дні — не лише останній запуск — перевірте журнал в межах п'яти днів:

```sh
sudo journalctl -b -1 --no-pager --since "5 days ago" | grep -Ei 'upsmon|upssched-cmd|on battery|line power|300 seconds|forced shutdown|shutdown|uas'
```

Цей фільтр ловить записи про NUT-монітор, таймер, події батареї й вимкнення, а також USB-помилки (`uas` — це драйвер USB Attached SCSI). Якщо вибуватимуть USB-помилки, це означає проблему з комунікацією адаптера або кабелем.

Ця конфігурація керує реакцією на зникнення живлення, але не виправляє I/O-помилки USB-диска. Їх потрібно діагностувати окремо.
