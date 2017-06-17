TweetDuck comes with an extensive plugin support, including several official plugins for people who want extra functionality in TweetDuck.

This page contains information about the **Plugins** window and details about the official plugins. If you're looking to create a plugin, start with the [Plugins: 1. The Basics](https://github.com/chylex/TweetDuck/wiki/Plugins:-1.-The-Basics) page.

# Managing Plugins
To view the Plugins window, right-click anywhere and select **Plugins**. The opened window has a list of all available plugins and information about them. Use the tabs on top to switch between Official plugins and Custom (non-official) plugins.

### Installing a Plugin
If you downloaded an unofficial plugin (usually an archive with a folder in it), click **Open Plugin Folder** and extract the archive into the opened folder (for example, if the archive is called `edit-design.zip` and contains a folder called `edit-design`, copy that folder into the plugin folder). Finally, click **Reload All** to refresh all plugins and reload TweetDeck. All new plugins will be automatically enabled.

Please, be careful about installing random plugins, as they can contain malicious code. TweetDuck does its best to protect your computer, but plugins can still access your account token or read your tweets since they run on the TweetDuck website. If you want to be sure whether a plugin is safe or not, create a [new issue](https://github.com/chylex/TweetDuck/issues/new) with a link to the plugin.

### Configuring Plugins
Each plugin in the list has an **Enable** or **Disable** button. Some plugins may reload TweetDeck when enabled or disabled. Disabled plugins are always listed on the bottom.

Some plugins also have a **Configure** button. Clicking it will open the plugin's data folder, where you can open the configuration file in a text editor. These configuration files contain a JavaScript object, so at least basic knowledge of JavaScript may be required.

# Official Plugins

### Emoji keyboard

Adds a heart button in the **New Tweet** drawer, which opens a list of Twitter emoji. You can search for emoji in the list, and change the skin tone modifier for emoji that support it. Click an emoji icon to insert it at the cursor position.

### Edit layout & design

This plugin adds lots of additional visual TweetDeck customization. You can access the options via **Settings -> Edit layout & design**, including default TweetDeck settings such as theme, font size, and column width.

The following items can be configured:
* Theme
  * Light / Dark
* Font size
  * Multiple presets
  * Custom size
* Column width
  * Fixed width, including custom width
  * Dynamic width to show a set amount of columns on the screen
* Avatar shape
  * 4 levels between a square and a circle
* Reverting old design
  * Tweet actions are hidden by default, and can be moved to the right side
  * Option to revert the icon design and reply style
  * Various color design improvements

### Templates

Adds a templating system to make tweeting easier. Click **Manage templates** in the **New Tweet** drawer to open a dialog where you can edit and use templates. Click **New Template** to open the template editor.

After creating a template, it will show up in the list and you can click the pencil icon to edit, cross icon to delete, or click its name to apply the template. If you hold Shift when applying a template, it will be added to the end of the tweet contents; otherwise, the tweet contents are replaced.

Templates also support **tokens**, which are special keywords that allow setting the cursor position and selection after applying the template, or loading text from a website (for example a public API). List of tokens can be viewed under the **Advanced** button when creating/editing a template.

TODO