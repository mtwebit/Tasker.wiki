# Random tips...

Always run your code directly (not as a task) until it is ready to be taskified.  
ProcessWire notices are saved into $task->log.   
If a task function returns false Tasker will set the taks status to Failed.  

# Use TaskerAdmin's REST API and check its raw messages
When you execute tasks using TaskerAdmin the REST API communicates with the Javascript frontend using JSON objects.  "Parse errors" on this interface mean that the JSON object is not well formed.  
In this case you check the raw result. Add "api/" to the end of the TaskerAdmin URL (before the id and cmd arguments), and see what it produces.  
Example:
```
https://example.org/processwire/page/tasks/api?id=60343&cmd=exec
```
Returns "PHP: Warning ...."