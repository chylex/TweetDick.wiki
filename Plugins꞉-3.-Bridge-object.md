Both `browser.js` and `notification.js` have access to a special object called `$TDP`, which has several functions that communicate directly with TweetDuck. These functions can access the file system, which cannot be normally done in pure JavaScript.

All bridge functions require the plugin's randomly generated token which can be retrieved using `this.$token`, and return a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) object which uses callbacks to process the output and handle exceptions.

Call `.then(func)` on the Promise object to add a success callback (function that takes the output, if there is any), and `.catch(func)` to add an error callback (function that takes an [Error](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error) object).

Note: Don't forget when using `this.$token`, that `this` may have a [different meaning based on the context](https://github.com/chylex/TweetDuck/wiki/Plugins%EA%9E%89-2.-Global-functions).

***

# File Manipulation

### See the [File Manipulation](https://github.com/chylex/TweetDuck/wiki/Plugins꞉-4.-File-manipulation) page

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

When modifying the DOM inside `notification.js`, it may take a short amount of time which causes a visible update a split second after a notification is displayed. To remedy that, a plugin can use these functions to insert their own HTML into the notification before it's shown, for example by calling it from `browser.js` after the plugin configuration is loaded.

Each injection has a unique string `key` which identifies it (if the same key is used twice, the old injection will be replaced). Keys are only unique within the context of each individual plugin.

When an injection is applied, the `search` property is used to find where the `html` should be inserted. If `search` is empty, it will count as the beginning of the notification HTML. Note that only the first occurrence will be updated.

To view the HTML structure of the notification contents, see [example.html](https://github.com/chylex/TweetDuck/blob/master/Resources/Scripts/pages/example.html). The contents are placed into a simple generated HTML structure which can be viewed in [TweetNotification.cs](https://github.com/chylex/TweetDuck/blob/master/Core/Notification/TweetNotification.cs#L80).

There is no guarantee on the order of injections (the only guarantee is that injections of each individual plugin will be applied in a single batch). When a plugin is disabled, all of its injections will be removed.

### Examples

```js
$TDP.injectIntoNotificationsBefore(this.$token, "css", "</head>", [
  "<style type='text/css'>",
  ".avatar { border-radius: 0 !important }",
  "</style>"
].join(""));
```