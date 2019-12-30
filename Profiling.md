The module contains a basic profiler (from v0.9.5) to check how your import routine is making progress and to help in finding slow code fragments.

## How to use the profiler  
The profiler gives you timestamps that you can print out. E.g.
```php
  $this->message($tasker->profilerGetTimestamp()."Processing data for field '{$field}'.", Notice::debug);
```
It will look like
```
[7.88] Processing data for field 'event_type'.
```