### The startup script used by my server(in /etc/init.d):
`#!/bin/sh -e`<br>
`### BEGIN INIT INFO`<br>
`# Provides:          mcu`<br>
`# Required-Start:    $network $local_fs`<br>
`# Required-Stop:     $network $local_fs`<br>
`# Default-Start:     2 3 4 5`<br>
`# Default-Stop:      0 1 6`<br>
`# Short-Description: StartReport`<br>
`### END INIT INFO`<br>
`cd /root/startreport/ && java -jar ./startreport.jar`<br>
If system startup completed it will send a mail to you.<br>
Mail body in cfg.properties:<br>
body=`<div style="background-color:#655DD5;text-align:center;color:#FFFFFF;font-family:'Arial';"><h3>Server started.</h3><h4>File: /var/log/boot.log</h4><p>Powered by&nbsp;<b><a href="https://github.com/MCUmbrella/StartReport" style="color:#00ffff;">StartReport</a><b></p></div>`
<br>
### Use it in MC server:<br>
`java -Xmx2048M -Xms2048M -jar Mohist-4503847-server.jar || java -jar startreport.jar -c=error.properties`<br>
If server crashed it will send a mail to you.<br>
Mail body in error.properties:<br>
body=`<div style="background-color:#AA0000;text-align:center;color:#FFFFFF;font-family:'Arial';"><h3>Server stopped with error status</h3><h4>File: /mcserver/3/logs/latest.log</h4><p>Powered by&nbsp;<b><a href="https://github.com/MCUmbrella/StartReport" style="color:#FFFFFF;">StartReport</a><b></p></div>`