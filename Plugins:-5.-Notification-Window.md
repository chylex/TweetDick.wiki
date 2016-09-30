Here is a collection of useful features that can be used in `notification.js` starting from TweetDuck `1.4.1`.

### Mouse Hover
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

### Example Notification
The example notification in **Settings -> Notification** has an extra attribute on the &lt;body&gt; element:

```js
if (document.body.hasAttribute("td-example-notification")){
  // is an example notification
}
```