The Saguaro webpage has nearly all of its images hosted from the main saguaro machine. This includes localization plots as well as the postage stamp images for the candidates. If no images are showing up you will need to restart this webserver.

To restart this script ssh to the main saguaro machine.

First check that the script is not currently running: `ps aux | grep app.py` Kill it if you need to kill -9 [pid], where [pid] is given by the `ps aux | grep app.py` command.

Activate the saguaro conda environment: `source activate saguaro`

Change to the directory for the program `cd data`
Start the program `nohup python3 app.py&`