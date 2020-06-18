### 確認檔案/資料匣版本
1) 先把整個資料匣用tar打包，再用sha1或md5去算校驗值  
tar不想看囉嗦的訊息的話，就不要verbose參數(反正也不會看)，這樣下：  
```
$ tar cf solarpi.tar solarpi
```

2) 然後再做驗証，整個流程如下：  
```
pi@raspberrypi:~ $ ls
democode Downloads Pictures Scratch Templates
Desktop mcs Public solarpi temp.log
Documents Music python_games solarpi-data Videos
pi@raspberrypi:~ $ tar cf solarpi.tar solarpi
pi@raspberrypi:~ $ ls
democode Downloads Pictures Scratch solarpi.tar Videos
Desktop mcs Public solarpi Templates
Documents Music python_games solarpi-data temp.log
pi@raspberrypi:~ $ sha1sum solarpi.tar
15111cd212489dfe3527fb5d5d88bf01f6414c47 solarpi.tar
pi@raspberrypi:~ $ md5sum solarpi.tar
7fd244e1870d74ad82437aa449fad356 solarpi.tar
```
