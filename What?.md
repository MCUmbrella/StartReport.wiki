# These are some ways to use StartReport:<br>
## Send Mail When Boot Completed or When System is Going to Shut Down
Linux service script: `/etc/init.d/srp`
```shell
#!/bin/sh -e
### BEGIN INIT INFO
# Provides:          mcu
# Required-Start:    $network $local_fs
# Required-Stop:     $network $local_fs
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: StartReport
### END INIT INFO
case "$1" in
  start)
      cp /var/log/syslog /tmp/ &&cp /var/log/boot.log /tmp/ &&cp /var/log/kern.log /tmp/
      tar vczf /tmp/boot.tar.gz /tmp/syslog /tmp/boot.log /tmp/kern.log && sleep 1s && cd /root/startreport/ && java -jar ./startreport7.jar -c=boot.properties
    ;;
  stop)
      echo "\n=============SYSTEM SHUTDOWN $(date)=============\n" >> /var/log/syslog
      cp /var/log/syslog /tmp/
      tar vczf /tmp/shutdown.tar.gz /tmp/syslog && cd /root/startreport/ && sleep 1s && java -jar ./startreport7.jar -c=shutdown.properties
    ;;
  restart)
      echo Unsupported operation. Use 'start' or 'stop'
      exit -1
    ;;
  *)
    echo "Usage: $0 {start|stop}"
    exit 1
    ;;
esac
exit 0
```

After creating/editing this file run Linux command:

```shell
systemctl daemon-reload
systemctl enable srp
```

If system startup completed it will send a mail to you.<br>
Example mail body in boot.properties:

```html
body=<div style="background-color:#655DD5;text-align:center;color:#FFFFFF;font-family:'Arial';"><h3>System boot completed.</h3><h4>File: {FILE}</h4><p>Powered by&nbsp;<b><a href="https://github.com/MCUmbrella/StartReport" style="color:#00ffff;">StartReport</a><b></p></div>
```
Don't forget to specify file and configure mail server.

## Handling MC Server Crashes
Server startup script: `/mcserver/run.sh`
```shell
#! /bin/bash
cd /mcserver/
mv crash-reports/* crash-reports.OLD/
while true
do
  java -Xms2G -Xmx2G -jar Mohist-4503847-server.jar nogui || (echo Crashed. && tar -cJvf /mcserver/crash.tar.xz logs/latest.log crash-reports && java -jar startreport6.jar -c=error.properties && rm -f /mcserver/crash.tar.xz)
  echo Reatart in 5 seconds.
  sleep 5s
done
```

If server crashed it will send a mail to you.<br>
Example mail body in error.properties:

```html
body=<div style="background-color:#AA0000;text-align:center;color:#FFFFFF;font-family:'Arial';"><h3>Server stopped with error status</h3><h4>At {DATE}</h4><h4>File: {FILE}</h4><p>Powered by&nbsp;<b><a href="https://github.com/MCUmbrella/StartReport" style="color:#FFFFFF;">StartReport</a><b></p></div>
```
Don't forget to specify file and configure mail server.