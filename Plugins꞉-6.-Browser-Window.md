Here is a collection of useful features and tips for `browser.js`.

### Screenshot Exclusion `1.7`
If your plugin adds new elements to tweets and you want to exclude them from screenshots, add the `td-screenshot-remove` class to the parent element. For example:

```html
<div class="td-screenshot-remove">
  <p>My Advanced Tweet Functionality</p>
  <p><a href="#" onclick="...">Do Awesome Stuff</a></p>
</div>
```

TODO: https://github.com/chylex/TweetDuck/commit/225e6b369a0a9f0b2310ee1ec08c65e91ee007d5