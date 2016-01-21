# Log Tailing
```bash
find /logdata/domail/ -name  "*log\.`date +%Y%m%d*`" -type f -print | xargs tail -n 0 -f
```

# Go 설치
```bash
sudo apt-get install golang
```

# cannot download, $GOPATH not set
http://stackoverflow.com/questions/20628918/cannot-download-gopath-not-set

# Install Wireshark
```bash
sudo apt-get install wireshark
sudo groupadd wireshark
sudo usermod -a -G wireshark YOUR_USER_NAME
sudo chgrp wireshark /usr/bin/dumpcap
sudo chmod 750 /usr/bin/dumpcap
sudo setcap cap_net_raw,cap_net_admin=eip /usr/bin/dumpcap
sudo getcap /usr/bin/dumpcap
```

# 하위 디렉토리 검색
```bash
find . -name "foo*"
```

# Shell Script
 * loop
```
#!/bin/sh

a=10

while [ $a -ge 10 ]
do
   echo $a
   a=`expr $a + 1`
done
```

# Vlc 재설치 방법
```bash
$ sudo apt-get purge  vlc vlc-nox vlc-data
$ sudo apt-get clean
$ sudo apt-get install vlc
```

# json pretty print
```bash
echo '{"foo": "1", "bar": "2"}' | python -m json.tool
```

# Easy Tag 설치
```
$ sudo add-apt-repository ppa:amigadave/ppa
$ sudo apt-get update && sudo apt-get install easytag
```

# 우분투 기본 아파치 httpd 위치
```
html : /var/www/
로그파일 : /var/log/apache2
설정파일 : /etc/apache2
실행파일 : /etc/init.d/apache2 
재시작 : sudo service apache2 restart
```

# 아파치 버전정보
```
apache2 -v
```

# 아파치 httpd 로그 포맷
```
LogFormat "def %h %l %u %t \"%r\" %>s %O \"%{Range}i\" \"%{User-Agent}i\" \"%{Referer}i\" \"%{Content-Range}o\"" combined
```

# cpu, ram 정보 트레이에
```
$  sudo add-apt-repository ppa:fossfreedom/indicator-sysmonitor
$ sudo apt-get update && sudo apt-get install indicator-sysmonitor
```

# 포트 강제로 닫기
```
$ netstat -np
$ kill pid
```

# CPU 정보
```
CPU 정보 확인
$ cat /proc/cpuinfo
 
CPU 코어 전체 개수 확인
$ grep -c processor /proc/cpuinfo
 
물리 CPU 수 확인
$ grep "physical id" /proc/cpuinfo | sort -u | wc -l
 
CPU당 물리 코어 수 확인
$ grep "cpu cores" /proc/cpuinfo | tail -1
```