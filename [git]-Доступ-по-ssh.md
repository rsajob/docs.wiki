Для того чтобы git работал по ssh с удалённым репозиторием нужно 
сгенерировать ключи и добавить публичный ключ на сервер где хранится удалённый репозиторий.

Для github.com необходимо добавить публичный кюч в свой аккаунт.

По умолчанию папка .ssh находится в домашнем каталоге.
Для Windows 7 

Kаталог пользователя:
```
C:/Users/<username>/
```
Чтобы ssh в Windows нашёл эту папку, должна быть выставлена переменная окружения 
```
HOME=C:/Users/<username>/
```
Сам ssh устанавливается вместе с git, но к нему нужно добавить путь в переменной окружений PATH

##### Генерация ключа:
```
ssh-keygen -C "My key alias"
```
* "My key alias" - тут обычно user@host или email

По умолчанию пара ключей кладутся в 
* ~/.ssh/id_rsa  
* ~/.ssh/id_rsa.pub (*это публичный ключ который надо скопировать в акаунт github.com)

#### Несколько ssh ключей при работе с git.

Например это необходимо если работать с несколькими акаунтами на github.com

Суть в кратце: для ssh можно задать конфиг (файл ~/.ssh/config), в котором можно 
переопределять хосты и назначать для каждого свой ключ. При этом при подключении 
удалённого репозитория необходимо вместо gthub.com указать свой переопределённый 
хост - ssh его схватит, подставит нужный ключ и нужный хост.
Пример:

##### Генерим ключи:
```
ssh-keygen -C "myname@gmail.com" -f ~/.ssh/id_rsa.myname
```

В файле ~/.ssh/config пишем:
```
Host myname.github.com
	HostName github.com
	User git
    IdentityFile ~/.ssh/id_rsa.myname
```
Надо выставить права:
```
chmod 600 ~/.ssh/config
```

Привязываем удалённый репозиторий:
```
git remote add origin ssh://git@myname.github.com:myname/repo.git
```

Или меняем URL существующего:
```
git remote set-url origin git@myname.github.com:myname/repo.git
```

Мега [статья на Хабре](http://habrahabr.ru/post/122445/) про ssh
Также об этом можно почитать [тут](http://www.springloops.com/blog/git-config-for-mutiply-ssh-keys/) и особенно вот [тут](https://www.opennet.ru/base/sec/ssh_pubkey_auth.txt.html)

Ещё полезно знать

Подсказка всем, кто будет редактировать ssh_config и использовать IdentityFile: ssh-agent может (и часто так и поступает) перегружать тот ключ, что указан в ssh_config. Чтобы этого не случилось, используйте IdentitiesOnly. Пару часов однажды убил пытаясь настроить подключение к двум хостам с разными ключами.

#[Подключение по ssh к github.com](https://github.com/SevenPowerX-PHP/StartPHP/blob/master/README.md)
(Подключение по ssh к github.com)[https://github.com/SevenPowerX-PHP/StartPHP/blob/master/README.md]

Уже не раз сталкивался с проблемой: Невозможно клонировать по ssh c github git проект
проверяем порт по default обычно 22

запрос: $ ssh -T git@github.com

ssh: connect to host github.com port 22: Connection timed out

проверяем по 443 порту

$ ssh -T -p 443 git@ssh.github.com

The authenticity of host '[ssh.github.com]:443 ([192.30.253.123]:443)' can't be establishe            d.
RSA key fingerprint is SHA256:nThbg6kXUpJWGl7E1IGOCspRomTxdCARLviKw6E5SY8.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '[ssh.github.com]:443,[192.30.253.123]:443' (RSA) to the list of known hosts.
Hi splaa! You've successfully authenticated, but GitHub does not provide shell access.

если по 443 всё Ок то сылка должна иметь вид

ssh://git@ssh.github.com:443/yourname/reponame.git

пример:
git clone ssh://git@ssh.github.com:443/SevenPowerX-PHP/StartPHP.git