# **After a restart**

The median watcher and main pipeline start automatically every night at 5:00pm, Arizona time, from Beast.

There is a bash script (start_pipeline.sh) which contains the commands to start the median watcher and the main pipeline within screens. This bash script is called by crontab as a cron job every evening (i.e the cron job is "bash start_pipeline.sh").

Should the computer be restarted or the screens closed, the script will not be able to start the pipeline. To fix this, open a new screen using the "screen" command and then activate the saguaro-mma environment using "conda activate saguaro-mma" within the screen. Use "Ctrl-a, Ctrl-d" inside the screen to detach - you should see a "detached from screen XXXX" message. Do this twice to get 2 new screens with the saguaro-mma environment activated. To see a list of current screens, use "screen -rd" which will display the screens, with their id's and creation date.

Update the start_pipeline.sh script with these screen id's, replacing XXXX with the screen id in the lines "screen -drmSX XXXX stuff ...". Use the 2 different screen id's for the different lines. This will now start the median watcher and the main pipeline within the respective screens when the start_pipeline.sh is called. 

To restart the pipeline during the night i.e. the screen id's are correct: run the start_pipeline.sh script with "bash start_pipeline.sh".

# **For a day run**

To run the pipeline during the day on a particular date: first activate the saguaro-mma environment with "conda activate saguaro-mma", and then run the main pipeline with the --date parameter e.g. "python software/Pipeline/saguaro_pipe.py --telescope css --cpu 20 --date yyyy/mm/dd". The number of cpus can be changed to the desired number. It is recommended to run the pipeline within a screen to prevent disconnection issues. After the pipeline has completed, you can deactivate the environment using "conda deactivate" and exit the screen using "exit".