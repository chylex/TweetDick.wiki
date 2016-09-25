Some functionality requires communicating with the app, as it isn't available in JavaScript. This is similar to how [File Manipulation](https://github.com/chylex/TweetDuck/wiki/Plugins:-3.-File-Manipulation) works, but uses a global `$TD` object which is also available in both `browser.js` and `notification.js`.

# Properties
The object has several read-only properties:

* `$TD.brandName` - name of the program (*TweetDuck* in the official client)
* `$TD.versionTag` - TweetDuck version, short notation (without any trailing zeroes)
* `$TD.muteNotifications` - Whether notifications are muted
* `$TD.expandLinksOnHover` - Whether to expand (true) or show tooltip (false) when hovering over links

# Methods

TODO