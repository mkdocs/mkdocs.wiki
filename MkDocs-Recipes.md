A collection of user submitted snippets to customize your MkDocs site in various ways. Please add your own.

## Dark Theme Syntax Higlighting

Submitted by @grbd in [#821](https://github.com/mkdocs/mkdocs/issues/821).

> First create a css file to remove the border and make the background transparent for code blocks, this is needed for dark themes.

> **docs\css\highlight-fix.css**

>     pre {
>       background-color: transparent;
>       border: none;
>     }
> 
>     code {
>       background-color: transparent;
>     }

> Next edit **mkdocs.yml** to add a section to tweak the css

>     extra_css:
>         - css/highlight-fix.css

> To use custom highting themes grab the css of one you like from https://highlightjs.org/static/demo/ (for example Atelier Cave Dark for a dark theme) paste it into a file such as **highlight-custom.css**

> Then also add this to the extra_css section

>     extra_css:
>         - css/highlight-fix.css
>         - css/highlight-custom.css

## Replace JavaScript code highlighting with Pygments

See [#1019](https://github.com/mkdocs/mkdocs/issues/1019). **TODO:** Flesh this out...

## Add Support for Checkbox Lists

As suggest in [#748](https://github.com/mkdocs/mkdocs/issues/748)

Install the Pymdown [Tasklist Extension](http://facelessuser.github.io/pymdown-extensions/extensions/tasklist/)

```bash
pip install pymdown-extensions
```

Enable the extension in your `mkdown.yml` config file:

```yaml
markdown_extensions:
    - pymdownx.tasklist
```

Add some CSS to style your task lists by creating a `css/custom.css` file:

```CSS
.task-list-item {
  list-style-type: none;
}

.task-list-item input {
  margin: 0 4px 0.25em -20px;
  vertical-align: middle;
}
```

And add that file to your `mkdocs.yml` config file:

```
extra_css:
    - css/custom.css
```