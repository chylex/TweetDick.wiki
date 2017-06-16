TweetDuck comes with an extensive plugin support, including several official plugins for people who want extra functionality in TweetDuck.

This page contains information about the **Plugins** window and details about the official plugins. If you're looking to create a plugin, start with the [Plugins: 1. The Basics](https://github.com/chylex/TweetDuck/wiki/Plugins:-1.-The-Basics) page.

# Managing Plugins
To view the Plugins window, right-click anywhere and select **Plugins**. The opened window has a list of all available plugins and information about them. Use the tabs on top to switch between Official plugins and Custom (non-official) plugins.

### Installing a Plugin
If you downloaded an unofficial plugin (usually an archive with a folder inside it), click **Open Plugin Folder** and extract the archive into the opened folder. For example, if the archive is called `edit-design.zip` and contains a folder called `edit-design`, copy the `edit-design` folder into the plugin folder. Finally, click **Reload All** to refresh all plugins and reload TweetDeck. All new plugins will be automatically enabled.

Please, be careful about installing random plugins, as they can contain malicious code. TweetDuck does its best to protect your computer, but plugins can still access your account token or read your tweets since they run on the TweetDuck website. If you want to be sure whether a plugin is safe or not, create a [new issue](https://github.com/chylex/TweetDuck/issues/new) with a link to the plugin.

### Configuring Plugins
Each plugin in the list has an **Enable** or **Disable** button. Some plugins may reload TweetDeck when enabled or disabled. Disabled plugins are always listed on the bottom.

Some plugins also have a **Configure** button. Clicking it will open the plugin's data folder, where you can open the configuration file in a text editor. These configuration files contain a JavaScript object, so at least basic knowledge of JavaScript may be required.

TODO