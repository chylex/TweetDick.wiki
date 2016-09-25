Some functionality requires communicating with the app, as it isn't available in JavaScript. This is similar to how [File Manipulation](https://github.com/chylex/TweetDuck/wiki/Plugins:-3.-File-Manipulation) works, but uses a global `$TD` object which is also available in both `browser.js` and `notification.js`.

# Properties
The object has several read-only properties:

* `$TD.brandName` - name of the program (*TweetDuck* in the official client)
* `$TD.versionTag` - TweetDuck version, short notation (without any trailing zeroes)
* `$TD.muteNotifications` - Whether desktop notifications are muted
* `$TD.expandLinksOnHover` - Whether to expand (true) or show tooltip (false) when hovering over links

# Methods
None of the methods have a return value.

* `$TD.onTweetPopup(tweetHtml, tweetUrl, characterAmount)`
  * Displays a desktop notification (unless muted) containing the provided HTML
  * Character amount determines how long the notification should be displayed for
* `$TD.displayTooltip(text, isInNotification)`
  * Displays a tooltip that follows the mouse, either in the browser window or notification window
  * TODO
* `$TD.openBrowser(url)`
  * Opens the specified URL in the external browser
* `$TD.alert(type, contents)`
  * Displays a Windows message box with an OK button
  * Type can be either `error`, `warning`, `info`, or empty