All custom plugins are placed in the **plugins/user** folder. A plugin is a folder that contains a **.meta** file, and then either **browser.js** or **notification.js**, or both based on where the script should run.

## .meta
The metadata file contains information about the plugin, that will be displayed in the Plugins screen.

### Structure of the .meta file
```
[name]
Example Plugin

[description]
This is an example plugin.
It does stuff.

[author]
chylex

[version]
1.0

[requires]
1.2.3
```

* [name] is required, all other tags are optional
* [description] can have any number of lines, but only up to 3 will be displayed without a scroll bar
* [requires] defaults to a wildcard (\*) which accepts any version, but can contain a valid version number in which case the plugin will only run if the current version of TweetDuck is equal or newer (warning: 1.2.3 is not the same as 1.2.3.0)