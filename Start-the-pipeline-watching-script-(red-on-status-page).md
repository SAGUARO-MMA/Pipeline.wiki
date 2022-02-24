There are two scripts of importance here.  The CSS file watching script and the pipeline output watching script.  Both are on the main saguaro machine.

To check for the scripts, use `ps aux | grep CSSwatcher-dm.sh` for the CSS watching script and `ps aux | grep testpipewatcher.py` for the pipeline script from beast.

# testpipewatcher.py
The testpipewatcher.py script takes the output from the pipeline and populates the database.  If the website isn't showing candidates, but data was taken that night, it is possible that this script isn't running.  The status page will show as red if this is not running.

Activate the saguaro conda environment: `source activate saguaro`

Navigate to the directory for the program `cd software/webapptesting`
Start the program `nohup python testpipewatcher.py &`

# CSSwatcher-dm.sh
The CSS watching script stores information from the headers of the CSS data in the database.  Note that this program sleeps if it doesn't find any files and in this case, CSSwatcher-dm.sh could be sleeping and show up as red.

First check that the script is not currently running: `ps aux | grep CSSwatcher`

Activate the saguaro conda environment `source activate saguaro`

Change to the directory for the program `cd software/utils`
Start the program `nohup sh ./CSSwatcher-dm.sh &`