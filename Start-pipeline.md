Latest: Pipeline now starts automatically every night at 5:30pm, Arizona time.

Created a bash script to start the pipeline in the correct screens. Run

bash start_pipeline.sh

to perform the below instructions, assuming a normal operation of the pipeline (night mode and correct start).

-----

There are 2 scripts which need to be run when starting the pipeline. I have opened a screen which has a terminal open in the SAGUARO container - please use this to start the pipeline to prevent multiple instances of the pipeline from being run:

After logging onto beast on the saguaro account:
To start the median watcher:
1) screen -rd 29592
2) python software/BGreduce/median_watcher.py
* to detach from a screen: ctrl-a, ctrl-d

Then, to start the pipeline:
1) screen -rd 29525
2) python software/BGreduce/pipeline.py --telescope css --reduce_science False --mode day/night --start correct/late --date yyyy/mm/dd --cpu 20

If the screens aren't running, see the bottom note on how to restart them.

The reduce_science argument is needed for CSS data as it does not need to be reduced (i.e. debias, flat-field etc.).

The mode argument is needed to tell the pipeline if it should process all data from a particular date, or if it need to run in real-time.
- day mode = process data from a particular date, indicated with the date argument or assumed to be the previous day's date 
- night mode = process data in real-time for the current night's date

The start argument is only needed for the night mode.
- correct start = start at beginning of night, will process all data
- late start = start during the night (use to restart pipeline), will prioritize new data and process old data at the end of the night

The date argument is only needed if running in day mode. Can be in the following formats:
- yyyy/mm/dd
- yyyy-mm-dd
- yyyy.mm.dd

The cpu argument is for multiprocessing images in the pipeline. The pipeline will automatically set this to the maximum number of CPUs available if set above this number. If no argument is given, will be set to 1.

If the screen mentioned above has been closed, please follow the following instructions to start the pipeline:
1) screen (please update the screen number above to this screen you have just created)
2) singularity shell saguaro-container.simg (opens up an interactive window in the SAGUARO container)
3) export ZOGYHOME=/home/saguaro/software/ZOGY/ (will update this in the bash at some point)
4) in one screen python software/BGreduce/median_watcher.py
5) in a second screen python software/BGreduce/pipeline.py --telescope css --reduce_science False --mode day/night --night_start correct/late --date yyyy/mm/dd --cpu 20

*To check the pipeline is running, open the screen to check the status of the pipeline.