Both `browser.js` and `notification.js` can use the following functions which are defined in the `window` object.

All of them require the plugin object (`this`) as the first parameter, and are called by invoking `window.TDPF_<functionName>`.

***

# loadConfigurationFile
| | |
| --- | :-- |
| Signature | `void TDPF_loadConfigurationFile(pluginObject, fileNameUser, fileNameDefault, onSuccess, onDefault)` |
| Since | `1.3.3` |
| | |

Reads a JavaScript object from a file, usually used to read user configuration.

### Parameters
* **fileNameUser** - path to the user configuration file, should be same as **[configfile]** in `.meta`
* **fileNameDefault** - path to the default configuration file, should be same as **[configdefault]** in `.meta`
* **onSuccess** - function that takes the read JavaScript object
* **onFailure** (optional) - function that takes an exception object or a string with an error message if the process failed; should return true to prevent default error handling, which displays an alert window to the user

### Example
This is an example from the *reply-account* plugin.

```js
var configuration = { defaultAccount: "#preferred" };

window.TDPF_loadConfigurationFile(this, "configuration.js", "configuration.default.js", obj => configuration = obj);
```

***

# createCustomStyle
| | |
| --- | :-- |
| Signature | `object TDPF_createCustomStyle(pluginObject)` |
| Since | `1.4.1` |
| | |

Creates a new \<style\> element on the page, and returns an object with the following properties:
* **element** - variable containing the HTMLElement object
* **insert(rule)** - function that takes a CSS-formatted string and inserts it into the style element
* **remove()** - function that removes the style element, use when the plugin is disabled

### Example
Taken from the official *design-revert* plugin

```js
enabled(){
  this.css = window.TDPF_createCustomStyle(this);
  this.css.insert(".tweet-actions { float: right !important; width: auto !important; }");
  this.css.insert(".tweet-action { opacity: 0; }");
  this.css.insert(".is-favorite .tweet-action, .is-retweet .tweet-action { opacity: 0.5; visibility: visible !important; }");
  this.css.insert(".tweet:hover .tweet-action, .is-favorite .tweet-action[rel='favorite'], .is-retweet .tweet-action[rel='retweet'] { opacity: 1; visibility: visible !important; }");
  this.css.insert(".tweet-actions > li:nth-child(4) { margin-right: 2px !important; }");
}

disabled(){
  this.css.remove();
}
```