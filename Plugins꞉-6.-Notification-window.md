Here is a collection of useful features and tips for `notification.js`.

### Theme & Font Size `1.10.2`
The `<html>` element has the same `data-td-theme` and `data-td-font` attributes (with the same values and usage) as in the [browser window](https://github.com/chylex/TweetDuck/wiki/Plugins%EA%9E%89-5.-Browser-window#theme-181--font-size-1102).

### CSS Selector Priority `1.11.1`
The `<html>` element has an ID `#tduck`, which can be used at the start of CSS selectors when `!important` is not sufficient.

### Body Classes
The `<body>` element has one or more classes:

* `td-hover` `1.4.1`
  * Present if the window is hovered (it may not be focused, so mouse events would not work)
* `td-screenshot` `1.8.3`
  * Since this version, [injected HTML](https://github.com/chylex/TweetDuck/wiki/Plugins%EA%9E%89-3.-Bridge-object#injecting-html-into-notifications) is included in tweet screenshots
  * The class is intended to modify or hide elements in screenshots
  * While the width of a screenshot is the same as the width of its source column, the height is calculated after all injections are applied
* `td-notification` `1.13.3`
  * The opposite of `td-screenshot`; use this for elements which should only be modified or hidden if they're not in a screenshot
* `td-example` `1.16`
  * Present for the example notification, which is displayed in **Options -> Notifications**
  * In previous versions, this was signified by a `td-example-notification` attribute on the `<body>` element

#### Example

```css
#td-skip {
  opacity: 0;
  transition: opacity 0.15s ease;
}

.td-hover #td-skip {
  opacity: 1;
}

.td-example #td-skip {
  display: none;
}

.td-notification .js-quote-detail .media-size-medium {
  height: calc(100vh - 28px) !important;
}
```