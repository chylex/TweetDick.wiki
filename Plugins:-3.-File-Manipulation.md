Both `browser.js` and `notification.js` can manipulate with files using the following functions which are defined in the `$TDP` object.

All of them require the plugin's randomly generated token, which can be retrieved using `this.$token`. Any paths can only be relative to the plugin's root folder, otherwise the functions throw an exception.

Each plugin has its own data folder, the contents of which are also saved when exporting profiles. Since version 1.5, the data folder is not the same as the plugin root folder. In order to read files from the root, you can use the alternative `*Root` functions.

The functions return a Promise object, which uses callbacks to process the data and handle exceptions. Call `.then(func)` on the Promise object to add a success callback (function that takes the result), and `.catch(func)` to add an error callback (function that takes an exception object).

***

# Creating / Writing Files
| | |
| --- | :-- |
| Signature | `promise<void> writeFile(token, path, contents)` |
| Since | `1.3.1` |
| | |

Creates or overwrites a file, including any directories on the path that don't exist.

### Examples

```js
$TDP.writeFile(this.$token, "data/hello_world.txt", "Hello World!").then(() => {
  $TD.alert("info", "File was written successfully!");
}).catch(err => {
  $TD.alert("error", "Problem creating or writing file: "+err.message);
});
```

***

# Reading Files
| | |
| --- | :-- |
| Signature | `promise<string> readFile(token, path, cache)` |
| Since | `1.3.1` |
| | |


| | |
| --- | :-- |
| Signature | `promise<string> readFileRoot(token, path)` |
| Since | `1.5` |
| | |

Reads the file contents as a string. Will throw an exception if the file or directory does not exist. The `readFileRoot` version will always use cache.

### Parameters
* **cache** - true to use internal file cache to retrieve the contents without re-reading the file

### Caution
In version `1.3.1`, the function did not have a `cache` parameter, plus caching was broken in general. The issue was fixed in `1.3.2`.

### Examples

```js
$TDP.readFile(this.$token, "data/hello_world.txt", true).then(contents => {
  $TD.alert("info", "File contents: "+contents);
}).catch(err => {
  $TD.alert("error", "Problem reading file: "+err.message);
});
```

***

# Deleting Files
| | |
| --- | :-- |
| Signature | `promise<void> deleteFile(token, path)` |
| Since | `1.3.1` |
| | |

### Examples
```js
$TDP.deleteFile(this.$token, "data/hello_world.txt").then(() => {
  $TD.alert("info", "File was successfully deleted.");
}).catch(err => {
  $TD.alert("error", "Problem deleting file: "+err.message);
});
```

***

# Checking File Existence
| | |
| --- | :-- |
| Signature | `promise<bool> checkFileExists(token, path)` |
| Since | `1.3.3` |
| | |

| | |
| --- | :-- |
| Signature | `promise<bool> checkFileExistsRoot(token, path)` |
| Since | `1.5` |
| | |

### Caution
The function will only throw an exception if the path is invalid. If the file exists but an IO or permission error happens, it will pass `false` to the Promise object instead of triggering the exception.

### Examples
```js
$TDP.checkFileExists(this.$token, "data/hello_world.txt").then(exists => {
  $TD.alert("info", exists ? "File exists!" : "File does not exist!");
}).catch(err => {
  $TD.alert("warning", "Problem checking file's existence: "+err.message);
});
```