# TwasiUserPlugin Events
* [TwasiInstallEvent](https://github.com/Twasi/twasi-core/wiki/Lifecycle_TwasiUserPlugin_TwasiInstallEvent)
* [TwasiUninstallEvent](https://github.com/Twasi/twasi-core/wiki/Lifecycle_TwasiUserPlugin_TwasiUninstallEvent)
* [TwasiEnableEvent](https://github.com/Twasi/twasi-core/wiki/Lifecycle_TwasiUserPlugin_TwasiEnableEvent)
* [TwasiDisableEvent](https://github.com/Twasi/twasi-core/wiki/Lifecycle_TwasiUserPlugin_TwasiDisableEvent)
* [TwasiCommandEvent](https://github.com/Twasi/twasi-core/wiki/Lifecycle_TwasiUserPlugin_TwasiCommandEvent)
* [TwasiMessageEvent](https://github.com/Twasi/twasi-core/wiki/Lifecycle_TwasiUserPlugin_TwasiMessageEvent)

## TwasiEvent
TwasiEvent is the superclass of all events listed here. Therefore all it's methods are available in all events.

### Methods

#### TwasiUserPlugin getUserPlugin()
Returns the UserPlugin, which is basically the plugin itself. So there is no sense in using myEvent.getUserPlugin() instead of this. It's available for internal reasons and consistency only.