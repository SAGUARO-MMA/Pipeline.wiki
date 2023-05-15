The alert listener is now integrated into the TOM. It should automatically restart when sand restarts, but if it does not, run the following on sand.

Check if the alert listener is running: `ps aux | grep readstreams`.

Kill it if you need to `kill -9 [pid]`, where `[pid]` is given by the `ps aux | grep app.py` command.

If you need to start it, `cd /var/www/saguaro_tom` and run `sudo nohup python manage.py readstreams > /home/saguaro/alertstreams.log 2>&1 &`.

