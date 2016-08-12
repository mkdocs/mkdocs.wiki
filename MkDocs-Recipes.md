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