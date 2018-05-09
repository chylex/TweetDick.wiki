Here is a collection of useful features and tips for `notification.js`.

### Mouse Hover `1.4.1`
The &lt;body&gt; element has a `td-hover` class when the notification window is hovered (without needing to be focused). This can be used for CSS animations, for example an element that fades in on hover and then fades out if mouse leaves the window:

```css
#my-element {
  opacity: 0;
  transition: opacity 0.15s ease;
}

.td-hover #my-element {
  opacity: 1;
}
```

### Example Notification `1.4.1`
The example notification in **Settings -> Notification** has an extra attribute on the &lt;body&gt; element:

```js
if (document.body.hasAttribute("td-example-notification")){
  // is an example notification
}
```

### Screenshots `1.8.3`
Since version `1.8.3`, injected HTML (via the [bridge object](https://github.com/chylex/TweetDuck/wiki/Plugins%EA%9E%89-3.-Bridge-Object)) is included in tweet screenshots. The &lt;body&gt; element on these notifications has a `td-screenshot` class you can use in your CSS rules to hide or modify elements in screenshots specifically.

### Theme & Font Size `1.10.2`
The `<html>` element has the same `data-td-theme` and `data-td-font` attributes (with the same values and usage) as in the [browser window](https://github.com/chylex/TweetDuck/wiki/Plugins%EA%9E%89-5.-Browser-window).

### CSS Selector Priority `1.11.1`
The `<html>` element has an ID `#tduck`, which can be used in front of CSS selectors when `!important` is not sufficient.