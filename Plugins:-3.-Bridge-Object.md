Both `browser.js` and `notification.js` have access to a special object called `$TDP`, which has several functions that communicate directly with TweetDuck. These functions can access the file system, which cannot be normally done in pure JavaScript.

All bridge functions require the plugin's randomly generated token which can be retrieved using `this.$token`, and retrieve a `promise` object which can be used to process their output and catch exceptions.

***

# File Manipulation

### See the [File Manipulation](https://github.com/chylex/TweetDuck/wiki/Plugins:-4.-File-Manipulation) page

***

# Injecting HTML Into Notifications
| | |
| --- | :-- |
| Signature | `promise<void> injectIntoNotificationsBefore(token, key, search, html)` |
| Since | `1.7` |
| | |

| | |
| --- | :-- |
| Signature | `promise<void> injectIntoNotificationsAfter(token, key, search, html)` |
| Since | `1.7` |
| | |

TODO

To view the HTML structure of the notification contents, see [example.html](https://github.com/chylex/TweetDuck/blob/master/Resources/Scripts/pages/example.html).

### Examples

```js
$TDP.injectIntoNotificationsBefore(this.$token, "css", "</head>", "<style type='text/css'></style>");
```