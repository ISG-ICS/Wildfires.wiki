## Start Task Manager:
1. Run the `task_manager.py` script
   ```
   logger.addHandler(logging.StreamHandler())
   ```
   Comment this line in the main function it you don't want the log information to be printed on the screen.

   <img src="https://tva1.sinaimg.cn/large/006y8mN6ly1g6h37hv4fnj30vu0nognw.jpg" width=50% height=50% />


2. Enter the task number you'd like to run, `[k]` to kill a thread, `[q]` to quit the task manager and `[r]` to reload newly added task options(just like refreshing).
   Follow the instructions and type in the correct numbers (put in `enter` to use the default settings of parameters)

- Run a task normally 

   <img src="https://tva1.sinaimg.cn/large/006y8mN6ly1g6h3a12yftj30u00uo0ww.jpg" width=50% height=50% />

  The selected task is now running and you can see that the number behind that task has increased by 1
  which means there is a task of this kind running

- Kill a running task

   <img src="https://tva1.sinaimg.cn/large/006y8mN6ly1g6h3dy13y1j30t00zotcl.jpg" width=50% height=50% />

   If the task is already killed or you just type in something irrelevant, the killing part will be skipped

   <img src="http://ww4.sinaimg.cn/large/006y8mN6ly1g697eakotmj30s4044t91.jpg" width=50% height=50% />

   (e.g. `enter` is typed in)

 - Quit the task manager

   <img src="https://tva1.sinaimg.cn/large/006y8mN6ly1g6h3et5gsej30f20fsq4a.jpg" width=50% height=50% />