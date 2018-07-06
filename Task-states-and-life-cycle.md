Tasks have various states:
* taskActive: ready to run (will be activated by the schedulers)
* taskWaiting: waiting to be activated
* taskFinished: finished
* taskKilled: killed by the user (progress is reset to zero)
* taskFailed: failed to execute

TaskerAdmin provides an administrative interface where you can monitor tasks, their state and progress, and you can also perform state transitions.  
