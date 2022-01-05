## How to setup a SMTP client ?
Look for "Installation and configuration of SMTP" on the instruction guide.

## How to update ?
Use the updater and follow the procedure. You may also :
Stop 123Solar, remove everything but keep a copy of "data" & "config" directories.
Extract the latest archive on your web server's folder. (tar -xzvf 123solar*.tar.gz)
Import your previous "data" & "config" directories. Then, go into the 123Solar administration.

## How to start 123solar on boot ?
systemd or SysVinit run as process 1
Check if you use initd or systemd with this command : ps 1

For sysvinit, edit /etc/rc.local file and add the line: /usr/bin/curl http://localhost/123solar/scripts/boot123s.php
If you use systemd: Download '123solar.service' and put it in /etc/systemd/system then type : systemctl enable 123solar

## I get many "Communication Error" in the event log
Please read the communication app manual. For aurora, try it alone and adjust the parameters (-Y, -R, -l, -P). Change then the communication options in the admin. interface.

## I can't get SBFspot for SMA working
Copy SBFspot.cfg to config/SBFspot_0.cfg, where 0 is your inverter's number.
I still can't get it to work
Please go to http://your_server/123solar/admin/ help page, it usually respond to common problems.

## I still can't get it to work or something still wrong
You could enable debug mode and restart 123solar, then check what the error log returns in the debugger. It usually contain many hints of what goes wrong.
Please, always test your communication alone and make sure it is reliable before starting 123solar.
