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

## browser.js
This file is a script that runs in the main browser window.

### Structure of the browser.js file
```
constructor(){
  super({
    requiresPageReload: true // reloads page when manually enabled or disabled
  });
}

enabled(){
  // runs immediately after constructor if the plugin is enabled (can modify the head tag or add overlay elements
  // to the body tag), or when manually enabled in the program

  // prepare variables, modify global variables, update stylesheets
}

ready(){
  // runs once the main app (.js-app div element) is displayed (the columns themselves may not be loaded yet),
  // or when the user logs out and logs in again

  // modify the contents as the page has finished loading, add event listeners
}

disabled(){
  // runs when manually disabled in the program

  // remove event listeners and revert everything to original state
}
```
All functions are optional. If you implement **constructor()**, please DO NOT run any code in it besides the super call with plugin settings, since the constructor runs even when the plugin is disabled.

### Tips
Please, make sure your plugin is functional when disabled and re-enabled in the program, and also does not break if the user logs out and logs in again.