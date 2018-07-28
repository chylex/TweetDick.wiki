## Windows 7 and newer

TweetDuck is primarily developed and tested on Windows 7 and 10. If you're experiencing any issues, please check the [troubleshooting page](https://github.com/chylex/TweetDuck/wiki/Troubleshooting) and the [list of active issues](https://github.com/chylex/TweetDuck/issues), before you [create a new issue](https://github.com/chylex/TweetDuck/issues/new).

.NET Framework 4.5.2 or newer is required. You may need to install it manually on Windows 7 or 8, the installer will provide you with a download link if necessary.

## Windows XP & Vista

[Release 1.3.3](https://github.com/chylex/TweetDuck/releases/download/1.3.3/TweetDuck.exe) from September 2016 is the last version to support Windows XP and Vista. This is due to both Google and Microsoft dropping support for these systems in frameworks and libraries TweetDuck uses.

You may still install this version of TweetDuck, however you will not receive any support. Install version 1.3.3 from the link above, and [.NET Framework 4.0](https://docs.microsoft.com/en-us/dotnet/framework/install/on-windows-xp) if necessary. After opening the app, you will most likely see a white screen, in which case you need to perform additional steps:
1. Right-click the white screen
2. Navigate to **Settings** -> **Advanced**
3. Click **Edit CEF Arguments** and type in `--ignore-certificate-errors`
4. Click **Apply** and restart the app
5. You should now see TweetDeck, however most features such as notifications or plugins will no longer work

**This will effectively disable HTTPS,** exposing you to a risk of attackers stealing your account on insecure networks, for example when using public Wi-Fi or fishy internet providers.

## Linux, Mac

There are plans to develop a modified version of TweetDuck for Linux and Mac, however due to the required effort of rewriting substantial parts of the program, it won't come anytime soon. If there is interest in funding the development, please let me know [@TryMyAwesomeApp](https://twitter.com/TryMyAwesomeApp).