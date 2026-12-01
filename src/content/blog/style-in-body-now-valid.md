---
pubDate: 'Dec 01 2026'
title: "style in body is now valid HTML"
heroImage: "/style-in-body.png"
description: But only when you use scope... 
---

The [HTML validator](https://validator.w3.org) was recently updated. It is now valid to include a `<style>` element inside the `<body>` rather than the `<head>` - albeit only when meeting certain conditions. While this has always worked in browsers, until recently it was not technically valid.

Here are the rules for using `<style>` inside of `<body>`:

- The `style` element must be the first child of its parent.
- All rules inside the `style` element must be inside a `@scope` rule. 

The following is valid:

```html
<body>
<div>
    <style>
        @scope {
            h1 {
            color: yellowgreen;
        }
        }
    </style>
    <h1>Testing</h1>
</div>
</body>
```

The following is invalid, for several reasons:

```html
<body>
<div>
    <h1>Testing</h1>
<style>
    h1 {
        color: yellowgreen;
    }
</style>
</div>
</body>
```
