Each TweetDeck column can be configured to have [desktop](#desktop-notifications) or [sound](#sound-notifications) notifications. When a new column is created, all notifications for that column are disabled. In order to turn them on, click the 'two sliders' icon on top of the column, expand the **Preferences** section, and tick **Enable sound** and/or **Enable desktop notifications**.

### Mute Notifications

If you want to temporarily mute all notifications, you can right-click anywhere in the browser or on the [system tray](https://github.com/chylex/TweetDuck/wiki/Documentation%EA%9E%89-1.-User-Interface#system-tray) icon, and select **Mute notifications**. The option persists when you restart TweetDuck.

Desktop notifications are still queued up in the background while TweetDuck is running, and will be displayed once notifications are unmuted again.

# Desktop Notifications
Desktop/popup notifications are very similar to those of the discontinued TweetDeck client. When a new tweet comes in, a small notification window is displayed with the tweet and a timer indicated by a blue bar on the bottom. Once the bar fills up, the next tweet is displayed or the notification disappears if there are no more tweets.

Many aspects of desktop notifications can be configured by right-clicking anywhere, and selecting **Options -> Notifications**. This will also display an *example notification* where you can immediately see the changes. You can configure:

#### General
* **Display Column Name**
  * Includes type of the column in the window title (for example: `TweetDuck - Home`)
* **Show Media Previews**
  * Displays images and thumbnails in the notification
  * Sensitive media will only be displayed if you turn on *Display media that may contain sensitive content* in your TweetDeck settings
  * When disabled, the notification lists *badges* that describe the media in the tweet
* **Skip On Link Click**
  * Closes the notification (or skips to the next tweet if available) when you click a link in the notification
* **Non-Intrusive Popups**
  * Prevents notifications from appearing when you're actively using the computer and the notification window would appear above the cursor, to prevent accidental clicks
* **Pause When Idle**
  * Sets how much time the computer has to be idle for notifications to be paused; once paused, notifications will resume once you become active (move the mouse or press a key)

#### Timer
* **Display Notification Timer**
  * Toggles the blue timer bar on the bottom
* **Timer Counts Down**
  * If the timer bar is enabled, it drains instead of filling up
* **Duration**
  * Changes how long notifications display for, using *milliseconds per character* units to make tweets with lots of text display for longer amounts of time
  * Use the timer bar to judge whether you have enough time to comfortably read the example notification

#### Location & Size
* **Location**
  * **4 presets** for corners of the screen, a monitor selection for multi-monitor setups, and a distance from the edge
  * **Custom** lets you manually drag the window
  * Note that unless **Custom** is ticked, the notification window cannot be normally moved; if the window obstructs something behind it, you can **temporarily** move it by holding `Alt` and dragging it, and the window will return to its original location after you close it or middle-click the title bar
* **Size**
  * **Auto** adjusts the window size based on your font size, zoom level, and screen DPI
  * **Custom** lets you manually resize the window
* **Scroll Speed**
  * Changes the scroll bar speed to a percentage value between 25% and 200%

### Context Menu
Right-click the notification window to display the following options:
* **View detail**
  * Expands the tweet in its column, and brings the browser into focus
* **Skip tweet**
  * Displays the next notification, or closes the window if there aren't any notifications left
* **Freeze**
  * Pauses or unpauses the timer
* **Copy tweet address** / **Copy quoted tweet address**
  * Copies the appropriate link to clipboard

When clicking links, images, or user accounts, additional context menu items are available just like in the [browser](https://github.com/chylex/TweetDuck/wiki/Documentation%EA%9E%89-1.-User-Interface#context-menu).

### Tips & Tricks
* If the notification has a scroll bar, you can use the scroll wheel without clicking the window
* If your mouse supports extra buttons, you can use them over the notification window:
  * Press **forward** to skip the current notification
  * Press **back** to close the window
* When the notification window is focused, you can also use the following keys:
  * Press **Enter** to skip the current notification
  * Press **Escape** to close the window
  * Press **Space** to pause/unpause the timer

# Sound Notifications
TweetDeck has a default sound effect, but you can set a custom one by right-clicking anywhere, selecting **Options -> Sounds**, and clicking **Browse...** which opens a dialog to select the sound file. You can then set the volume of the sound notification, and click **Play** to test it. Clicking **Reset** will revert back to the default sound effect.

> Windows Media Player is required to support file formats such as `mp3`, `wma`, `midi`, `aif`, and many others. If Windows Media Player is not installed, TweetDuck can only play basic `wav` files and cannot change the volume. You can test whether the file can be played using the **Play** button.