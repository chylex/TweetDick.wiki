Here is a collection of useful features and tips for `browser.js`.

### Theme `1.8.1`
You can easily detect the current TweetDeck theme from the `data-td-theme` attribute on the `<html>` element. The values can be `light`, `dark`, or another value a plugin may insert into it.

The intended use is to make CSS creation easier. Here is an example that changes a color based on the theme:

```js
this.css = window.TDPF_createCustomStyle(this);
this.css.insert(`

html[data-td-theme='dark'] .quoted-tweet .td-timeline-poll {
  color: #e1e8ed;
}

`);
```

You can also check the value using JavaScript. Keep in mind that the attribute will only be available after TweetDeck has loaded, so the following code should only be used inside your plugin's `ready()` method!

```js
var currentTheme = document.documentElement.getAttribute("data-td-theme");
```

### Font Size `1.10.2`
Similarly to theme, the font size can be detected using `data-td-font` attribute on the `<html>` element. The values can be `smallest`, `small`, `medium`, `large`, `largest`, or another value a plugin may insert into it.

Note that when using custom font size, the value will be `largest` when 16px or higher, or `smallest` when 12px or below (or when an invalid value is provided).

### Screenshot Exclusion `1.7`
If your plugin adds new elements to tweets and you want to exclude them from screenshots, add the `td-screenshot-remove` class to the parent element. For example:

```html
<div class="td-screenshot-remove">
  <p>My Advanced Tweet Functionality</p>
  <p><a href="#" onclick="...">Do Awesome Stuff</a></p>
</div>
```

### CSS Selector Priority `1.11.1`
The `<html>` element has an ID `#tduck`, which can be used in front of CSS selectors when `!important` is not sufficient.