## Controlling when cronwrapper sends an email

By default, `cronwrapper` (the script that runs `plexupdate.sh` for you on a schedule) cause cron to send an email when not successful. This isn't always preferable (depending on how you use `plexupdate.sh`). You can change the behavior by creating `/etc/plexupdate.cron.conf` file. In this file, you set the variable `NOTIFYONRETURN` to the list of return codes which you are interested in. For example:

```
NOTIFYONRETURN="0 1 3 4 6"
```

This emails you on success and if something fails, but will not email when you already have downloaded the latest version. This is useful if you don't auto update plex.