Each TwasiPlugin has several "lifecycle methods" that you can override. They are used for an event-like pattern.

### onActivate
onActivate is called after:
- The application is started up
- The application is reloaded (using the reload command)

Recommended tasks:
- Read/Create (if not exist) config files

### onDeactivate
onDeactivate is called before:
- The application is shut down
- The application is reloaded (using the reload command)

Recommended tasks:
- Close and free up all resources