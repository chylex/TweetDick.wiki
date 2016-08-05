This page will be written soon, in the meantime you can look at an example picture of file access in plugins:

![](https://pbs.twimg.com/media/CoJ09CIXEAAqTKv.jpg)

All file accesses are cached, if you want to force an uncached read, use `$TDP.readFile(this.$token, <path>, false)`.