## Проверка прослушиваемых портов

sudo lsof -i -P -n | grep LISTEN

## Подключение по rdp к windows

1. Включить в настройках системы удаленные подключения
2. xfreerdp /u:Admin /p:Admin123# /size:1150x900 /v:<IP> /sec:rdp /cert-ignore
3. Папка: sudo xfreerdp /u:Admin /p:PW /drive:sharedddd,/home/owlengineer/share /size:1150x900 /v:192.168.1.10 /sec:rdp /cert-ignore