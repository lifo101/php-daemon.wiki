## Synopsis
The **PHP Daemon** library allows you to easily create stable, robust and long running PHP processes with minimal boilerplate code. Parallel background [[Tasks]] and [[Workers]] run independently and can be called with a single line of code. The setup, maintenance and cleanup of these background processes are handled automatically by the [[ProcessManager]] plugin. The list below shows the steps needed to make the minimal daemon possible (_w/o any custom configuration, plugins, tasks or workers_).

1. Extend the core [[Daemon]] class. For example: `class MyDaemon extends Daemon {}`
1. Implement the abstract method `execute()`, which is called every loop cycle _(1 second by default)_
1. Get the daemon instance and call run: `MyDaemon::getInstance()->run()` _(Daemon is a singleton)_

## Learn
- [[Quick Start Guide]] - _All users should start here_
- [[Logging]] - _Simple logging mechanism, including automatic log rotation detection_
- [[Signal Handling]] - _Intercept signals from the Operating System_
- [[Events]] - _Intercept various events during the Daemon life cycle_
- [[Plugins]] - _extend the daemon using reusable and shareable code_
- [[Stats]] - _Automatic daemon stats_
- [[Tasks]] - _light weight, single run and forget processes_
- [[Workers]] - _The workhorse of your daemon_
 
--- 
_to be continued..._