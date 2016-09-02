If the default 3 settings in TweetDeck don't suit your needs, you can customize the column width by right-clicking anywhere, going to **Settings -> Advanced -> Edit CSS**, and then inserting one of the following presets into the **Browser** text area.

### Fixed Width

Width is measured in pixels. The default width for **Wide** option is 350px, so if you want each column to be for example 450px wide, use the code below.

```
.column {
  width: 450px !important;
}
```

### Dynamic Width

It is also possible to fit an exact amount of columns on your screen regardless of your screen size. This is a little more complicated, but can still be customized very easily - the following code always fits 4 columns on the screen. If you need a different amount, simply change both 4s to another number.

```
.column {
  width: calc((100vw - 205px) / 4 - 8px) !important;
}

.is-condensed .column {
  width: calc((100vw - 55px) / 4 - 8px) !important;
}
```