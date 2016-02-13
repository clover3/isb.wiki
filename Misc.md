### Android Studio Migration 

* Encoding 문제 : http://hskstorage.blogspot.kr/2015/05/android-android-studio.html

### Isb BBS 설치 

압축파일을 다운로드 한다.

bbs 폴더에 압축을 푼다.

32bit 라이브러리를 설치한다

```sudo apt-get install libc6-i386 lib32stdc++6 lib32gcc1 lib32ncurses5 lib32z1```

텔넷을 설치, 세팅한다.

```
sudo apt-get install xinetd telnetd
sudo vi /etc/xinetd.conf
```

xinetd.conf 파일에 아래 내용을 추가하고 저장한다.
```
service telnet
{
disable = no
flags = REUSE
socket_type = stream
wait = no
user = root
server = /usr/sbin/in.telnetd
log_on_failure += USERID
}
```

텔넷서비스를 재시작하고 방화벽을 해제한다. 
