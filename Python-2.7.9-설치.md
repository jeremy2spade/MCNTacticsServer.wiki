#Python 2.7.9 설치
**centos6의 Python 버전은 2.6.x 이다.  
pip를 이용해 Django를 설치하게되면 1.8.x 이상의 버전이 설치되는데 이때에 정상적인 Django 사용을 위해서 Python 2.7.x 이상이여야 한다.**

##설치된 버전확인
```
[root@MCNServer mcn]# python -V
Python 2.6.6
```

##설치 및 시스템 등록
*centos6 의 기본 yum repository 를 이용해서는 Python2.6.x 버전까지만 설치할 수 있다.*  
*SCL 은 모든 버전의 소프트웨어 설치를 위한 Repository를 제공한다.*  

**1. install [SCL(SoftwareCollections)](www.softwarecollections.org) repository.**  
SCL 설치  
```
[root@MCNServer ~]# yum install centos-release-scl
```

**2. install Python 2.7**  
Python2.7 설치  
```
[root@MCNServer ~]# yum install python27
```

**3. Start Python 2.7**  
```
[root@MCNServer ~]# scl enable python27 bash
```

**4. Check Python Version.**  
```
[root@MCNServer ~]# python -V
Python 2.7.8
```

##SCL 환경변수 등록
*위 과정을 마쳤다 하더라도 재접속 하게되면 SCL을 이용 Python을 다시 구동해 줘야 한다.*
*.bash_profile에 환경변수로 등록하자.*  

**1. bash_profile 에 등록**  
```
[root@MCNServer ~]# vi .bash_profile
. /opt/rh/python27/enable` #다음을 추가한다.  
```

**2. Check Python Version.**  
```
[root@MCNServer ~]# python -V
Python 2.7.8
```