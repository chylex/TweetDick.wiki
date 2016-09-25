Both `browser.js` and `notification.js` can manipulate with files using the following functions which are defined in the `$TDP` object.

All of them require the plugin's randomly generated token, which can be retrieved using `this.$token`. Any paths can only be relative to the plugin's root folder, otherwise the functions throw an exception.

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

```
$TDP.writeFile(this.$token, "data/hello_world.txt", "Hello World!")
    .catch(err => $TD.alert("error", "Could not create or write into a file: "+err.message));
```

***

# Reading Files
| | |
| --- | :-- |
| Signature | `promise<string> readFile(token, path, cache)` |
| Since | `1.3.1` |
| | |

### Parameters
* **cache** - true to use internal file cache to retrieve the contents without re-reading the file

### Caution
In version `1.3.1`, the function did not have a `cache` parameter, plus caching was broken in general. The issue was fixed in `1.3.2`.

### Examples
TODO

***

# Deleting Files
| | |
| --- | :-- |
| Signature | `promise<void> deleteFile(token, path)` |
| Since | `1.3.1` |
| | |

### Examples
TODO

***

# Checking File Existence
| | |
| --- | :-- |
| Signature | `promise<bool> checkFileExists(token, path)` |
| Since | `1.3.3` |
| | |

### Caution
The function will only throw an exception if the path is invalid. If the file exists but an IO or permission error happens, it will pass `false` to the Promise object instead of triggering the exception.

### Examples
TODO

***


This page will be written soon, in the meantime you can look at an example picture of file access in plugins:

![](https://pbs.twimg.com/media/CoJ09CIXEAAqTKv.jpg)

All file accesses are cached, there will be a way to force an uncached read in a future update (there was supposed to be one in the first place, but I just realized the code is not implemented after releasing).