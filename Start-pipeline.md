# **Normal operation**

The median watcher and main pipeline start automatically every night at 17:30 Arizona time via a cronjob on Beast. (We no longer use the start_pipeline.sh script.)

```
PATH=/home/saguaro/anaconda3/envs/saguaro-mma/bin:/bin:/usr/bin:/usr/local/bin
ZOGYHOME=/home/saguaro/software/ZOGY/
PYTHONPATH=/home/saguaro/software/Pipeline:/home/saguaro/software/ZOGY:/home/saguaro/software/sip_tpv
30 17 * * * cd /home/saguaro/software/Pipeline/; python median_watcher.py > median_watcher.log 2>&1
30 17 * * * cd /home/saguaro/software/Pipeline/; python saguaro_pipe.py --telescope css --cpu 16 > saguaro_pipe.log 2>&1
```

To restart the pipeline during the night, first kill any instances that are running. (This happens automatically via cronjob at 10:00 Arizona time.)

```
kill -9 $(ps aux | grep saguaro_pipe.py | awk '{ print $2 }')
kill -9 $(ps aux | grep median_watcher.py | awk '{ print $2 }')
```

Then activate the saguaro-mma environment (`conda activate saguaro-mma`) and run the `median_watcher.py` and `saguaro_pipe.py` scripts as above.

# **For a day run**

To run the pipeline during the day on a particular date: first activate the saguaro-mma environment with `conda activate saguaro-mma`, and then run the main pipeline with the --date parameter e.g. `python software/Pipeline/saguaro_pipe.py --telescope css --cpu 20 --date yyyy/mm/dd`. The number of cpus can be changed to the desired number. It is recommended to run the pipeline within a screen to prevent disconnection issues. After the pipeline has completed, you can exit the screen using `exit`.