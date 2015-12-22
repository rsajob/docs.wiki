##Установка Oracle Java через RPM

Можно почитать [тут](http://tecadmin.net/install-java-8-on-centos-rhel-and-fedora/)

###Устанока JDK8
```
mkdir /tmp/java/
cd /tmp/java/
wget --no-check-certificate --no-cookies --header "Cookie: oraclelicense=accept-securebackup-cookie" http://download.oracle.com/otn-pub/java/jdk/8u65-b17/jdk-8u65-linux-x64.rpm
rpm -ivh jdk-8u65-linux-x64.rpm
```

###Установка JDK7
```
mkdir /tmp/java/
cd /tmp/java/
curl -v -j -k -L -H "Cookie: oraclelicense=accept-securebackup-cookie" http://download.oracle.com/otn-pub/java/jdk/7u79-b15/jdk-7u79-linux-x64.rpm > jdk-7u79-linux-x64.rpm
rpm -ivh jdk-7u79-linux-x64.rpm
```

###Настройка альтернатив
```
alternatives --install /usr/bin/java7 java7 /usr/java/jdk1.7.0_79/bin/java 1
alternatives --config java7
java7 -version
```

Про alternatives на русском можно почитать [тут](http://centos.name/?page/howto/sun-java)

#### Узнать где установлена java 
```
which java
$(dirname $(dirname $(readlink -f $(which java))))
```
