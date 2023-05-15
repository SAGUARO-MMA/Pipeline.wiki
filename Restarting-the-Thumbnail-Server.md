All the thumbnails in the SAGUARO TOM are hosted by beast. If no images are showing up you will need to restart this web server. This should happen automatically whenever beast restarts, but in case it does not, run the following on beast:

First check that the script is not currently running: `ps aux | grep app.py`. Kill it if you need to `kill -9 [pid]`, where `[pid]` is given by the `ps aux | grep app.py` command.

Activate the old `saguaro` conda environment: `source activate saguaro`.

Change to the data directory `cd data` and start the program `nohup python app.py &`.