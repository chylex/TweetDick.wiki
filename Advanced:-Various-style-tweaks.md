Here is a collection of various simple style tweaks to customize your TweetDuck design. You can copy and paste these into one of the sections in **Settings -> Advanced -> Edit CSS**.

### Scrollbars Without Rounded Borders
For use in the **Browser** section in case you want smaller scrollbars with sharp edges, just like the one you can see in Notification window.

```css
.scroll-styled-v::-webkit-scrollbar { width: 8px }
.scroll-styled-h::-webkit-scrollbar { height: 8px }
.scroll-styled-v::-webkit-scrollbar-thumb { border-radius: 0 }
.scroll-styled-h::-webkit-scrollbar-thumb { border-radius: 0 }
```