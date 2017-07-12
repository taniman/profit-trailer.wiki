How to run proxy as service on Ubuntu, and logging to specific file instead of spamming /var/log/syslog with ticker updated ;)

/etc/systemd/system/gbproxy.service
```
[Unit]
Description=gbproxy

[Service]
# The configuration file application.properties should be here:
WorkingDirectory=/PATH/TO/GunbotProxy
ExecStart=/usr/bin/java -jar GunbotProxyCommunity.jar
Type=simple
User=root
SyslogIdentifier=gbproxy

[Install]
WantedBy=multi-user.target
```

/etc/rsyslog.d/40-gbproxy.conf 
```
if $programname == 'gbproxy' then /var/log/gbproxy.log
& stop
```

/etc/logrotate.d/gbproxy
```
/var/log/gbproxy.log
{
        rotate 7
        missingok
        notifempty
        olddir /var/log/gbproxy
        compress
        delaycompress
        sharedscripts
        postrotate
                invoke-rc.d rsyslog rotate >/dev/null 2>&1 || true
        endscript
}
```

After making these files, run following commands. <br />
touch /var/log/gbproxy.log <br />
chown syslog /var/log/gbproxy.log <br />
mkdir /var/log/gbproxy <br />
systemctl restart rsyslog <br />
systemctl enable gbproxy.service <br />
systemctl start gbproxy <br />

Now it will start proxy automatically at boot and logs console output to /var/log/gbproxy.log instead of /var/log/syslog <br />
also it will rotate gbproxy.log daily to /var/log/gbproxy/ and keep last 7 logs(compressed). <br />
