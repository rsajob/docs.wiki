###Стастьи на хабре
* [Общий обзор стандартных средств наблюдений за системой](http://habrahabr.ru/post/49204/)
* [Скрипт для быстрой оценки состояния Linux систем](http://habrahabr.ru/company/ua-hosting/blog/273723/)


Скрипт сбора информации о истеме
```bash
wget http://percona.com/get/pt-summary
bash ./pt-summary > myInfo.txt
```

Версия OS
```
# Версия релиза OS
cat /etc/redhat-release
# Версия ядра
uname -r
```

Информация о процессоре
```bash
cat /proc/cpuinfo
```
Состояние оперативной памяти
```bash
# -m показывать в Mb
free -m
```
По трактовке комманды free [тут](http://markelov.blogspot.com/2009/01/binfree.html)

Сколько места на дисках
```bash
# -h - вывод в человеко читаемом виде
df -h
```

Состояние дисков и загрузки процессора
```bash
iostat -x 5
mpstat
```

Текущее состояние OS (сколько времяни запущена, сколько юзеров залогинено)
```
uptime
```

Мониторинг процессоров, памяти и процессов - утилита `top`
```bash
top
```

Есть улучшенная утилита `htop`
```bash
# устанавливаем htop
yum install htop
# делаем алиас для запуска htop с обновлением раз в 3 сек
alias htop='htop -d 3' 
# Запуск (для выхода q)
htop
```

Вывести процессы nginx
```bash
ps ax -o pid,ppid,user,%cpu,vsz,wchan,command | egrep '(nginx|PID)'
ps aux | grep yum
```

Убиваем процеес по PID:
```bash
kill PID
# или если не убивается то 
kill -9 PID
```
Просмотр сети
```bash
/usr/sbin/tcpdump -n -s 2048 -w - port 80 | strings | egrep -i "^(get|host)"
```

Статья по инструментам монитоинга [тут](http://h30565.www3.hp.com/t5/Feature-Articles/16-Linux-Server-Monitoring-Commands-You-Really-Need-To-Know/ba-p/1936)

Ребут основных процессов
```bash
/etc/init.d/nginx restart
/etc/init.d/php-fpm restart
/etc/init.d/mysqld restart
```

```bash
# Перезапуск всех интерфейсов (или):
service network restart 
/etc/init.d/network restart

# Проверка конфигурации интерфейса:
ifconfig 
# или 
ip a
```

Перезапуск системы
```bash
# Выключение/перезагрузка (the -h option halts the machine, and the -r option reboots)
/sbin/shutdown -h now
/sbin/shutdown -r now
```

Следить за логами
```
tail -f /var/log/php-fpm/error.log
```