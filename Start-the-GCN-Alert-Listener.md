The Alert Listener is currently running on the webserver machine.

Log into the webserver.

Check if the alert listener is running: `ps aux | grep gcnlisten.py`
Check the nohup.out file if you think it is getting an error.

Kill it if you need to kill -9 [pid], where [pid] is given by the `ps aux | grep app.py` command.

If you need to start it cd to `Saguaro/alertListener`

Then start it with `nohup python3 gcnlisten.py &`

