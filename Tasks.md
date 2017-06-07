## Synopsis
Tasks are simple callbacks that perform some sort of job in a forked child process. When you run a task your code is not blocked and will continue running while the task will continue to run in the background. One example might be a task that sends an email out to 1 or more recipients. 

Tasks can be one of the following:
- A [Closure](http://php.net/manual/en/class.closure.php): `function(){...}`
- A [callable](http://php.net/manual/en/language.types.callable.php): ['myObject', 'methodName']
- An object instance that implements `TaskInterface`: `new MyTask()`
- A FQCN string: 'Lifo\Daemon\Task\SimpleTask`. The class will be instantiated within the forked process.

_to be continued..._


