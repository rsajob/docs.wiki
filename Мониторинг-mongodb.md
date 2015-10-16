На русском [тут](http://funix.ru/bazy-dannyx/mongodb-nastrojka-upravlenie-i-ispolzovanie-servisa-bekap-dannyx.html)

Посмотреть процесс
```
ps auxww | grep mongod | grep -v grep
```

```
/etc/init.d/mongod stop
/etc/init.d/mongod start

```
### Если не стартует 

Если нужно убить процесс mongod. Посмотреть кто слушает порты :
```
> netstat -tulpen | grep 017 # 017 for both port 27017 and 28017
tcp        0      0 127.0.0.1:27017             0.0.0.0:*                   LISTEN      495        146930     31562/mongod
> kill 31562
```

Лог лежит тут
```
/var/log/mongodb/mongod.log
```

Мониторинг командами:
```
mongostat
mongotop
```

```
mongo
> db.serverStatus()
```
