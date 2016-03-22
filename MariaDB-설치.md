#MariaDB 설치

###1. 레파지토리 등록
```
[root@MCNServer ~]# vi /etc/yum.repos.d/MariaDB.repo

# 다음을 입력 후 저장
[mariadb]
name = MariaDB
baseurl = http://yum.mariadb.org/10.0/centos6-amd64
gpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck=1
```

###2. YUM 을 이용해 설치
```
[root@MCNServer ~]# yum install MariaDB-server MariaDB-client
```


###3. 실행
```
[root@MCNServer ~]# service mysql start
```

###4. ROOT 계정 접속 및 설정


```
[root@MCNServer ~]# mysql -uroot -p
Enter password: [입력없이 리턴]
```

```
MariaDB [(none)]> SET PASSWORD FOR 'root'@'localhost' = PASSWORD('SetPassWord'); 
#SetPassWord에 원하는 비밀번호 입력
```



