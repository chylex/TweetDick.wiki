Some functionality requires communicating with the app, as it isn't available in JavaScript. This is similar to how the [Bridge object](https://github.com/chylex/TweetDuck/wiki/Plugins꞉-3.-Bridge-object) works, but uses global objects which do not require the plugin's token.

Besides the mentioned properties and methods, the object also contains several other undocumented methods used internally that should not be used by plugins.

# Methods
None of these methods should throw exceptions.

| | |
| --- | :-- |
| Signature | `promise<void> $TD.onTweetPopup(columnId, chirpId, columnName, tweetHtml, characterAmount, tweetUrl, quoteUrl)` |
| Since | `1.9` |
| | |

* Displays a desktop notification (unless muted) containing the provided HTML
* Character amount determines how long the notification should be displayed for
* See [code.js](https://github.com/chylex/TweetDuck/blob/eeaf6949c5e1b51db68eb47ec7455844e6693369/Resources/Scripts/code.js#L197-L204) for an example of obtaining some of the parameters
* The `columnId` and `chirpId` parameters are used for the *View detail* context menu item (not displayed when either is empty)
* The `tweetUrl` and `quoteUrl` parameters are used for the *Copy tweet/quoted tweet address* context menu items

***

| | |
| --- | :-- |
| Signature | `promise<void> $TD.onTweetSound()` |
| Since | `1.6` |
| | |

* Plays the custom notification sound (if set)

***

| | |
| --- | :-- |
| Signature | `promise<void> $TD.displayTooltip(text, isInNotification)` |
| Since | `1.2.2` |
| | |

* Displays a tooltip that follows the mouse, either in the browser or notification window
* Hides the tooltip if text is an empty string or null

***

| | |
| --- | :-- |
| Signature | `promise<void> $TD.loadNextNotification()` |
| Since | `1.4.1` |
| | |

* Skips the currently displayed tweet in the popup notification

***

| | |
| --- | :-- |
| Signature | `promise<int> $TD.getIdleSeconds()` |
| Since | `1.7.5` |
| | |

* Returns the amount of seconds since Windows received the last mouse/keyboard input
* If you need to check this periodically, use `window.setInterval` with a 1 second timer

***

| | |
| --- | :-- |
| Signature | `promise<void> $TD.openBrowser(url)` |
| Since | `0.9.1` |
| | |

* Opens the specified URL in the external browser
* Only valid HTTP, HTTPS, FTP, and MAILTO URLs are accepted, otherwise the user sees a *Blocked URL* warning message

***

| | |
| --- | :-- |
| Signature | `promise<void> $TD.alert(type, contents)` |
| Since | `1.3.3` |
| | |

* Displays a Windows message box with an OK button
* Type can be either `error`, `warning`, `info`, or empty
* Unlike default JS `alert` function, this one will not block the browser

### Legacy Information

| | |
| --- | :-- |
| Signature | `promise<void> $TD.onTweetPopup(columnName, tweetHtml, characterAmount, tweetUrl, quoteUrl)` |
| Since | `1.7.1` |
| | |

* Displays a desktop notification (unless muted) containing the provided HTML
* Character amount determines how long the notification should be displayed for
* The `tweetUrl` and `quoteUrl` parameters are used for the *Copy tweet/quoted tweet address* context menu

| | |
| --- | :-- |
| Signature | `promise<void> $TD.onTweetPopup(tweetHtml, tweetUrl, characterAmount)` |
| Since | `1.2.2` |
| | |

* Displays a desktop notification (unless muted) containing the provided HTML
* The `tweetUrl` parameter is used for the *Copy tweet address* context menu
* Character amount determines how long the notification should be displayed for

| | |
| --- | :-- |
| Signature | `promise<void> $TD.playVideo(url)` |
| Since | `1.8.6` |
| | |

* Plays a video file from URL using the integrated video player
* Note that this function does not automatically add an overlay to the browser, see [code.js](https://github.com/chylex/TweetDuck/blob/eeaf6949c5e1b51db68eb47ec7455844e6693369/Resources/Scripts/code.js#L844-L850) for an example of how to implement an overlay
* **Deprecated in favor of [window.TDPF_playVideo](https://github.com/chylex/TweetDuck/wiki/Plugins%EA%9E%89-2.-Global-functions#playvideo), using this function will fail due to parameter changes**

# Properties
There is also a `$TDX` object, which has several properties. These should only be read and not written to, as they are automatically updated by the app at runtime. Some of these properties are only available in either the browser or the notification window.
* `$TDX.expandLinksOnHover` `1.5.3` `Browser & Notification`
  * Whether to expand (true) or show tooltip (false) when hovering over links
* `$TDX.muteNotifications` `1.5.3` `Browser`
  * Whether desktop notifications are muted
* `$TDX.hasCustomNotificationSound` `1.5.3` `Browser`
  * Whether the user has set a path to a custom notification sound
* `$TDX.switchAccountSelectors` `1.7.4` `Browser`
  * Whether the function of `Shift` in account selectors is reversed (if true, click only selects a single account)
* `$TDX.notificationMediaPreviews` `1.8.4` `Browser`
  * Whether notifications should include image or video thumbnails
* `$TDX.skipOnLinkClick` `1.7.2` `Notification`
  * Whether to skip current notification when a link inside it is clicked

### Legacy Information
Before version `1.5.3`, the following properties were a part of the global `$TD` object, and were available in both the browser and notification window.
* `$TD.brandName` `0.9.1`
  * Name of the program (*TweetDuck* in the official client)
* `$TD.versionTag` `1.1`
  * TweetDuck version, short notation (without any trailing zeroes)
* `$TD.muteNotifications` `1.2`
  * Whether desktop notifications are muted
* `$TD.expandLinksOnHover` `1.2.1`
  * Whether to expand (true) or show tooltip (false) when hovering over links