Tasker is a ProcessWire module to execute long-running jobs (e.g. performing operations on thousands of pages).  
It executes these tasks in steps in order to handle PHP max_execution_time and memory limits.

### In order to use Tasker you need the following:
* a function that performs the long-running job
* a task created to call the function
* a task activation method: cron (preferred, tested), LazyCron (not really tested) or TaskerAdmin (tested)
* (optionally) a monitoring tool that is used to follow the task's progress, e.g. TaskerAdmin
