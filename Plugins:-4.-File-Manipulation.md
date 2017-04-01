File manipulation uses a special `$TDP` object which communicates with the app. See the [Bridge Object](https://github.com/chylex/TweetDuck/wiki/Plugins:-3.-Bridge-Object) page for more information on how to process the output and handle exceptions.

Each plugin has a **root folder** which contains the metadata, scripts, and any additional files placed there by the developer of the plugin, and a **data folder** which can be used to store settings and state.

The root folder can only be read. The data folder can be both read and written to, and its contents will be saved when the user exports their profile.

All paths have to be relative to the plugin's root or data folder, otherwise the functions throw an exception. The functions will also throw exceptions if the IO operation fails, so it's a good idea to use `.catch(func)` and show the user an error message if that happens.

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