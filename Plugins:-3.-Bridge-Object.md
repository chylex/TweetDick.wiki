Both `browser.js` and `notification.js` have access to a special object called `$TDP`, which has several functions that communicate directly with TweetDuck. These functions can access the file system, which cannot be normally done in pure JavaScript.

All bridge functions require the plugin's randomly generated token which can be retrieved using `this.$token`, and return a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) object which uses callbacks to process the output and handle exceptions. Call `.then(func)` on the Promise to add a success callback (function that takes the output, if there is any), and `.catch(func)` to add an error callback (function that takes an [Error](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error) object).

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
$TDP.injectIntoNotificationsBefore(this.$token, "css", "</head>", [
  "<style type='text/css'>",
  ".avatar { border-radius: 0 !important }",
  "</style>"
].join(""));
```