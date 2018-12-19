This page contains a list of some external MkDocs plugins.

## [markdownextradata](https://github.com/rosscdh/mkdocs-markdownextradata-plugin)
*author:* Ross Crawford-d'Heureuse (github/rosscdh)

Injects `mkdocs.yml->extra: *` variables into your markdown documents. Very powerful for things like `{{ client.name }}` or `<a href="{{ client.website }}"><img alt="{{ client.logo.alt }}" src="{{ client.logo.src }}" /></a>` in your markdown and not in the theme template.html files.

## [macros](https://github.com/fralau/mkdocs_macros_plugin)

*Expands on the excellent idea of markdownextradata plugin by @github/rosscdh*

Brings the power of [jinja2](http://jinja.pocoo.org/docs/2.10/) to the markdown pages of a MkDocs website.
 
Injects variables and macros into markdown pages, e.g. `{{ name }}`, `{{ client.website }}`, `{{ price(item, quantity) }}`. You can define the variables in `mkdocs.yml->extra`, and write your own macros as python functions in a `main.py` file in the website's files. Macros can be used to define your own extensions to markdown, e.g. ``{{ button('Download', 'your_url') }}``. Jinja2 variable declarations and constructs can be used within a page.

This plugin is under development, but it is tested and it should probably work for you.

## [htmlproofer](https://github.com/manuzhang/mkdocs-htmlproofer-plugin)
*author:* Manu Zhang

This plugin validates URL in rendered html files.

## [Hello Dolly]()

A very basic MkDocs plugin which substitutes every occurrence of `{{dolly}}` in your documents with random lyrics from the song "Hello Dolly!".

## [Apache Cordova](https://gitlab.com/lramage94/mkdocs-cordova-plugin)
*author:* Lucas Ramage

Deploy documentation to any mobile device via Apache Cordova.

This plugin is under development, but it is tested and it should probably work for you.

## [git-revision-date](https://github.com/zhaoterryy/mkdocs-git-revision-date-plugin)

A very simple plugin that uses git to fetch the last revision date per markdown file.

## [git-committers](https://github.com/byrnereese/mkdocs-git-committers-plugin)

A plugin for displaying a list of committers associated with a file, as well as the last time the file was edited.

## [minify](https://github.com/byrnereese/mkdocs-minify-plugin)

A plugin for minifying a page's HTML just prior to being written to disk.

