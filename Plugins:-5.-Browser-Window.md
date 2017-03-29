Here is a collection of useful features that can be used in `browser.js` starting from TweetDuck `1.7`.

### Screenshot Exclusion
If your plugin adds new elements to tweets and you want to exclude them from screenshots, add the `td-screenshot-remove` class to the parent element. For example:

```html
<div class="td-screenshot-remove">
  <p>My Advanced Tweet Functionality</p>
  <p><a href="#" onclick="...">Do Awesome Stuff</a></p>
</div>
```