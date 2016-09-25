Some functionality requires communicating with the app, as it isn't available in JavaScript. This is similar to how [File Manipulation](https://github.com/chylex/TweetDuck/wiki/Plugins:-3.-File-Manipulation) works, but uses a global `$TD` object which is also available in both `browser.js` and `notification.js`.

Besides the mentioned properties and methods, the object also contains several other undocumented properties and methods used internally that are prone to be changed or removed, and should not be used by plugins.

# Properties
The object has several read-only properties:

* `$TD.brandName` `0.9.1` - name of the program (*TweetDuck* in the official client)
* `$TD.versionTag` `1.1` - TweetDuck version, short notation (without any trailing zeroes)
* `$TD.muteNotifications` `1.2` - Whether desktop notifications are muted
* `$TD.expandLinksOnHover` `1.2.1` - Whether to expand (true) or show tooltip (false) when hovering over links

# Methods
None of the methods have a return value.

* `$TD.onTweetPopup(tweetHtml, tweetUrl, characterAmount)` `1.2.2`
  * Displays a desktop notification (unless muted) containing the provided HTML
  * The `tweetUrl` parameter is used for the *Copy tweet address* context menu
  * Character amount determines how long the notification should be displayed for
* `$TD.displayTooltip(text, isInNotification)` `1.2.2`
  * Displays a tooltip that follows the mouse, either in the browser window or notification window
  * Hides the tooltip if text is an empty string or null
* `$TD.openBrowser(url)` `0.9.1`
  * Opens the specified URL in the external browser
* `$TD.alert(type, contents)` `1.3.3`
  * Displays a Windows message box with an OK button
  * Type can be either `error`, `warning`, `info`, or empty