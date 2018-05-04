This page contains a list of some external MkDocs plugins.

## [markdownextra](https://github.com/rosscdh/mkdocs-markdownextradata-plugin)
*author:* Ross Crawford-d'Heureuse (github/rosscdh)

Injects `mkdocs.yml->extra: *` variables into your markdown documents. Very powerful for things like `{{ client.name }}` or `<a href="{{ client.website }}"><img alt="{{ client.logo.alt }}" src="{{ client.logo.src }}" /></a>` in your markdown and not in the theme template.html files.

## [Hello Dolly]()

A very basic MkDocs plugin which substitutes every occurrence of `{{dolly}}` in your documents with random lyrics from the song "Hello Dolly!".