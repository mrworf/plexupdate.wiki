## This is deprecated, please see use ```extras/installer.sh``` which will setup both automatic updates of plex media server and plexupdate.sh as well.

*****

Assuming the path to plexupdate.sh is `/root/plexupdate/plexupdate.sh`

Place the following into `/etc/systemd/system/plexupdate.service`:

```
[Unit]
Description=plexupdate
After=network.target
# We can require a data disk mount if needed
# Requires=mnt-data.mount

[Service]
ExecStart=/root/plexupdate/plexupdate.sh -a -c -d -p -s -u
```

And the following into `/etc/systemd/system/plexupdate.timer`

```
[Unit]
Description=Run the plex updater daily

[Timer]
OnCalendar=daily
Persistent=true
 
[Install]
WantedBy=timers.target
```

Reload systemd, enable the timer and run the service to test:
```
[root@media-01 ~]# systemctl daemon-reload
[root@media-01 ~]# systemctl enable plexupdate.timer
Created symlink from /etc/systemd/system/timers.target.wants/plexupdate.timer to /etc/systemd/system/plexupdate.timer.
[root@media-01 ~]# systemctl start plexupdate.service
[root@media-01 ~]# 
```

Check status of the timer and service:
```
[root@media-01 ~]# systemctl status plexupdate.timer
● plexupdate.timer - Run the plex updater daily
   Loaded: loaded (/etc/systemd/system/plexupdate.timer; enabled; vendor preset: disabled)
   Active: active (waiting) since Tue 2016-08-09 12:52:32 GMT; 2 days ago
[root@media-01 ~]# systemctl status plexupdate.service
● plexupdate.service - plexupdate
   Loaded: loaded (/etc/systemd/system/plexupdate.service; static; vendor preset: disabled)
   Active: inactive (dead) since Thu 2016-08-11 14:55:59 GMT; 47s ago
  Process: 7631 ExecStart=/root/plexupdate/plexupdate.sh -a -c -d -p -s -u (code=exited, status=0/SUCCESS)
 Main PID: 7631 (code=exited, status=0/SUCCESS)

Aug 11 14:55:58 media-01.domain.com plexupdate.sh[7631]: Auto updating...OK
Aug 11 14:55:58 media-01.domain.com plexupdate.sh[7631]: Finding download URL to download...OK
Aug 11 14:55:59 media-01.domain.com plexupdate.sh[7631]: Your OS reports the latest version of Plex (plexmediaserver-1.0.3.2461-35f0caa.x86_64) is already installed. Use -f to force download.
[root@media-01 ~]# 
```