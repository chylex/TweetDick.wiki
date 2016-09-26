If you want to tweak the way avatars are rounded and how much, right-click anywhere, go to **Settings -> Advanced -> Edit CSS**, and insert one of the presets into both the **Browser** and **Notification** text areas.

You can of course experiment with various numbers, the default value is **10%**.

### Full Circle (Tweeten Style)

```css
.avatar { border-radius: 50% !important }
```

![Full Circle Example Image](http://i.imgur.com/BKYzCeE.png)

### Mild Edge Smoothing

```css
.avatar { border-radius: 2% !important }
```

![Mild Edge Smoothing Example Image](http://i.imgur.com/Dh6iDFx.png)

### Square

```css
.avatar { border-radius: 0 !important }
```

![Square Example Image](http://i.imgur.com/uWdnidq.png)

### Fully Customized
The following example only rounds the top left and bottom right borders, slightly more than they are by default. All four edges must be specified, otherwise the default 10% value will be used for them.

```css
.avatar {
  border-top-left-radius: 25% !important;
  border-top-right-radius: 0% !important;
  border-bottom-right-radius: 25% !important;
  border-bottom-left-radius: 0% !important;
}
```

You can also use the shorthand property for specifying all 4 on a single line (the values go: top left, top right, bottom right, bottom left). For example, this will have the same effect as the previous piece of code:

```css
.avatar { border-radius: 25% 0% 25% 0% !important }
```

If the values are repeating, you can specify just the first two. This will also have the same effect:

```css
.avatar { border-radius: 25% 0% !important }
```

![Mixed Example Image](http://i.imgur.com/PXgtgvi.png)

It is also possible to have values above 50%, which shifts the curve and allows for some interesting shapes. For example, this will create an 'eye' shape:

```css
.avatar { border-radius: 100% 0% 100% 0% !important }
```
![Eye Shape Example Image](http://i.imgur.com/udLC6M0.png)