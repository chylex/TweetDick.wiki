# Command Line Arguments
* `-log` enables logging of JavaScript console into a `debug.txt` file in the data folder
* `-datafolder <path>` allows changing the storage folder for configuration and cache
  * If the path is a plain folder name, it will be located in `AppData\Local\<path>`
  * If the path is an absolute path to a folder, the storage folder will be set the exact path (any environment variables such as `%LOCALAPPDATA%` are automatically expanded)
* `-locale <code>` sets the UI and spell check locale (uses a two letter language code)
* `-debugupdates` allows the update system to detect pre-releases

You can apply these manually (by editing the desktop shortcut for example), or right-click anywhere, select **Options -> Advanced**, and click **Restart with Arguments** which opens a dialog where you can configure all of the listed arguments. Clicking **Restart the Program** retains the same arguments TweetDuck was launched with.

# Chromium Arguments
TweetDuck is based on **Chromium Embedded Framework**. To edit arguments used for the browser process, right-click anywhere, select **Options -> Advanced**, and click **Edit CEF Arguments**.

You can find a list of arguments on [peter.sh](http://peter.sh/experiments/chromium-command-line-switches) but keep in mind that none of them are officially supported - some arguments will not have any effect, and some may break TweetDuck. If you want to experiment anyways, type the arguments exactly as you see them on the website, separated by spaces or new lines.

TODO