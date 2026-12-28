Import the module in the site's configuration, and have the pages render the `head/css` partial of [module-css-bundler](https://github.com/faetools/module-css-bundler) in their head, as the [example site](exampleSite/layouts/_default/baseof.html) does:

```yaml
module:
  imports:
    - path: github.com/faetools/module-color
```

The `color` shortcode wraps its Markdown in an element with a class:

```go-html-template
{{< color mark red >}}This is a red paragraph.{{< /color >}}
```

The element is `mark` for words and `p` for a paragraph. The classes are `gray`, `brown`, `orange`, `yellow`, `teal`, which is Notion's green, `blue`, `purple`, `pink` and `red`, and the same with `_background`, as in `red_background`.

To nest one color in another, the site must let Markdown keep raw HTML, because
the inner color reaches the outer one as HTML:

```yaml
markup:
  goldmark:
    renderer:
      unsafe: true
```
