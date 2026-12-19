# module-color

The `color` shortcode wraps its Markdown in an element with a class:

```go-html-template
{{< color mark red >}}This is a red paragraph.{{< /color >}}
```

To nest one color in another, the site must let Markdown keep raw HTML, because
the inner color reaches the outer one as HTML:

```yaml
markup:
  goldmark:
    renderer:
      unsafe: true
```
