## Start Task Manager:
1. Run the `task_manager.py` script
   ```
   logger.addHandler(logging.StreamHandler())
   ```
   Comment this line in the main function it you don't want the log information to be printed on the screen.

   <img src="https://github.com/Yicong-Huang/Wildfires/blob/master/images/tm_start.jpg" width=50% height=50% />


2. Enter the task number you'd like to run, `[k]` to kill a thread, `[q]` to quit the task manager and `[r]` to reload newly added task options(just like refreshing).
   Follow the instructions and type in the correct numbers (put in `enter` to use the default settings of parameters)

- Run a task normally 

   <img src="https://github.com/Yicong-Huang/Wildfires/blob/master/images/tm_runtask.jpg" width=50% height=50% />

  The selected task is now running and you can see that the number behind that task has increased by 1
  which means there is a task of this kind running

- Run several tasks at the same time
  
  <img src="https://github.com/Yicong-Huang/Wildfires/blob/master/images/tm_multitask.jpg" width=50% height=50% />
  
  Our task manager supports user to run several tasks at the same time.
  
  You can either run different tasks or run the same kind of task several times.

- Kill a running task

   <img src="https://github.com/Yicong-Huang/Wildfires/blob/master/images/tm_kill.jpg" width=50% height=50% />

   If the task is already killed or you just type in something irrelevant, the killing part will be skipped

   <img src="https://github.com/Yicong-Huang/Wildfires/blob/master/images/tm_skip.jpg" width=50% height=50% />

   (e.g. `enter` is typed in)

 - Quit the task manager

   <img src="https://github.com/Yicong-Huang/Wildfires/blob/master/images/tm_quit.jpg" width=50% height=50% />