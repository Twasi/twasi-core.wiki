# Plugin Lifecycle
Each TwasiPlugin has several "lifecycle methods" that you can override. They are used for an event-like pattern.

### onActivate
onActivate is called after:
- The application is started up
- The application is reloaded (using the reload command)

Recommended tasks:
- Read/Create (if not exist) config files
- Open up connections to needed resources

```java
@Override
public void onActivate(TwasiActivateEvent e) {
  // The plugin was activated
}
```

### onDeactivate
onDeactivate is called before:
- The application is shut down
- The application is reloaded (using the reload command)

Recommended tasks:
- Close and free up all resources
- Persist all data. The application want to shut down.

```java
@Override
public void onDeactivate(TwasiDeactivateEvent e) {
  // The plugin was deactivated
}
```

### onEnable
onEnable is called 
- after an instance is started (initial instances will be started at the application start)
- after an instance is restarted
- after the plugin is installed onto an instance

Recommended tasks:
- Prepare for receiving onMessage/onCommand events. You can receive them from now on.
- Open some resources for the particular instance

```java
@Override
public void onEnable(TwasiEnableEvent e) {
  // The plugin was enabled
}
```

### onDisable
onDisable is called
- before an instance is shut down (all instances will be shut down before the application does)
- before an instance is restarted
- before the plugin is uninstalled onto an instance

Recommended tasks:
- Persist data per user (=instance). Close all resources for this instance.

```java
@Override
public void onDisable(TwasiDisableEvent e) {
  // The plugin was disabled
}
```

### onInstall
onInstall is called
- After a new user signed up for all default plugins
- When a plugin gets installed to an instance

Recommended tasks:
- Prepare the database for the new instance
- Create default permissions

This event is only called once per installation. The application might restart without calling this event. You should only access the database or anything other that is persistent here.

```java
@Override
public void onInstall(TwasiInstallEvent e) {
  // The plugin was installed
}
```

### onUninstall
onUninstall is called
- After a user selects to uninstall a plugin

Recommended tasks:
- Clean up the database (Maybe the user wants to reinstall the plugin later, so keep important data!)
- Remove default permissions (if they still exist)

```java
@Override
public void onUninstall(TwasiUninstallEvent e) {
  // The plugin was uninstalled
}
```

### onMessage
onMessage is called
- After a message was written in any chat where the plugin is installed

```java
@Override
public void onMessage(TwasiMessageEvent message) {
  // A message was dispatched
}
```

### onCommand
onCommand is called
- After a command was written in any chat where the plugin is installed

```java
@Override
public void onCommand(TwasiCommandEvent command) {
  // A command was executed
}
```