Tasker will execute the long-running job in steps.  
It's pretty simple but your code needs to be prepared for this.

## Writing a function to be called by Tasker
Your function performs a long running job. There are two consequences:
* Prepare to be interrupted (e.g. when maximum execution time is reached) and continued later
* Periodically report the progress to the user using Tasker's API

Tasker provides help for solving both: a persistent storage ($taskData array) and a callback to save and report progress. Some runtime parameters (including a reference to the $task object) is also passed to your function.  

The skeleton of a long running job may look like this
```php
function my_long_running_function($page, &$taskData, $params) {
  // initialize task data if this is the first invocation
  if ($taskData['records_processed'] == 0) {
    $taskData['max_records'] = estimate_task_size(); // count record, file size etc.
  }

  // check if we have anything left
  if ($taskData['records_processed'] == $taskData['max_records']) {
    $taskData['task_done'] = 1;
    $this->message('All records have been processed.');
    return true;
  }

  $tasker = wire('modules')->get('Tasker');
  $task = $params['task'];

  $processed = array();
  $entrySerial = 0;

  foreach ($records and $record) {     // process data records
    $entrySerial++;

    // skip records that have been processed
    if ($entrySerial <= $taskData['records_processed']) continue;

    if (!process_record($record)) {
      $this->error('Error processing the record.');
      return false; // the task will be stopped with an error message
      // you may also report a warning message and continue with the next record
    }

    $taskData['records_processed']++;
    $processed[] = $record;

    // save the progress if a milestone was reached
    if ($tasker->saveProgressAtMilestone($task, $taskData)) {
      $this->message('Processing successful for '.implode(', ', $processed));
      $processed = array();
    }

    // saveProgressAtMilestone() may have changed the task's state
    if (!$tasker->isActive($task)) {
      $taskData['task_done'] = 0;
      break; // the foreach loop
    }
  } // end of the loop

  // check if we have processed all records
  if ($taskData['records_processed'] == $taskData['max_records']) {
    $taskData['task_done'] = 1;
    $this->message('All records have been processed.');
  }

  return true;
}

```
When the function returns Tasker will calculate the task's progress and save everything (including log messages) to the task's page.

## $tasker->saveProgressAtMilestone()
This method checks whether a milestone has been reached and returns true if yes.
At milestones it also saves the task's progress including log messages in the task page log_messages field.  
It also checks for time and memory limits and external events (e.g. Unix signals sent to the task) and it deactivates the task when necessary. Your function should return if the task is no longer active.  

Since tasks may be running in the background (e.g. using Cron) you should retrieve the progress data and report it to the user using frontend techniques (e.g. TaskerAdmin).  

## The $taskData array
This is a persistent storage that is stored in the task's page. It is passed by reference to your function.  
You may store any data that fits into a PHP array and can be saved using json_encode().  
There are some special members used by Tasker:  
* 'module': name of the class that holds the 'method';
* 'method': name of the function to be called
* 'pageid': ID of the parent page.
* 'records_processed': number of records processed by your function (set to 0 at start)
* 'max_records': maximum number of records to be processed
* 'task_done': is the task done or not
* 'dep': tasks that should be finished before the task can be executed
* 'next_task': next task to be activated when the task is finished
* 'milestone_timeout': timeout is seconds between milestones

## The $params array
Tasker provides runtime parameters for the task's function in an array:
* 'timeout': the time() when the task should be stopped
* 'invoker': Tasker scheduler (cron, lazyCron) or username who invoked the task
* 'task': reference to the task object
