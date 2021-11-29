# CPU USAGE

CPU usage is a very useful thing to know. It gives a quick indication on how well your system is working.

**Adding CPU usage**

*Note: This will increase the time it will take to run*

Step 1: Ensure psutil is imported

Step 2: Add the following line to xinfo.py: 

`print("yourtitlehere: ",psutil.cpu_percent(yourtimehere))`

*Notes: Change "yourtitlehere" to the title you wish to be printed, for instance, CPU Usage. Change "yourtimehere" to the amount of time you want the script to analyze the CPU. I recommend 0.1. Note that the higher this value is, the longer xinfo will take to run.*