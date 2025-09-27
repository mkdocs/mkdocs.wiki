The list of MkDocs plugins has moved:
### &rarr; [Best of MkDocs](https://github.com/mkdocs/best-of-mkdocs) &larr;

---

<details><summary></summary>

This page contains a list of some 3rd-party MkDocs plugins, organized in the following categories:

<!-- A header list (TOC) has been added to the menu. But it's so long, soleaving this list -->

[⚙️ Site management](#site-management)  
[💬 Internationalization & localization](#internationalization--localization)  
[🧭 Navigation & page building](#navigation--page-building)  
[🔍 Search & tables of content](#search--tables-of-content)  
[🔗 Links & references](#links--references)  
[🖌️ HTML processing & CSS styling](#html-processing--css-styling)  
[📝 Code execution, variables & templating](#code-execution-variables--templating)  
[📁 Reusing content, snippets & includes](#reusing-content-snippets--includes)  
[:octocat: Git repos & info](#git-repos--info)  
[💻 API documentation building](#api-documentation-building)  
[📜 Authoring](#authoring)  
[📄 PDF & site conversion](#pdf--site-conversion)  
[📖 Blogging](#blogging)  
[🌐 Web services](#web-services)  
[📚 Citations & bibliography](#citations--bibliography)  
[🖼️ Images, Tables, Charts & Graphs](#images-tables-charts--graphs)  
[➕ Other](#other)  
[✔️ Example & custom plugins](#example--custom-plugins)  

- Read about [using plugins](https://www.mkdocs.org/user-guide/configuration/#plugins)
- If you find a plugin that is not listed here, [contribute to this page](#contributing-to-this-page)
- Check [Additional resources](#additional-resources) for more plugins
- This list is also available as a [best-of list for MkDocs](https://github.com/pawamoy/best-of-mkdocs)

## Site management

### [mkdocs-multirepo-plugin](https://github.com/jdoiro3/mkdocs-multirepo-plugin) 
[![Readme Card](https://github-readme-stats.vercel.app/api/pin/?username=jdoiro3&repo=mkdocs-multirepo-plugin)](https://github.com/jdoiro3/mkdocs-multirepo-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-multirepo-plugin?style=plastic">

- author: Joseph Doiron [jdoiro3](https://github.com/jdoiro3)
- links: [PyPI](https://pypi.org/project/mkdocs-monorepo-plugin/) | [Github](https://github.com/jdoiro3/mkdocs-multirepo-plugin)
- installation: `pip install mkdocs-multirepo-plugin`

### [monorepo](https://github.com/spotify/mkdocs-monorepo-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-monorepo-plugin">

Build multiple documentation in a single Mkdocs. Designed for large codebases.

This plugin enables you to build multiple sets of documentation in a single Mkdocs. It is designed to address writing documentation in Spotify’s largest and most business-critical codebases (typically monoliths or monorepos).

- **Support for multiple `docs/` folders in Mkdocs.** Having a single `docs/` folder in a large codebase is hard to maintain. Who owns which documentation? What code is it associated with? Bringing docs closer to the associated code enables you to update them better, as well as leverage folder-based features such as [GitHub Codeowners].

- **Support for multiple navigations.** In Spotify, large repositories typically are split up by multiple owners. These are split by folders. By introducing multiple `mkdocs.yml` files along with multiple `docs/` folder, each team can take ownership of their own navigation. This plugin then intelligently merges of the documentation together into a single repository.

- **Support across multiple repositories.** Using [Git Submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules) it is possible to merge documentation across multiple repositories into a single codebase dynamically.

- **The same great Mkdocs developer experience.** It is possible to run `mkdocs serve` in the root to merge all of your documentation together, or in a subfolder to build specific documentation. Autoreload still works as usual. No more using [symlinks](https://devdojo.com/tutorials/what-is-a-symlink**)!

> **Note: This plugin is in beta.** Whilst it is not expected to significantly change in functionality, it may not yet be fully compatible with other Mkdocs configuration and thus may break with some advanced configurations. Once these have been resolved and all bugs have been ironed out, we will move this to a stable release.

- author: Spotify [spotify](https://github.com/spotify)
- links: [PyPI](https://pypi.org/project/mkdocs-monorepo-plugin/) \| [Github](https://github.com/spotify/mkdocs-monorepo-plugin) \| [Docs](https://spotify.github.io/mkdocs-monorepo-plugin/) \| [Demo](https://spotify.github.io/mkdocs-monorepo-plugin/monorepo-example/) \| [Blog Post](https://labs.spotify.com/2019/10/01/solving-documentation-for-monoliths-and-monorepos/)
- installation: `pip install mkdocs-monorepo-plugin`

### [multirepo](https://github.com/wilhelmer/mkdocs-multirepo)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-multirepo">

A bit like [monorepo](https://github.com/mkdocs/mkdocs/wiki/MkDocs-Plugins#monorepo), but keeps MkDocs projects separate.

This CLI tool allows you to build multiple MkDocs documentation projects and generate a landing page for them.

Unlike monorepo, multirepo doesn't merge projects into one.

Instead, multirepo adds the MkDocs projects as Git submodules, builds them individually, and generates an HTML landing page based on a template file.

- author: [wilhelmer](https://github.com/wilhelmer)
- links: [PyPI](https://pypi.org/project/mkdocs-multirepo/) \| [GitHub](https://github.com/wilhelmer/mkdocs-multirepo) \| [Docs](https://github.com/wilhelmer/mkdocs-multirepo/blob/master/README.md) \| [Demo](https://github.com/wilhelmer/mkdocs-multirepo/tree/master/mkdocs_multirepo/demo)
- installation: `pip install mkdocs-multirepo`

### [mkdocs-yamp](https://github.com/boozallen/mkdocs-yamp-plugin) 

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-yamp?style=plastic">

Yet Another Multirepo Plugin is another take on how to aggregate content from multiple source code repositories.

Through `mkdocs-yamp`, users can define a list of repositories that are cloned into a local directory within the docs directory, allowing them to reference markdown files in arbitrary locations within the navigational page tree.

- author: Steven Terrana [steven-terrana](https://github.com/steven-terrana)
- links: [PyPI](https://pypi.org/project/mkdocs-yamp/) | [Github](https://github.com/boozallen/mkdocs-yamp-plugin)
- installation: `pip install mkdocs-yamp`

### [subsite](https://github.com/inuits/mkdocs-subsite)

Lets you integrate standalone MkDocs git submodules into a main repo.

- author: Jakub Zárybnický [inuits](https://github.com/inuits)
- links: [GitHub](https://github.com/inuits/mkdocs-subsite) \| [Docs](https://github.com/inuits/mkdocs-subsite/blob/master/README.md)
- installation: `pip install git+https://github.com/inuits/mkdocs-subsite`

### [multiple](https://github.com/experimaestro/mkdocs-multiple)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-multiple">

Allows to merge mkdocs documentations dynamically

- author: [experimaestro](https://github.com/experimaestro)
- links: [GitHub](https://github.com/experimaestro/mkdocs-multiple) \| [Docs](https://github.com/experimaestro/mkdocs-multiple/blob/master/README.md)
- installation: `pip install mkdocs-multiple`



### [simple](https://github.com/athackst/mkdocs-simple-plugin) (mkdocs-simple-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-simple-plugin">

Lets you build a doc site from markdown files and comments interspersed within your code.  With this plugin, documentation files no longer need to be relegated to a dedicated `docs` folder.  They can live alongside -- or within -- your source code.

**Support for navigation** You can specify the navigation paths and titles for the documentation within your code, the same way you normally would with mkdocs.  Simply consider the location of the mkdocs.yml file as the root of your site.

**Autoreload** Auto-reload works on any file that was previously generated by this plugin.

**Auto-generate configuration** Includes helper program `mkdocs_simple_gen` to automatically generate configuration file.

**Docker integration** Create a local mkdocs site in any directory.  

- author: Allison Thackston [athackst](https://github.com/athackst)
- links: [PyPI](https://pypi.org/project/mkdocs-simple-plugin/) | [Github](https://github.com/athackst/mkdocs-simple-plugin) | [Docs](https://athackst.github.io/mkdocs-simple-plugin) | [Docker](https://hub.docker.com/repository/docker/athackst/mkdocs-simple-plugin)
- installation: `pip install mkdocs-simple-plugin`

### [semiliterate](https://code.studioinfinity.org/glen/mkdocs-semiliterate) (mkdocs-semiliterate)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-semiliterate">

Extends Allison Thackston's [simple](https://athackst.github.io/mkdocs-simple-plugin) with easy content inclusion from one file into another. With this addition and a couple of other tweaks, aims to provide a comfortable and reasonably complete environment for a "semiliterate" programming and documentation style. 

- author: [Glen Whitney](http://studioinfinity.org)
- links: [PyPI](https://pypi.org/project/mkdocs-semiliterate/) | [Source](https://code.studioinfinity.org/glen/mkdocs-semiliterate) | [Docs](http://studioinfinity.org/semiliterate)
- installation: `pip install mkdocs-semiliterate`

### [mkdocs-versioning](https://github.com/zayd62/mkdocs-versioning)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-versioning">

Lets you build different versions of documentation. For example, a newer versions of some software may work differently from an older version and it is important that users of an older version of the software reads the appropriate version of the documentation in order to ensure that the user has the correct information and uses the software appropriately.

- author: Zayd Patel [zayd62](https://github.com/zayd62)
- links: [PyPI](https://pypi.org/project/mkdocs-versioning/) \| [Github](https://github.com/zayd62/mkdocs-versioning) \| [Docs](https://zayd62.github.io/mkdocs-versioning/)
- installation: `pip install mkdocs-versioning`

### [mike](https://github.com/jimporter/mike)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mike">

Although not _technically_ a mkdocs plugin, it should be listed here. `mike` is a Python utility to easily deploy multiple versions of your MkDocs-powered docs to a Git branch, suitable for deploying to Github via `gh-pages`. Supported by `mkdocs-material` (see [versioning](https://squidfunk.github.io/mkdocs-material/setup/setting-up-versioning/#versioning)).

- author: Jim Porter [jimporter](https://github.com/jimporter)
- links: [PyPI](https://pypi.org/project/mike/) \| [Github](https://github.com/jimporter/mike)
- installation: `pip install mike`

### [mkdocs-new-features-notifier](https://pypi.org/project/mkdocs-new-features-notifier/)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-new-features-notifier">

Lets you notify users of new features in your product. It does this by identifying new documentation files, and having these listed under a blinking navigation entry.

- author: Kevin Obuya [Obuya](https://github.com/obuya)
- links: [PyPI](https://pypi.org/project/mkdocs-new-features-notifier/) | [Github](https://github.com/obuya/mkdocs-new-features-notifier) | [Docs](https://github.com/obuya/mkdocs-new-features-notifier/blob/master/README.md)
- installation: `pip install mkdocs-new-features-notifier`

### [progress](https://github.com/rdilweb/mkdocs-plugin-progress)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-plugin-progress">

Outputs real-time updates from the build to the console.

- author: [Reece Dunham](https://rdil.rocks/)
- links: [GitHub](https://github.com/rdilweb/mkdocs-plugin-progress) \| [Docs](https://docs.rdil.rocks/libraries/mkdocs-plugin-progress/)
- installation: `pip install mkdocs-plugin-progress`

## Internationalization & localization

### [multilang](https://pypi.org/project/mkdocs-multilang/)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-multilang">

Serving locale-dependent pages. _No documentation at this point_.

- author: Avente LLC
- links: [PyPI](https://pypi.org/project/mkdocs-multilang/)
- installation: `pip install mkdocs-multilang`

### [image-localization](https://pypi.org/project/mkdocs-image-localization/)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-image-localization">

Serving locale-dependent images. _No documentation at this point_.

- author: Avente LLC
- links: [PyPI](https://pypi.org/project/mkdocs-image-localization/)
- installation: `pip install mkdocs-image-localization`

### [i18n](https://pypi.org/project/mkdocs-i18n)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-i18n">

It adds links to translated pages for each page. It also hides other languages page links of navigation menu if there is a translation for current page language.

- links: [PyPI](https://pypi.org/project/mkdocs-i18n/) | [GitLab](https://gitlab.com/mkdocs-i18n/mkdocs-i18n) | [Demo](https://mkdocs-i18n.gitlab.io/mkdocs-i18n/)

- installation: `pip install mkdocs-i18n`

### [static-i18n](https://pypi.org/project/mkdocs-static-i18n)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-static-i18n">

*An MkDocs plugin that helps you support multiple language versions of your site / documentation.*


This plugin is made to be as simple as possible and will generate a default version of your website + one per configured language on the `<language>/` path.

- the `default` version will use any `.md` documentation file first and fallback to any `.<default_language>.md` file found
- the `/<language>` language versions will use any `.<language>.md` documentation file first and fallback to any `.<default_language>.md` file before fallbacking to any default `.md` file found

Since demonstrations are better than words, check the demo link below!

- author: [ultrabug](https://github.com/ultrabug)
- links: [PyPI](https://pypi.org/project/mkdocs-static-i18n/) | [Github](https://github.com/ultrabug/mkdocs-static-i18n) | [Demo](https://ultrabug.github.io/mkdocs-static-i18n/)
- installation: `pip install mkdocs-static-i18n`

### [mkdocs-mdpo](https://pypi.org/project/mkdocs-mdpo-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-mdpo-plugin">

*An MkDocs plugin for translate your site to multiple language versions using PO files.*

This plugin is build in top of [mdpo](https://mdpo.readthedocs.io/), allowing to parse a lot range of extensions texts updating PO files directly. Has compatibility with `mkdocs-material` and supports a lot of options to configure the process. You can even [translate codeblocks](https://mdpo.readthedocs.io/en/master/commands.html#code-blocks-extraction), check the demo link below!

- author: [mondeja](https://github.com/mondeja)
- links: [PyPI](https://pypi.org/project/mkdocs-mdpo-plugin/) | [Github](https://github.com/mondeja/mkdocs-mdpo-plugin) | [Demo](https://mondeja.github.io/mkdocs-mdpo-plugin/)
- installation: `pip install mkdocs-mdpo-plugin`

## Navigation & page building

### [file-filter](https://github.com/DariuszPorowski/mkdocs-file-filter-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-file-filter-plugin">

`mkdocs-file-filter-plugin` allows you to exclude/include files using Unix-style wildcards (`globs`), regular expressions (`regexes`), `.mkdocsignore` (gitignore-style file), or Markdown/FrontMatter `tags` (or custom property) metadata. In addition, it supports navigation filtering (`nav:`) based on excludes and external config files with patterns/rules that can be injected based on environmental variables to serve outputs based on different environments, audiences, etc.

- author: Dariusz Porowski [DariuszPorowski](https://github.com/DariuszPorowski)
- links: [PyPI](https://pypi.org/project/mkdocs-file-filter-plugin) | [Github](https://github.com/DariuszPorowski/mkdocs-file-filter-plugin) | [Docs](https://github.com/DariuszPorowski/mkdocs-file-filter-plugin/blob/main/README.md)
- installation: `pip install mkdocs-file-filter-plugin`

### [exclude](https://github.com/apenwarr/mkdocs-exclude)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-exclude">

Lets you exclude arbitrary file paths and patterns from the input. Normally, mkdocs will include every file in the docs directory in the output, which is not always what you want.

- author: [apenwarr](https://github.com/apenwarr)
- links: [GitHub](https://github.com/apenwarr/mkdocs-exclude) \| [Docs](https://github.com/apenwarr/mkdocs-exclude/blob/master/README.md)
- installation: `pip install mkdocs-exclude`

### [select-files](https://github.com/supcik/mkdocs-select-files)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-select-files">

Filters out files (pages) using a parametrized regular expression.

- author: Jacques Supcik [supcik](https://github.com/supcik)
- links: [PyPI](https://pypi.org/project/mkdocs-select-files/) \| [Github](https://github.com/supcik/mkdocs-select-files) \| [Docs](https://github.com/supcik/mkdocs-select-files/blob/master/README.md)
- installation: `pip install mkdocs-select-files`

### [awesome-pages](https://github.com/lukasgeiter/mkdocs-awesome-pages-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-awesome-pages-plugin">

Simplifies configuring page titles and their order. Allows you to customize how your pages show up the navigation of your MkDocs without having to configure the full structure in your `mkdocs.yml`. It gives you detailed control using a small configuration file directly placed in the relevant directory of your documentation.

> **Note:** This plugin works best without a `nav` or `pages` entry in your `mkdocs.yml`. Having a `nav` entry is supported, but you might not get the results you expect, especially if your `nav` structure doesn’t match the file structure.

- author: Lukas Geiter [lukasgeiter](https://github.com/lukasgeiter)
- links: [PyPI](https://pypi.org/project/mkdocs-awesome-pages-plugin/) \| [Github](https://github.com/lukasgeiter/mkdocs-awesome-pages-plugin) \| [Docs](https://github.com/lukasgeiter/mkdocs-awesome-pages-plugin/blob/master/README.md)
- installation: `pip install mkdocs-awesome-pages-plugin`

### [mkdocs-nav-enhancements](https://pypi.org/project/mkdocs-nav-enhancements/)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-nav-enhancements">

Enhances the nav. Supports more types of Markdown titles, including level 1–6 atx-style headers and Setext-style headers. Collapses folders with only one file in, to help keep the nav clean.

- author: Ryan Conway [rylon](https://github.com/rylon/)
- links: [PyPI](https://pypi.org/project/mkdocs-nav-enhancements/)
- installation: `pip install mkdocs-nav-enhancements`

### [navtitles](https://github.com/andyoakley/mkdocs-navtitles)

Ensures that all entries in the site navigation are shown with their best title. By default, if titles are not specified in the configuration yaml, the file name is used in their place which may not always be aesthetically pleasing. The plugin will add some build overhead as it effectively loads all pages twice.

- author: Andy Oakley [andyoakley](https://github.com/andyoakley)
- links: [GitHub](https://github.com/andyoakley/mkdocs-navtitles) \| [Docs](https://github.com/andyoakley/mkdocs-navtitles/blob/master/README.md)
- installation: `pip install git+https://github.com/andyoakley/mkdocs-navtitles`

### [section-index](https://github.com/oprypin/mkdocs-section-index)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-section-index">

Makes nav section headings clickable, leading to a section index page.

<table><tr><th><code>nav:</code> (<i>mkdocs.yml</i>)</th><th>Nav before</th><th>Nav after</th></tr><tr><td>

```yaml
- Borgs:
  - borgs/index.md
  - Foo: borgs/foo.md
  - Bar: borgs/bar.md
```

</td><td>

* Borgs
  * [Index](#)
  * [Foo](#)
  * [Bar](#)

</td><td>

* [Borgs](#)
  * [Foo](#)
  * [Bar](#)

</td></tr></table>

- author: Oleh Prypin [oprypin](https://github.com/oprypin)
- links: [PyPI](https://pypi.org/project/mkdocs-section-index/) | [GitHub](https://github.com/oprypin/mkdocs-section-index) | [Docs](https://oprypin.github.io/mkdocs-section-index/) | [Demo](https://oprypin.github.io/crystal-book/syntax_and_semantics/literals/)
- installation: `pip install mkdocs-section-index`

### [literate-nav](https://github.com/oprypin/mkdocs-literate-nav)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-literate-nav">

Replaces the `nav:` section of the `mkdocs.yml` configuration with a simple Markdown file, or can infer (portions of) it from the documentation's directory structure.  
An alternative to [awesome-pages](#awesome-pages). Assists with migration from [GitBook](https://github.com/GitbookIO/gitbook).
 
- author: Oleh Prypin [oprypin](https://github.com/oprypin)
- links: [PyPI](https://pypi.org/project/mkdocs-literate-nav/) | [GitHub](https://github.com/oprypin/mkdocs-literate-nav) | [Docs](https://oprypin.github.io/mkdocs-literate-nav/)
- installation: `pip install mkdocs-literate-nav`

### [encryptcontent](https://github.com/CoinK0in/mkdocs-encryptcontent-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-encryptcontent-plugin">

Allows you to have password protected articles and pages in MkDocs. The content is encrypted with AES-256 in Python using PyCrypto, and decrypted in the browser with Crypto-JS. It has been tested in Python 2.7 and Python 3.5.

- author: [CoinK0in](https://github.com/CoinK0in)
- links: [GitHub](https://github.com/CoinK0in/mkdocs-encryptcontent-plugin) \| [Docs](https://github.com/CoinK0in/mkdocs-encryptcontent-plugin/blob/master/README.md)
- installation: `pip install mkdocs-encryptcontent-plugin`

### [awesome-list](https://github.com/carlosperate/mkdocs-awesome-list-plugin)

Injects social media cards for each entry in an awesome-list.

- author: Carlos Pereira Atencio [carlosperate](https://github.com/carlosperate)
- links: [Github](https://github.com/carlosperate/mkdocs-awesome-list-plugin) \| [Docs](https://github.com/carlosperate/mkdocs-awesome-list-plugin/blob/master/README.md)
- installation: `pip install git+https://github.com/carlosperate/mkdocs-awesome-list-plugin`

### [toc-sidebar](https://pypi.org/project/mkdocs-toc-sidebar-plugin/)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-toc-sidebar-plugin">

Allows users to add additional content to the ToC sidebar using the Material theme.

- author: Zach Hannum [midnightprioriem](https://github.com/midnightprioriem)
- links: [PyPI](https://pypi.org/project/mkdocs-toc-sidebar-plugin/) | [GitHub](https://github.com/midnightprioriem/mkdocs-toc-sidebar-plugin) | [Docs](https://github.com/midnightprioriem/mkdocs-toc-sidebar-plugin/blob/master/README.md)
- installation: `pip install mkdocs-toc-sidebar-plugin`

### [mkdocs-simple-hooks](https://pypi.org/project/mkdocs-simple-hooks/)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-simple-hooks">

Define your own hooks for mkdocs, without having to create a new package.

- author: Andrzej Klajnert [aklajnert](https://github.com/aklajnert)
- links: [PyPI](https://pypi.org/project/mkdocs-simple-hooks/) | [GitHub](https://github.com/aklajnert/mkdocs-simple-hooks)
- installation: `pip install mkdocs-simple-hooks`

### [schema-reader](https://pypi.org/project/mkdocs-schema-reader/)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-schema-reader">

Converts JSON Schema files into readable documentation.

- author: Tom Robinson [magicaljellybeans](https://github.com/magicaljellybeans)
- links: [PyPI](https://pypi.org/project/mkdocs-schema-reader/) | [Github](https://github.com/magicaljellybeans/mkdocs_schema_reader)
- installation: `pip install mkdocs-schema-reader`

### [pagenav-generator](https://github.com/Andre601/mkdocs-pagenav-generator)

Plugin to quickly create a ToC like list of all pages within a directory, based on the directory's `.pages` file.  
This requires [awesome-pages](#awesome-pages) to work properly.

Just add a `{nav}` where you want the list to show up.

- author: Lukas Geiter [lukasgeiter](https://github.com/lukasgeiter) (Distributed by Andre_601 [Andre601](https://github.com/Andre601)
- links: [GitHub](https://github.com/Andre601/mkdocs-pagenav-generator)
- installation: `pip install git+https://github.com/Andre601/mkdocs-pagenav-generator`

### [mkdocs-categories-plugin](https://github.com/eddyluten/mkdocs-categories-plugin)

This plugin allows you to categorize the pages in your wiki. It allows for multiple categories per page and will generate a category index page with links to each page within the category. The title of your page will be used as the link text. It's easy to configure via the meta section of your pages:

```yaml
---
categories:
    - Novels
    - Fiction
---
```

- author: Eddy Luten [EddyLuten](https://github.com/EddyLuten)
- links: [PyPI](https://pypi.org/project/mkdocs-categories-plugin/) | [Github](https://github.com/EddyLuten/mkdocs-categories-plugin)
- installation: `pip install mkdocs-categories-plugin`

## Search & tables of content

### [search](https://www.mkdocs.org/user-guide/configuration/#plugins)

Built-in MkDocs search plugin.

### [fastsearch](https://github.com/andyoakley/mkdocs-fastsearch)

Fork of the built-in search plugin that excludes code blocks and tables, which becomes necessary when hosting notebooks and other large content.

- author: Andy Oakley [andyoakley](https://github.com/andyoakley)
- links: [GitHub](https://github.com/andyoakley/mkdocs-fastsearch) \| [Docs](https://github.com/andyoakley/mkdocs-fastsearch/blob/master/README.md)
- installation: `pip install git+https://github.com/andyoakley/mkdocs-fastsearch`

### [localsearch](https://github.com/wilhelmer/mkdocs-localsearch)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-localsearch">

A MkDocs plugin to replace the native “search” plugin with a search plugin that also works locally (file:// protocol). This plugin currently only works with the Material for MkDocs theme.

- author: [wilhelmer](https://github.com/wilhelmer)
- links: [PyPI](https://pypi.org/project/mkdocs-localsearch/) \| [GitHub](https://github.com/wilhelmer/mkdocs-localsearch) \| [Docs](https://github.com/wilhelmer/mkdocs-localsearch/blob/master/README.md)
- installation `pip install mkdocs-localsearch`


### [exclude-search](https://github.com/chrieke/mkdocs-exclude-search)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-exclude-search">

Lets you exclude selected files or sections from the search index, results will not show up in the search.

- author: [chrieke](https://github.com/chrieke)
- links: [GitHub](https://github.com/chrieke/mkdocs-exclude-search) \| [PyPI](https://pypi.org/project/mkdocs-exclude-search/)
- installation: `pip install mkdocs-exclude-search`

### [tags](https://github.com/jldiaz/mkdocs-plugin-tags)

Support for tags in the yaml-metadata in the header of markdown files. Extracts this metadata and creates a “Tags” page which lists all tags and all pages for each tag. The metadata has to be enclosed in `---` lines, and must include a `title:` property (otherwise the page will appear as “untitled” in the tags page).

```markdown
---
title: Welcome
tags:
  - testing
  - unimportant
---

# Welcome to MkDocs
```

- author: [jldiaz](https://github.com/jldiaz)
- links: [Github](https://github.com/jldiaz/mkdocs-plugin-tags) \| [Docs](https://github.com/jldiaz/mkdocs-plugin-tags/blob/master/README.md)
- installation: `pip install git+https://github.com/jldiaz/mkdocs-plugin-tags`

### [mdoctag](https://github.com/srymh/MkdocsTagPlugin)

This plugin just make a json file that contains meta data “tags”. To display aggregation of tag, you need to make pages referencing the json file.

- author: [srymh](https://github.com/srymh)
- links: [Github](https://github.com/srymh/MkdocsTagPlugin) \| [Docs](https://github.com/srymh/MkdocsTagPlugin/blob/master/README.md) \| [Demo](https://srymh.github.io/mdoctag-demo/)
- installation: `pip install git+https://github.com/srymh/MkdocsTagPlugin`

### [autotag](https://github.com/six-two/mkdocs-auto-tag-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-auto-tag-plugin">

Automatically add tags to certain pages based on their path or filename.
You will still need to use another tag plugin (such as `mkdocs-material`) for actually managing/displaying the tags.

- author: [six-two](https://github.com/six-two)
- links: [PyPI](https://pypi.org/project/mkdocs-auto-tag-plugin/) | [Github](https://github.com/six-two/mkdocs-auto-tag-plugin) | [Docs](https://mkdocs-auto-tag-plugin.six-two.dev/)
- installation: `pip install mkdocs-auto-tag-plugin`

### [Search](https://squidfunk.github.io/mkdocs-material/setup/setting-up-site-search/) (for [mkdocs-material](https://squidfunk.github.io/mkdocs-material/))

Material for MkDocs provides its own search plugin, which provides [rich search previews](https://squidfunk.github.io/mkdocs-material/setup/setting-up-site-search/#rich-search-previews) (rendering text and code blocks in search), advanced [separator support with lookahead](https://squidfunk.github.io/mkdocs-material/setup/setting-up-site-search/#tokenizer-lookahead) and allows for the [exclusion of whole pages, sections, and blocks](https://squidfunk.github.io/mkdocs-material/setup/setting-up-site-search/#search-exclusion).

- author: [squidfunk](https://github.com/squidfunk)
- links: [GitHub](https://github.com/squidfunk/mkdocs-material)
- installation: see [documentation](https://squidfunk.github.io/mkdocs-material/setup/setting-up-site-search/)

### [Tags](https://squidfunk.github.io/mkdocs-material/setup/setting-up-tags/) (for [mkdocs-material](https://squidfunk.github.io/mkdocs-material))

Material for MkDocs adds first-class support for categorizing pages with tags, which adds the possibility to group related pages and make them discoverable via search and a dedicated tags index. If your documentation is large, tags can help to discover relevant information faster.

- author: [squidfunk](https://github.com/squidfunk)
- links: [GitHub](https://github.com/squidfunk/mkdocs-material)
- installation: see [documentation](https://squidfunk.github.io/mkdocs-material/setup/setting-up-tags/)

## Links & references

### [Autolink References](https://github.com/theskumar/autolink-references-mkdocs-plugin/)

Looks for the presence of a reference to tickets from issues trackers like Jira, Linear, etc and automatically 
convert them to links that point to respective platforms.

- author: Saurabh Kumar [theskumar](https://github.com/theskumar)
- links: [Github](https://github.com/theskumar/autolink-references-mkdocs-plugin/) | [PyPI](https://pypi.org/project/autolink-references-mkdocs-plugin/)
- installation: `pip install autolink-references-mkdocs-plugin`

```yaml
plugins:
   - autolink_references:
        autolinks:
            - reference_prefix: AF-
              target_url: https://linear.com/AF-<num>
            - reference_prefix: PROJ-
              target_url: https://jiracloud.com/PROJ-<num>
```

### [autorefs](https://github.com/mkdocstrings/autorefs)

Automatically link across pages in MkDocs.

Why another "automatic cross linking" plugin?
Because none of the other implementations were meeting our requirements for *mkdocstrings*.
*mkdocs-autorefs* is actually performant (no HTML re-parsing), compatible with other plugins, and provides an easy-to-use syntax.

- authors: @oprypin and @pawamoy
- links: [PyPI](https://pypi.org/project/mkdocs-autorefs) | [GitHub](https://github.com/mkdocstrings/autorefs) | [Docs](https://mkdocstrings.github.io/usage/#cross-references-to-any-markdown-heading)
- installation: `pip install mkdocs-autorefs`

### [ezlinks](https://github.com/orbikm/mkdocs-ezlinks-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-ezlinks-plugin"></img>

Plugin for mkdocs which enables easier linking between pages.

This plugin was written in order to provide an up-to-date and
feature complete plugin for easily referencing documents
with a variety of features:

```
- File name linking (e.g. `[Text](file)`)
- Absolute paths (e.g. `[Text](/link/to/file.md)`)
- WikiLinks support (e.g. `[[Link]]`)
```

- author: Mick Orbik [orbikm](https://github.com/orbikm)
- links: [Github](https://github.com/orbikm/mkdocs-ezlinks-plugin)
- installation: `pip install mkdocs-ezlinks-plugin`

### [unused-files](https://github.com/wilhelmer/mkdocs-unused-files)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-unused-files">

Find unused (orphaned) files in your project.

This is useful, e.g., if your project contains a lot of image files and you lost track which images are still in use.

A file is considered "used" when it is referenced in at least one Markdown file of your project, either as an image or as a hyperlink reference.

- author: [wilhelmer](https://github.com/wilhelmer)
- links: [PyPI](https://pypi.org/project/mkdocs-unused-files/) \| [GitHub](https://github.com/wilhelmer/mkdocs-unused-files) \| [Docs](https://github.com/wilhelmer/mkdocs-unused-files/blob/master/README.md)
- installation: `pip install mkdocs-unused-files`

### [gitlab](https://gitlab.inria.fr/vidjil/mkdocs-gitlab-plugin/) 

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-gitlab-plugin">

Transform handles such as `#1234`, `%56`, `!789`, `&12` or `$34` into links to a gitlab repository,
given by the `gitlab_url` configuration option.

- author: [Mathieu Giraud](http://cnrs.magiraud.org/)
- links: [PyPI](https://pypi.org/project/mkdocs-gitlab-plugin) | [Gitlab](https://gitlab.inria.fr/vidjil/mkdocs-gitlab-plugin) 
- installation: `pip install mkdocs-gitlab-plugin`


### [autoreflinks](https://github.com/pauloue/mkdocs-autoreflinks-plugin)

Automatically links heading references in the form `[My heading]`, similar to Pandoc’s `implicit_header_references` [extension](https://pandoc.org/MANUAL.html#extension-implicit_header_references).

- author: Paul Ouellette [pauloue](https://github.com/pauloue)
- links: [Github](https://github.com/pauloue/mkdocs-autoreflinks-plugin)
- installation: `pip install git+https://github.com/pauloue/mkdocs-autoreflinks-plugin`

### [autolinks](https://github.com/midnightprioriem/mkdocs-autolinks-plugin/)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-autolinks-plugin">

Simplifies relative linking between documents. Allows you to link to pages and images within your MkDocs site without providing the entire relative path to the file in your document structure.

- author: Zach Hannum [midnightprioriem](https://github.com/midnightprioriem)
- links: [Github](https://github.com/midnightprioriem/mkdocs-autolinks-plugin) | [Docs](https://github.com/midnightprioriem/mkdocs-autolinks-plugin/blob/master/README.md)
- installation: `pip install mkdocs-autolinks-plugin`

### [roamlinks](https://github.com/Jackiexiao/mkdocs-roamlinks-plugin) 

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-roamlinks-plugin">

Inherit from autolinks, support `[[mdfile]]` -> `[mdfile](path-to-file)`, also implicit heading `[[#A Title]]` -> `[#A Title](#a-title)`

- author: jackiexiao [jackiexiao](https://github.com/Jackiexiao/)
- links: [PyPI](https://pypi.org/project/mkdocs-roamlinks-plugin/) | [Github](https://github.com/Jackiexiao/mkdocs-roamlinks-plugin) | [Docs](https://github.com/Jackiexiao/mkdocs-roamlinks-plugin)
- installation: `pip install mkdocs-roamlinks-plugin`

### [abs-to-rel](https://github.com/sander76/mkdocs-abs-rel-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-abs-rel-plugin">

Mkdocs absolute to relative link converter. Mkdocs officially only supports relative links. While this makes sense there are situation where it is useful to make use of absolute links. For example when creating a document with absolute links to an image folder. If that file is to be moved later on, links are kept intact.

- author: Sander [sander76](https://github.com/sander76)
- links: [Github](https://github.com/sander76/mkdocs-abs-rel-plugin) \| [Docs](https://github.com/sander76/mkdocs-abs-rel-plugin/blob/master/readme.md)
- installation: `pip install mkdocs-abs-rel-plugin`

### [webcontext](https://github.com/Darrelk/mkdocs-webcontext-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-webcontext-plugin">

Converting absolute image/link paths to webcontext aware paths. Use when you are not going to upload your MkDocs to the site root but rather a sub folder on an existing site. You will then be able to use the same absolute path (staring with "/") for development and after deploy.
Examples of site urls before and after using the webcontext plugin:
Site Url | Context  | Image before | Image after 
---------|----------|--------------|------------ 
http://example.com/foo     | /foo | /images/img1.jpg | /foo/images/img1.jpg

- author: Darrel Kleynhans [Darrelk](https://github.com/Darrelk)
- links: [PyPI](https://pypi.org/project/mkdocs-webcontext-plugin/) | [Github](https://github.com/Darrelk/mkdocs-webcontext-plugin) | [Docs](https://github.com/Darrelk/mkdocs-webcontext-plugin)
- installation: `pip install mkdocs_webcontext_plugin`

### [emailprotect](https://github.com/rkoe/mkdocs-emailprotect)

Obscures email addresses from address-harvesting spam bots.

- author: Roland Freikamp [rkoe](https://github.com/rkoe)
- links [Github](https://github.com/rkoe/mkdocs-emailprotect) \| [Docs](https://github.com/rkoe/mkdocs-emailprotect/blob/master/README.md)
- installation: `pip install git+https://github.com/rkoe/mkdocs-emailprotect`

### [linkpatcher-plugin](https://github.com/sekikawattt/mkdocs-linkpatcher-plugin)

Extends the Markdown syntax by providing an alternative `:` header prefix, and provides special autolinking functionality for such headers.

- author: [sekikawattt](https://github.com/sekikawattt)
- links: [Github](https://github.com/sekikawattt/mkdocs-linkpatcher-plugin) \| [Docs](https://github.com/sekikawattt/mkdocs-linkpatcher-plugin/blob/master/README.md)
- installation: `pip install git+https://github.com/sekikawattt/mkdocs-linkpatcher-plugin`

### [redirects](https://pypi.org/project/mkdocs-redirects/)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-redirects">

Makes it easy to create dynamic page redirects, so you can move docs around and prevent broken links. Instead of using the meta “redirect:” support (which requires you to have extraneous Markdown files cluttering up your docs folder), this plugin dynamically generates the meta redirect HTML pages in the site_dir based on configuration in mkdocs.yml mapping old paths to new page locations.

- author: [datarobot](https://github.com/datarobot)
- links: [Pypi](https://pypi.org/project/mkdocs-redirects/) \| [Github](https://github.com/datarobot/mkdocs-redirects) \| [Docs](https://github.com/datarobot/mkdocs-redirects/blob/master/README.md)
- installation: `pip install mkdocs-redirects`

### [htmlproofer](https://github.com/manuzhang/mkdocs-htmlproofer-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-htmlproofer-plugin">

Validates URLs in rendered HTML files.

- author: Manu Zhang [manuzhang](https://github.com/manuzhang)
- links: [Pypi](https://pypi.org/project/mkdocs-htmlproofer-plugin/) \| [Github](https://github.com/manuzhang/mkdocs-htmlproofer-plugin) \| [Docs](https://github.com/manuzhang/mkdocs-htmlproofer-plugin/blob/master/README.md)
- installation: `pip install mkdocs-htmlproofer-plugin`

### [tooltipster-links](https://pypi.org/project/mkdocs-tooltipster-links-plugin/)

**Not functional with current release of Mkdocs**

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-tooltipster-links-plugin">

Adds tooltips to preview the content of page links using tooltipster.

- author: Zach Hannum [midnightprioriem](https://github.com/midnightprioriem)
- links: [Pypi](https://pypi.org/project/mkdocs-tooltipster-links-plugin/) | [Github](https://github.com/midnightprioriem/mkdocs-tooltipster-links-plugin) | [Docs](https://github.com/midnightprioriem/mkdocs-tooltipster-links-plugin/blob/master/README.md)
- installation: `pip install mkdocs-tooltipster-links-plugin`

### [alternate-link](https://github.com/cmitu/mkdocs-altlink-plugin)

Simplifies internal links. Very simple mkdocs plugin using [John Gruber's relative path link](https://daringfireball.net/projects/markdown/syntax#link) as an alternate syntax for internal links, removing the need to add the .md suffix for the target page.

- author: Cristi Mitrana [cmitu](https://github.com/cmitu)
- links: [Github](https://github.com/cmitu/mkdocs-altlink-plugin) | [Docs](https://github.com/cmitu/mkdocs-altlink-plugin/blob/master/README.md)
- installation: `pip install git+https://github.com/cmitu/mkdocs-altlink-plugin/`

### [mkdocs-alias-plugin](https://github.com/eddyluten/mkdocs-alias-plugin)

Allows linking to your pages using a custom alias, such as `[[my-alias]]`. The syntax of the alias is reminiscent of MediaWiki links, while aliases themselves are defined in the meta section of the Markdown document. This allows for a decoupling of the wiki page from the file system in case you make frequent changes to filenames or your directory structure without having to fix broken links.

- author: Eddy Luten [EddyLuten](https://github.com/EddyLuten)
- links: [PyPI](https://pypi.org/project/mkdocs-alias-plugin/) | [Github](https://github.com/eddyluten/mkdocs-alias-plugin)
- installation: `pip install mkdocs-alias-plugin`

### [link-marker](https://github.com/timmeinerzhagen/mkdocs-link-marker)

Add an icon behind links that refer to external pages or include a mailto reference. This gives an indicator for what type of link you are currently looking at.

- author: Tim Jonas Meinerzhagen [timmeinerzhagen](https://github.com/timmeinerzhagen)
- links: [PyPI](https://pypi.org/project/mkdocs-link-marker/) | [Github](https://github.com/timmeinerzhagen/mkdocs-link-marker)
- installation: `pip install mkdocs-link-marker`

## HTML processing & CSS styling

### [docstyler](https://github.com/hfagerlund/mkdocs-docstyler-plugin)

Adds persistent, preferred and/or alternate stylesheet links to custom MkDocs themes.

- author: Heini Fagerlund [hfagerlund](https://github.com/hfagerlund)
- links: [Github](https://github.com/hfagerlund/mkdocs-docstyler-plugin) \| [Docs](https://github.com/hfagerlund/mkdocs-docstyler-plugin/blob/master/README.md)
- installation: `pip install git+https://github.com/hfagerlund/mkdocs-docstyler-plugin`

### [mkdocs-add-teaser](https://github.com/wilhelmer/mkdocs-add-teaser)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-add-teaser">

Customizes the first paragraph of your pages and uses it as the page's meta description. This is useful if the first paragraph of your pages a) contains information that should stand out from the rest of the text, e.g., should be printed in bold ("teaser" text), b) should appear as the page description in search engines (for SEO).

- author: Lars Wilhelmer [wilhelmer](https://github.com/wilhelmer)
- links: [Github](https://github.com/wilhelmer/mkdocs-add-teaser)
- installation: `pip install mkdocs-add-teaser`

### [mkdocs_safe_text](https://github.com/raimon49/mkdocs-safe-text-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-safe-text-plugin">

Filter HTML tags from Markdown sources. Only allows raw HTML tags specified in the plugin’s whitelist.

- author: raimon [raimon49](https://github.com/raimon49)
- links: [Pypi](https://pypi.org/project/mkdocs-safe-text-plugin/) \| [Github](https://github.com/raimon49/mkdocs-safe-text-plugin) \| [Docs](https://github.com/raimon49/mkdocs-safe-text-plugin/blob/master/README.md)
- installation: `pip install mkdocs-safe-text-plugin`

### [minify](https://github.com/byrnereese/mkdocs-minify-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-minify-plugin">

Minifies the HTML of the page just prior to being written to disk.

- author: Byrne Reese [byrnereese](https://github.com/byrnereese)
- links: [Pypi](https://pypi.org/project/mkdocs-minify-plugin/) \| [Github](https://github.com/byrnereese/mkdocs-minify-plugin) \| [Docs](https://github.com/byrnereese/mkdocs-minify-plugin/blob/master/README.md)
- installation: `pip install mkdocs-minify-plugin`

### [bootstrap-tables](https://github.com/byrnereese/mkdocs-bootstrap-tables-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-bootstrap-tables-plugin">

Adds Bootstrap classes to plain/naked tables generated by Markdown. This improves styling of tables if you are using the Bootstrap CSS framework. It should have no effect for all other tables.

- author: Byrne Reese [byrnereese](https://github.com/byrnereese)
- links: [Github](https://github.com/byrnereese/mkdocs-bootstrap-tables-plugin) \| [Docs](https://github.com/byrnereese/mkdocs-bootstrap-tables-plugin/blob/master/README.md)
- installation: `pip install mkdocs-bootstrap-tables-plugin`

### [add-number](https://github.com/ignorantshr/mkdocs-add-number-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-add-number-plugin">

Automatically numbers the title (h1~h6) of each page you have. This only affects your HTML rendering results and does not affect the Markdown files.

- author: [ignorantshr](https://github.com/ignorantshr)
- links: [Github](https://github.com/ignorantshr/mkdocs-add-number-plugin) \| [Docs](https://github.com/ignorantshr/mkdocs-add-number-plugin/blob/master/README.md)
- installation: `pip install git+https://github.com/ignorantshr/mkdocs-add-number-plugin`

### [enumerate-headings](https://github.com/timvink/mkdocs-enumerate-headings-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-enumerate-headings-plugin">

MkDocs Plugin to enumerate the headings (h1-h6) across site pages

- author: Tim Vink [timvink](https://github.com/timvink)
- links: [Pypi](https://pypi.org/project/mkdocs-enumerate-headings-plugin/) \| [Github](https://github.com/timvink/mkdocs-enumerate-headings-plugin) \| [Docs](https://github.com/timvink/mkdocs-enumerate-headings-plugin)
- installation: `pip install mkdocs-enumerate-headings-plugin`

## Code execution, variables & templating

### [pheasant](https://pypi.org/project/pheasant/)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/pheasant">

Auto Python code execution and insertion to the original Markdown source. Any Python codes in a fenced code block of original Markdown source are executed. This process is performed by a Jupyter client. In addition to this code execution, Pheasant can automatically number headers, figures, tables, etc. See the Pheasant official site at [Pheasant Home](https://pheasant.daizutabi.net/)

- author: [daizutabi](https://github.com/daizutabi)
- links: [Pypi](https://pypi.org/project/pheasant/) \| [Github](https://github.com/daizutabi/pheasant/) \| [Docs](https://pheasant.daizutabi.net/)
- installation: `pip install pheasant`

### [macros](https://github.com/fralau/mkdocs_macros_plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-macros-plugin">

A **mini-framework** ("Swiss Army knife" of plugins): brings the power of [jinja2](http://jinja.pocoo.org/docs/2.10/) to the markdown pages of a MkDocs website. 

- author: Laurent Franceschetti [fralau](https://github.com/fralau)
- links: [Pypi](https://pypi.org/project/mkdocs-macros-plugin/) \| [Github](https://github.com/fralau/mkdocs_macros_plugin) \| [Docs](https://mkdocs-macros-plugin.readthedocs.io/)
- installation: `pip install mkdocs-macros-plugin`

### [markdownextradata](https://github.com/rosscdh/mkdocs-markdownextradata-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-markdownextradata-plugin">

Injects `mkdocs.yml->extra: *` variables into your markdown documents. Very powerful for things like `{{ client.name }}` or `<a href="{{ client.website }}"><img alt="{{ client.logo.alt }}" src="{{ client.logo.src }}" /></a>` in your markdown and not in the theme template.html files.

- author: Ross Crawford-d’Heureuse [rosscdh](https://github.com/rosscdh)
- links: [Pypi](https://pypi.org/project/mkdocs-markdownextradata-plugin/) \| [Github](https://github.com/rosscdh/mkdocs-markdownextradata-plugin) \| [Docs](https://github.com/rosscdh/mkdocs-markdownextradata-plugin/blob/master/README.md)
- installation: `pip install mkdocs-markdownextradata-plugin`

### [jinja2sandbox](https://github.com/rkoe/mkdocs-jinja2sandbox)

Enables the Jinja2-sandbox in the MkDocs-templates.

- author: Roland Koebler [rkoe](https://github.com/rkoe)
- links [Github](https://github.com/rkoe/mkdocs-jinja2sandbox) \| [Docs](https://github.com/rkoe/mkdocs-jinja2sandbox/blob/master/README.md)
- installation: `pip install git+https://github.com/rkoe/mkdocs-jinja2sandbox`

### [jinja2](https://github.com/andyoakley/mkdocs-jinja2)

Allows the use of Jinja2 templates inside Markdown content. It can be useful, for example, to enumerate pages or use the configuration or site navigation data structures from within content. Templates should render to HTML.

Example:

```jinja2
{% for year in ['2018', '2017'] %}
  <h3>{{ year }}</h3>
  {% for page in pages|sort(attribute='url', reverse=True) %}
    {{ page.title }}
    <br />
  {% endfor %}
{% endfor %}
```

- author: Andy Oakley [andyoakley](https://github.com/andyoakley)
- links: [Github](https://github.com/andyoakley/mkdocs-jinja2) \| [Docs](https://github.com/andyoakley/mkdocs-jinja2/blob/master/README.md)
- installation: `pip install git+https://github.com/andyoakley/mkdocs-jinja2`

### [gen-files](https://github.com/oprypin/mkdocs-gen-files)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-gen-files">

Generate documentation pages virtually during the build, using a Python scripting API. No more hacky Bash scripts that you forget to re-run!
 
- author: Oleh Prypin [oprypin](https://github.com/oprypin)
- links: [PyPI](https://pypi.org/project/mkdocs-gen-files/) | [GitHub](https://github.com/oprypin/mkdocs-gen-files) | [Docs](https://oprypin.github.io/mkdocs-gen-files/)
- installation: `pip install mkdocs-gen-files`

### [mkdocs-markmap](https://github.com/markmap/mkdocs-markmap)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-markmap">

Introduce mindmaps to your documents by either inline markdown conversion or separate file inclusion.

- author: [neatc0der](https://github.com/neatc0der)
- links: [PyPI](https://pypi.org/project/mkdocs-markmap/) | [GitHub](https://github.com/markmao/mkdocs-markmap)
- installation: `pip install mkdocs-markmap`

### [nbconvert](https://pypi.org/project/mkdocs-nbconvert/) (tanbro)

Source parser for `*.ipynb` [Jupyter](https://jupyter.org/) Notebook files

- author: liu xue yan [tanbro](https://github.com/tanbro)
- links: [Pypi](https://pypi.org/project/mkdocs-nbconvert/) | [Github](https://github.com/tanbro/mkdocs-nbconvert) \| [Docs](https://tanbro.github.io/mkdocs-nbconvert/)
- installation: `pip install https://pypi.org/project/mkdocs-nbconvert/`

### [nbconvert](https://github.com/andyoakley/mkdocs-nbconvert) (andyoakley)

This mkdocs plugin uses `nbconvert` to convert Jupyter notebooks into Markdown as they are loaded.

- author: Andy Oakley [andyoakley](https://github.com/andyoakley)
- links: [Github](https://github.com/andyoakley/mkdocs-nbconvert) \| [Docs](https://github.com/andyoakley/mkdocs-nbconvert/blob/master/README.md)
- installation: `pip install git+https://github.com/andyoakley/mkdocs-nbconvert/`

### [mknotebooks](https://pypi.org/project/mknotebooks/)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mknotebooks">

Includes Jupyter notebooks in your project documentation.

- author: Jonathan Gray [greenape](https://github.com/greenape)
- links: [Pypi](https://pypi.org/project/mknotebooks/) \| [Github](https://github.com/greenape/mknotebooks) \| [Docs](https://github.com/greenape/mknotebooks/blob/master/README.md)
- installation: `pip install mknotebooks`

### [mkdocs-jupyter](https://pypi.org/project/mkdocs-jupyter/)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-jupyter">

Add Jupyter Notebooks directly to the mkdocs navigation.

- author: Daniel Rodriguez [danielfrg](https://github.com/danielfrg)
- links: [Pypi](https://pypi.org/project/mkdocs-jupyter/) \| [Github](https://github.com/danielfrg/mkdocs-jupyter) \| [Docs](https://github.com/danielfrg/mkdocs-jupyter)
- installation: `pip install mkdocs-jupyter`

### [codeyaml](https://github.com/textileio/mkdocs-codeyaml-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-codeyaml-plugin">

Injects the mkdocs.yml extra variables PLUS extra YML files into the markdown template.

- author: textile.io [textileio](https://github.com/textileio)
- links: [Github](https://github.com/textileio/mkdocs-codeyaml-plugin) \| [Docs](https://github.com/textileio/mkdocs-codeyaml-plugin/blob/master/README.md)
- installation: `pip install git+https://github.com/textileio/mkdocs-codeyaml-plugin`

### [markdown-filter](https://github.com/byrnereese/mkdocs-markdown-filter)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-markdown-filter">

Adds a markdown filter to the Jinja templating engine in mkdocs.

- author: Byrne Reese [byrnereese](https://github.com/byrnereese)
- links: [Pypi](https://pypi.org/project/mkdocs-markdown-filter/) \| [Github](https://github.com/byrnereese/mkdocs-markdown-filter) \| [Docs](https://github.com/byrnereese/mkdocs-markdown-filter/blob/master/README.md)
- installation: `pip install mkdocs-markdown-filter`

### [theme-jinja2-filters](https://github.com/burnedikt/mkdocs-jinja2-filters-plugin)

Lets you use Jinja2 filters.

- author: Benedikt Reiser [burnedikt](https://github.com/burnedikt)
- links: [Github](https://github.com/burnedikt/mkdocs-jinja2-filters-plugin) \| [Docs](https://github.com/burnedikt/mkdocs-jinja2-filters-plugin/blob/master/README.md)
- installation: `pip install git+https://github.com/burnedikt/mkdocs-jinja2-filters-plugin`

### [mathy](https://github.com/justindujardin/mathy/tree/master/libraries/mathy_mkdocs)

Renders [mathy](https://mathy.ai/)-specific elements in a mkdocs page by template substitution. Mathy is a A modern computer algebra system and reinforcement learning environments platform for interpretable symbolic mathematics.

- author Justin DuJardin [justindujardin](https://github.com/justindujardin)
- links: [Plugin on Github](https://github.com/justindujardin/mathy/tree/master/libraries/mathy_mkdocs) | [Mathy on Github](https://github.com/justindujardin/mathy) | [Site](https://mathy.ai/)

### [user-defined-values](https://pypi.org/project/mkdocs-user-defined-values/)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-user-defined-values">

Allows pages to have user-defined input values.

- author: Rahul Trikha [rahult](https://github.com/rahult)
- links: [Pypi](https://pypi.org/project/mkdocs-user-defined-values/) | [Github](https://github.com/rahult/mkdocs-user-defined-values) | [Docs](https://github.com/rahult/mkdocs-user-defined-values/blob/master/README.md)
- installation: `pip install mkdocs-user-defined-values`

### [mkdocs_protobuf](https://github.com/rymurr/mkdocs-protobuf)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs_protobuf">

Insert protobuf messages directly into documetnation

- author: Ryan Murray [rymurr](https://github.com/rymurr)
- links: [PyPI](https://pypi.org/project/mkdocs_protobuf/) | [Github](https://github.com/rymurr/mkdocs-protobuf) | [Docs](https://github.com/rymurr/mkdocs-protobuf/README.md)
- installation: `pip install mkdocs_protobuf`

### [mkjsfiddle](https://github.com/stadiamaps/mkjsfiddle)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkjsfiddle">

Enhance code fences with an "Edit in JSFiddle" button.

- author: Stadia Maps [stadiamaps](https://github.com/stadiamaps)
- links: [PyPI](https://pypi.org/project/mkjsfiddle/) | [Github](https://github.com/stadiamaps/mkjsfiddle)
- installation: `pip install mkjsfiddle`

### [meta-manager](https://github.com/timmeinerzhagen/mkdocs-meta-manager)

Add page meta tags to an entire folder using an `meta.yml` file. Meta tags are applied recuresively to all subfolders. Meta tags can be used with page templates to dynamically customize page content e.g. adding a header to all files in a specific folder.

- author: Tim Jonas Meinerzhagen [timmeinerzhagen](https://github.com/timmeinerzhagen)
- links: [PyPI](https://pypi.org/project/mkdocs-meta-manager/) | [Github](https://github.com/timmeinerzhagen/mkdocs-meta-manager)
- installation: `pip install mkdocs-meta-manager`

## Reusing content, snippets & includes

### [mkdocs-embed-external-markdown](https://github.com/fire1ce/mkdocs-embed-external-markdown)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-embed-external-markdown">

Allow to inject **section** or all **full markdown** content from a given url.
The goal is to show different markdown from different sources inside your MkDocs project.

- author: Stas Yakobov [fire1ce](https://github.com/fire1ce)
- links: [PyPI](https://pypi.org/project/mkdocs-embed-external-markdown) | [Github](https://github.com/fire1ce/mkdocs-embed-external-markdown) | [Docs](https://github.com/fire1ce/mkdocs-embed-external-markdown)
- installation: `pip install mkdocs-embed-external-markdown`

### [codeinclude](https://github.com/rnorth/mkdocs-codeinclude-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-codeinclude-plugin">

Allows some advanced 'includes’ functionality to be used for embedded code blocks. This is effectively an extended Markdown format, but is intended to degrade gracefully when rendered with a different renderer.

- author: Richard North [rnorth](https://github.com/rnorth)
- links: [Github](https://github.com/rnorth/mkdocs-codeinclude-plugin) \| [Docs](https://github.com/rnorth/mkdocs-codeinclude-plugin/blob/master/README.md)
- installation: `pip install git+https://github.com/rnorth/mkdocs-codeinclude-plugin`

### [replace](https://github.com/SivagiriVisakan/mkdocs-replace-plugin)

The `markdown-include` plugin provides a way to “embed” the contents of one file in another markdown file. The `replace` plugin allows in reusing the repeating portions of the documentation, instead of rewriting them everywhere.

- author: Sivagiri Visakan [SivagiriVisakan](https://github.com/SivagiriVisakan)
- links: [Github](https://github.com/SivagiriVisakan/mkdocs-replace-plugin) \| [Docs](https://github.com/SivagiriVisakan/mkdocs-replace-plugin/blob/master/README.md)
- installation: `pip install git+https://github.com/SivagiriVisakan/mkdocs-replace-plugin`

### [snippet](https://github.com/mprivat/mkdocs-snippet-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-snippet-plugin">

Injects snippets from a file in a git repository.

- author: Michael Privat [mprivat](https://github.com/mprivat)
- links: [Pypi](https://pypi.org/project/mkdocs-snippet-plugin/) \| [Github](https://github.com/mprivat/mkdocs-snippet-plugin) \| [Docs](https://github.com/mprivat/mkdocs-snippet-plugin/blob/master/README.md)
- installation: `pip install mkdocs-snippet-plugin`

### [git snippet](https://github.com/SamazoOo/mkdocs-gitsnippet-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-gitsnippet-plugin">

Inject snippet or all markdown content from a given remote git repository

- author: Samuel Comino [SamazoOo](https://github.com/SamazoOo)
- links: [Pypi](https://pypi.org/project/mkdocs-gitsnippet-plugin/) \| [Github](https://github.com/SamazoOo/mkdocs-gitsnippet-plugin) \| [Docs](https://github.com/SamazoOo/mkdocs-gitsnippet-plugin/blob/master/README.md)
- installation: `pip install mkdocs-gitsnippet-plugin`

### [include-markdown](https://github.com/mondeja/mkdocs-include-markdown-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-include-markdown-plugin">

Include Markdown content from files

- author: Joe Rickerby [joerick](https://github.com/joerick)
- links: [Pypi](https://pypi.org/project/mkdocs-include-markdown-plugin/) \| [Github](https://github.com/mondeja/mkdocs-include-markdown-plugin) \| [Docs](https://github.com/mondeja/mkdocs-include-markdown-plugin/blob/master/README.md#documentation)
- installation: `pip install mkdocs-include-markdown-plugin`

### [meta-descriptions](https://github.com/prcr/mkdocs-meta-descriptions-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-meta-descriptions-plugin">

Generate meta descriptions for your pages using the first paragraph of each page. This is useful if you start each page with a short introduction or summary that can be reused as the meta description.

- author: [Paulo Ribeiro](https://github.com/prcr)
- links: [PyPI](https://pypi.org/project/mkdocs-meta-descriptions-plugin/) | [GitHub](https://github.com/prcr/mkdocs-meta-descriptions-plugin) | [Docs](https://github.com/prcr/mkdocs-meta-descriptions-plugin#readme) | [Demo](https://github.com/codacy/docs)
- installation: `pip install mkdocs-meta-descriptions-plugin`

### [mkdocs-version-annotations](https://github.com/glennmatthews/mkdocs-version-annotations)

A few simple macros to make it quicker and easier to add self-consistent annotations to your documentation about differences between project versions.

- author: Glenn Matthews [glennmatthews](https://github.com/glennmatthews)
- links: [PyPI](https://pypi.org/project/mkdocs-version-annotations/) | [Github](https://github.com/glennmatthews/mkdocs-version-annotations) | [Docs](https://github.com/glennmatthews/mkdocs-version-annotations)
- installation: `pip install mkdocs-version-annotations`

## Git repos & info

### [branchcustomization](https://github.com/effigies/mkdocs-branchcustomization-plugin)

Update or override configuration entries based on the current Git branch. Compatible with ReadTheDocs.

- author: Chris Markiewicz [effigies](https://github.com/effigies)
- links: [Github](https://github.com/effigies/mkdocs-branchcustomization-plugin) \| [Docs](https://github.com/effigies/mkdocs-branchcustomization-plugin/blob/master/README.md)
- installation: `pip install git+https://github.com/effigies/mkdocs-branchcustomization-plugin`

### [git-revision-date-localized](https://img.shields.io/pypi/dm/mkdocs-git-revision-date-localized-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-git-revision-date-localized-plugin">

Uses git to fetch the last revision date per markdown file and display it in a localized way (f.e. “9 December 2019” or '5 days ago’)

- author: Tim Vink [timvink](https://github.com/timvink)
- links: [Pypi](https://pypi.org/project/mkdocs-git-revision-date-localized-plugin/) \| [Github](https://github.com/timvink/mkdocs-git-revision-date-localized-plugin) \| [Docs](https://github.com/timvink/mkdocs-git-revision-date-localized-plugin/blob/master/README.md)
- installation: `pip install mkdocs-git-revision-date-localized-plugin`

### [git-revision-date](https://github.com/zhaoterryy/mkdocs-git-revision-date-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-git-revision-date-plugin">

Uses git to fetch the last revision date per markdown file.

- author: Terry Zhao [zhaoterryy](https://github.com/zhaoterryy)
- links: [Pypi](https://pypi.org/project/mkdocs-git-revision-date-plugin/) \| [Github](https://github.com/zhaoterryy/mkdocs-git-revision-date-plugin) \| [Docs](https://github.com/zhaoterryy/mkdocs-git-revision-date-plugin/blob/master/README.md)
- installation: `pip install mkdocs-git-revision-date-plugin`

### [git-authors](https://github.com/timvink/mkdocs-git-authors-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-git-authors-plugin">

Displays the git authors of a file, for example: 'written by: [Jane Doe](mailto:#), [John Doe](mailto:#)'

- author: Tim Vink [timvink](https://github.com/timvink)
- links: [Pypi](https://pypi.org/project/mkdocs-git-authors-plugin/) \| [Github](https://github.com/timvink/mkdocs-git-authors-plugin) \| [Docs](https://github.com/timvink/mkdocs-git-authors-plugin/blob/master/README.md)
- installation: `pip install mkdocs-git-authors-plugin`

### [git-committers](https://pypi.org/project/mkdocs-git-committers-plugin-2/) (ojacques)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-git-committers-plugin-2">

Displays a list of committers associated with a file, as well as the last time the file was edited. This is a plugin which is a fork from the original mkdocs-git-committers-plugin by @byrnereese.

- author: Olivier Jacques [ojacques](https://github.com/ojacques)
- links: [Pypi](https://pypi.org/project/mkdocs-git-committers-plugin/) \| [Github](https://github.com/ojacques/mkdocs-git-committers-plugin-2/) \| [Docs](https://github.com/ojacques/mkdocs-git-committers-plugin-2/blob/master/README.md)
- installation: `pip install mkdocs-git-committers-plugin-2`

### [git-committers](https://github.com/byrnereese/mkdocs-git-committers-plugin) (byrnereese)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-git-committers-plugin">

Displays a list of committers associated with a file, as well as the last time the file was edited.

- author: Byrne Reese [byrnereese](https://github.com/byrnereese)
- links: [Pypi](https://pypi.org/project/mkdocs-git-committers-plugin/) \| [Github](https://github.com/byrnereese/mkdocs-git-committers-plugin) \| [Docs](https://github.com/byrnereese/mkdocs-git-committers-plugin/blob/master/README.md)
- installation: `pip install mkdocs-git-committers-plugin`

### [git-latest-tag](https://github.com/agarthetiger/mkdocs_latest_release_plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-latest-release-plugin">

Displays the latest version based on git tags. Replaces `{{ git_latest_version }}` and `{{ git_revision_date }}` with Git-based latest version and revision date info.

- author: Andrew Garner [agarthetiger](https://github.com/agarthetiger)
- links: [Pypi](https://pypi.org/project/mkdocs-latest-release-plugin/) \| [Github](https://github.com/agarthetiger/mkdocs_latest_release_plugin) \| [Docs](https://github.com/agarthetiger/mkdocs_latest_release_plugin/blob/master/docs/docs/index.md)
- installation: `pip install mkdocs-latest-release-plugin`

### [macros](https://github.com/fralau/mkdocs_macros_plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-macros-plugin">

A "Swiss Army knife" of plugins, which brings the power of
[jinja2](http://jinja.pocoo.org/docs/2.10/) to the markdown pages of a MkDocs website.

If the site is under a git repository, this plugin also provides
a wealth of git data in pages, through the `git` object.

- author: Laurent Franceschetti [fralau](https://github.com/fralau)
- links: [Pypi](https://pypi.org/project/mkdocs-macros-plugin/) \| [Github](https://github.com/fralau/mkdocs_macros_plugin) \| [Docs](https://mkdocs-macros-plugin.readthedocs.io/)
- installation: `pip install mkdocs-macros-plugin`

## API documentation building

### [automacdoc](https://github.com/AlexandreKempf/automacdoc/)

Automatically generates API docs from your Python 3 project.

- author: Alexandre Kempf [AlexandreKempf](https://github.com/AlexandreKempf)
- links: [Github](https://github.com/AlexandreKempf/automacdoc/) \| [Docs](https://github.com/AlexandreKempf/automacdoc/blob/master/README.md)
- installation: `pip install git+https://github.com/AlexandreKempf/automacdoc/`

### [mkdocstrings](https://github.com/pawamoy/mkdocstrings)

Automatic documentation from sources, for MkDocs.

- Features
  - **Language agnostic:** `mkdocstrings` is written in Python but is language-agnostic. It means you can use it for any language, as long as you implement a [`handler`](https://mkdocstrings.github.io/handlers/overview/) for it. Currently, we have a [Python handler](https://mkdocstrings.github.io/handlers/python/) and a [Crystal handler](https://mkdocstrings.github.io/crystal/).
  - **Multiple themes support:** each handler can offer multiple themes. Currently, we support the [Material theme](https://squidfunk.github.io/mkdocs-material/) and offer basic support for the `mkdocs` and `readthedocs` themes.
  - **Cross-references to other objects:** `mkdocstrings` makes it possible to reference other headings from your Markdown files with the classic Markdown syntax: `[identifier][]` or `[title][identifier]`. See [autorefs](#autorefs).
  - **Inline injection in Markdown:** instead of generating Markdown files, `mkdocstrings` allows you to inject documentation anywhere in your Markdown contents. The syntax is simple: `::: identifier` followed by a 4-spaces indented YAML configuration block.
  - **...and more!**
- author: Timothée Mazzucotelli [pawamoy](https://github.com/pawamoy)
- links: [Pypi](https://pypi.org/project/mkdocstrings/) \| [Github](https://github.com/pawamoy/mkdocstrings) \| [Docs](https://pawamoy.github.io/mkdocstrings)
- installation: `pip install mkdocstrings`

### [mkdoxy](https://github.com/JakubAndrysek/MkDoxy/)
<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdoxy">

**MkDocs + Doxygen** = easy documentation generator with **code snippets**.
Generate documentation based od Doxygen comments and code snippets in your markdown files.

- Features
  - **Easy to use:** just add `mkdoxy` to your `mkdocs.yml` and config path to your project `src` folder.
  - **Code snippets:** `mkdoxy` supports code snippets in your documentation. Just add `::: <project_name>.<command_name>` to your markdown file and `mkdoxy` will generate code just in the place where you want it. Inspired from [mkdocstrings](https://mkdocstrings.github.io/).
  - **Multiple projects:** `mkdoxy` supports multiple projects. You can add multiple source folders and generate documentation for all of them. For example, you can generate documentation for your C++ project and your Python project like in [this example](https://mkdoxy-demo.kubaandrysek.cz/api/).
  - **Custom API documentation structure** is allowed using Jinja2 templates. You can add your own templates and generate documentation in any structure you want. In the testing phase!
- author: Jakub Andrýsek [JakubAndrysek](https://github.com/JakubAndrysek)
- links: [Pypi](https://pypi.org/project/mkdoxy/) \| [Github](https://github.com/JakubAndrysek/MkDoxy/) \| [Docs](https://mkdoxy.kubaandrysek.cz/) \| [Demo](https://mkdoxy-demo.kubaandrysek.cz/)
- installation: `pip install mkdoxy`

### [MkAutoDoc](https://github.com/tomchristie/mkautodoc)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkautodoc">

A Markdown extension which adds autodoc style support, for use with MkDocs.

- author: Tom Christie [tomchristie](https://github.com/tomchristie)
- links: [PyPI](https://pypi.org/project/mkautodoc/) \ [GitHub](https://github.com/tomchristie/mkautodoc)
- installation: `pip install mkautodoc`

### [doxygen](https://github.com/pieterdavid/mkdocs-doxygen-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-doxygen-plugin">

Allows to generate Doxygen documentation as part of the build process.
Doxygen is run (post-build) for each entry in the `packages` configuration entry
(a list of mappings) and the html output moved to a subdirectory of `site_dir`,
with the same name as the entry’s key.

- author: Pieter David [pieterdavid](https://github.com/pieterdavid)
- links: [Github](https://github.com/pieterdavid/mkdocs-doxygen-plugin) \| [Docs](https://github.com/pieterdavid/mkdocs-doxygen-plugin/blob/master/README.md)
- installation: `pip install git+https://github.com/pieterdavid/mkdocs-doxygen-plugin`

### [dodoc](https://github.com/plasmatech8/Python-Mkdocs-Autodoc-Plugin)

An low-effort attempt to create autodocumentation of class and function definitions/docstrings.

- author: Mark Connelly [plasmatech8](https://github.com/plasmatech8)
- links: [Github](https://github.com/plasmatech8/Python-Mkdocs-Autodoc-Plugin) \| [Docs](https://github.com/plasmatech8/Python-Mkdocs-Autodoc-Plugin/blob/master/README.md)
- installation: `pip install git+https://github.com/plasmatech8/Python-Mkdocs-Autodoc-Plugin`

### [inari](https://github.com/tkamenoko/inari)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/inari">

Write docstrings in Markdown.

- author: T.Kameyama [tkamenoko](https://github.com/tkamenoko/)
- links: [Pypi](https://pypi.org/project/inari/) \| [Github](https://github.com/tkamenoko/inari) \| [Docs](https://tkamenoko.github.io/inari/)
- installation: `pip install inari`

### [mktheapidocs](https://pypi.org/project/mktheapidocs/)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mktheapidocs">

Generate markdown API documentation from Numpydoc docstrings.

- author: Jonathan Gray [greenape](https://github.com/greenape)
- links: [Pypi](https://pypi.org/project/mktheapidocs/) \| [Github](https://github.com/greenape/mktheapidocs) \| [Docs](https://github.com/greenape/mktheapidocs/blob/master/README.md)
- installation: `pip install mktheapidocs`

### [MkApi](https://github.com/daizutabi/mkapi/)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkapi">

Generate API documentation from Markdown docstrings. MkApi supports two styles of docstrings: [Google](http://google.github.io/styleguide/pyguide.html#38-comments-and-docstrings) and [NumPy](https://numpydoc.readthedocs.io/en/latest/format.html#docstring-standard). 

- Features of MkApi are:

  * **Section syntax**: Supported sections are `Args`, `Arguments`, `Attributes`, `Example[s]`, `Note[s]`, `Parameters`, `Raises`, `Returns`, `References`, `Todo`, `Warning[s]`, `Warns`, and `Yields`.
  * **Type annotation**: If you write your function such as `def func(x: int) -> str:`, you don't need write type(s) in `Args`, `Parameters`, `Returns`, or `Yields` section again. You can overwrite the type annotation in the corresponding docstring.
  * **Object type inspection**: MkApi plugin creates `CLASS`, `DATACLASS`, `FUNCTION`, `GENERATOR`, or `METHOD` prefix for each object.
  * **Attribute inspection**: If you write attributes with description as comment in `__init__()`, Attributes section is automatically created.
  * **Docstring inheritance**: Docstring of a subclass can inherit parameters and attributes description from its superclasses.
  * **Page mode**: Comprehensive API documentation for your project, in which objects are linked to each other by type annotation.

- author: Daizu [daizutabi](https://github.com/daizutabi)
- links: [PyPI](https://pypi.org/project/mkapi/) \| [Github](https://github.com/daizutabi/mkapi/) \| [Docs](https://mkapi.daizutabi.net/)
- installation: `pip install mkapi`

## Authoring

### [edit_url](https://gitlab.com/paulrbr/mkdocs-edit-url/) (paulrbr)

Adds the ability to use a `edit_url:` meta field in your markdown pages. Meaning you can override the default `edit_url` value built by MkDocs (from the [`edit_uri` configuration option](https://www.mkdocs.org/user-guide/configuration/#edit_uri)).
This is particularly useful if some of your documentation pages are taken from another source (another repository, a external wiki such as github/gitlab…).

- author: [paulrbr](https://gitlab.com/paulrbr)
- links: [Gitlab](https://gitlab.com/paulrbr/mkdocs-edit-url/) \| [Docs](https://gitlab.com/paulrbr/mkdocs-edit-url/blob/master/README.md)
- installation: `pip install git+https://gitlab.com/paulrbr/mkdocs-edit-url/`

### [edit_url](https://github.com/dhis2/dhis2-docs/blob/master/tools/python/edit_url/) (dhis2)

Read a page’s metadata to search for a field called `edit_url` and forces to use that value when generating the docs as the `edit_url` (behind the edit button).

- author: DHIS2 [dhis2](https://github.com/dhis2)
- links: [Github](https://github.com/dhis2/dhis2-docs/blob/master/tools/python/edit_url/) \| [Docs](https://github.com/dhis2/dhis2-docs/blob/master/tools/python/edit_url/README.md)

### [vim-md-tags](https://pypi.org/project/mkdocs-vim-md-tags-plugin/)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-vim-md-tags-plugin">

Creates a vim tag file of all markdown files for autocompleting and navigating through markdown pages in `vim`.

- author: Zach Hannum [midnightprioriem](https://github.com/midnightprioriem)
- links: [Pypi](https://pypi.org/project/mkdocs-vim-md-tags-plugin/) | [Github](https://github.com/midnightprioriem/mkdocs-vim-md-tags-plugin) | [Docs](https://github.com/midnightprioriem/mkdocs-vim-md-tags-plugin/blob/master/README.md)
- installation: `pip install mkdocs-vim-md-tags-plugin`


## PDF & site conversion

### [mkdocs-with-pdf](https://github.com/orzih/mkdocs-with-pdf)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-with-pdf.svg">

This plugin will generate a single PDF file from your MkDocs repository.

- author: [orzih](https://github.com/orzih)
- links: [Pypi](https://pypi.org/project/mkdocs-with-pdf/) \| [Github](https://github.com/orzih/mkdocs-with-pdf)
- installation: `pip install mkdocs-with-pdf`

### [mkpdfs](https://github.com/comwes/mkpdfs-mkdocs-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkpdfs">

Generate nice documentation PDFs. What makes this plugin different to other MkDocs pdf generator plugins, is that it’s not dependent to a given plugin and may work with absolutely any MkDocs theme. depends on WeasyPrint which depends on cairo, Pango and GDK-PixBuf. They need to be installed separately.

- author: Gerry Ntabuhashe [comwes](https://github.com/comwes)
- links: [Pypi](https://pypi.org/project/mkpdfs-mkdocs/) \| [Github](https://github.com/comwes/mkpdfs-mkdocs-plugin) \| [Docs](https://comwes.github.io/mkpdfs-mkdocs-plugin/)
- installation: `pip install mkpdfs-mkdocs`

### [pdf-export](https://github.com/zhaoterryy/mkdocs-pdf-export-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-pdf-export-plugin">

Exports content pages as PDF files. The pdf-export plugin will export all markdown pages in your MkDocs repository as PDF files using [WeasyPrint](http://weasyprint.org/). The exported documents support many advanced features missing in most other PDF exports, such as a PDF Index and support for [CSS paged media module](https://drafts.csswg.org/css-page-3/).

- author: Terry Zhao [zhaoterryy](https://github.com/zhaoterryy)
- links: [Pypi](https://pypi.org/project/mkdocs-pdf-export-plugin/) \| [Github](https://github.com/zhaoterryy/mkdocs-pdf-export-plugin) \| [Docs](https://github.com/zhaoterryy/mkdocs-pdf-export-plugin/blob/master/README.md)
- installation: `pip install mkdocs-pdf-export-plugin`

### [print-site](https://github.com/timvink/mkdocs-print-site-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-print-site-plugin">

Adds an additional page that combines all pages, allowing easy exports to PDF and standalone HTML.

- author: Tim Vink [timvink](https://github.com/timvink)
- links: [Pypi](https://pypi.org/project/mkdocs-print-site-plugin/) \| [Github](https://github.com/timvink/mkdocs-print-site-plugin) \| [Docs](https://timvink.github.io/mkdocs-print-site-plugin/)
- installation: `pip install mkdocs-print-site-plugin`

### [mk2pdf-export](https://github.com/HaoLiuHust/mkdocs-mk2pdf-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-mk2pdf-plugin">

The plugin will export all markdown pages in your MkDocs repository as PDF files using pandoc. The exported documents support many advanced features missing in most other PDF exports, such as PDF navigation, PDF pagenum.

- author: Liu, Hao [HaoLiuHust](https://github.com/HaoLiuHust)
- links: [Pypi](https://pypi.org/project/mkdocs-mk2pdf-plugin/) \| [Github](https://github.com/HaoLiuHust/mkdocs-mk2pdf-plugin) \| [Docs](https://github.com/HaoLiuHust/mkdocs-mk2pdf-plugin/blob/master/README.md)
- installation: `pip install mkdocs-mk2pdf-plugin`

### [pdf-with-js](https://github.com/smaxtec/mkdocs-pdf-with-js-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-pdf-with-js-plugin">

Lets you export your documentation as PDF with rendered JavaScript content. This is very useful if you want to have your mermaid diagrams in your pdf documents as well. A download link will be added to the top of your documentation.

- author: Stefan Brandstaetter [smaXtecStefan](https://github.com/smaXtecStefan)
- links: [PyPI](https://pypi.org/project/mkdocs-pdf-with-js-plugin/) | [Github](https://github.com/smaxtec/mkdocs-pdf-with-js-plugin) | [Docs](https://github.com/smaxtec/mkdocs-pdf-with-js-plugin/blob/master/README.md)
- installation: `pip install mkdocs-pdf-with-js-plugin`

### [cordova](https://gitlab.com/lramage/mkdocs-cordova-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-cordova-plugin">

Deploys documentation to any mobile device via [Apache Cordova](https://cordova.apache.org/).

Apache Cordova (formerly PhoneGap) is a mobile application development framework that enables software programmers to build applications for mobile devices using CSS3, HTML5, and JavaScript instead of relying on platform-specific APIs like those in Android, iOS, or Windows Phone.

This plugin is under development, but it is tested and it should probably work for you.

- author: Lucas Ramage [lramage](https://gitlab.com/lramage)
- links: [Gitlab](https://gitlab.com/lramage/mkdocs-cordova-plugin) \| [Docs](https://gitlab.com/lramage/mkdocs-cordova-plugin/blob/master/README.md)
- installation: `pip install git+https://gitlab.com/lramage/mkdocs-cordova-plugin`

### [helm-repo](https://pypi.org/project/mkdocs-helm/)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-helm">

Turns docs website into [Helm](https://helm.sh/) repository

- author: [M00nF1sh](https://github.com/M00nF1sh)
- links: [Pypi](https://pypi.org/project/mkdocs-helm/) \| [Github](https://github.com/M00nF1sh/mkdocs-helm)
- installation: `pip install mkdocs-helm`

## Blogging

### [blog](https://github.com/andyoakley/mkdocs-blog)

Allows mkdocs to be used as a simple blog. Assumes blog content is laid out in a standardized format with numeric years and months as follows: `docs/<year>/<month>/page.md`. Within a month, file modification time is used to provide chronological ordering. Enables jinja2 templating. Generates a simple RSS feed for recent content.

- author: Andy Oakley [andyoakley](https://github.com/andyoakley)
- links: [Github](https://github.com/andyoakley/mkdocs-blog) \| [Docs](https://github.com/andyoakley/mkdocs-blog/blob/master/README.md)
- installation: `pip install git+https://github.com/andyoakley/mkdocs-blog`

### [Blogs for MkDocs](https://github.com/fmaida/mkdocs-blog-plugin)

This plugin for MkDocs allows you to keep a really simple blog section inside your documentation site.

- author: Francesco Maida [fmaida](https://github.com/fmaida)
- links: [Github](https://github.com/fmaida/mkdocs-blog-plugin) \| [Docs](https://github.com/fmaida/mkdocs-blog-plugin/blob/master/README.rst)
- installation: `pip install git+https://github.com/fmaida/mkdocs-blog-plugin`

### [RSS feeds](https://pypi.org/project/mkdocs-rss-plugin/)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-rss-plugin">

Generates RSS 2.0 feeds (latest created and updated pages) using Git log.

- author: [Guts](https://github.com/guts)
- links: [Pypi](https://pypi.org/project/mkdocs-rss-plugin/) | [Github](https://github.com/Guts/mkdocs-rss-plugin/) | [Documentation](https://guts.github.io/mkdocs-rss-plugin/)
- installation: `pip install mkdocs-rss-plugin`

### [mkdocs-newsletter](https://lyz-code.github.io/mkdocs-newsletter/)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-newsletter">

Creates daily, weekly, monthly and yearly rich newsletter articles with the
changes of each period. Those pages, stored under the `Newsletters` section, are
filled with the changes extracted from the commit messages of the git history.
The changes are grouped by categories, subcategories and then by file using the
order of the site's navigation structure. RSS feeds are also created for each
newsletter type, so it's easy for people to keep updated with the evolution of
the site.

- author: [Lyz](https://github.com/lyz-code)
- links: [PyPI](https://pypi.org/project/mkdocs-newsletter/) | [Github](https://github.com/lyz-code/mkdocs-newsletter/) | [Docs](https://lyz-code.github.io/mkdocs-newsletter/)
- installation: `pip install mkdocs-newsletter`

### [mkdocs-blogging-plugin](https://github.com/liang2kl/mkdocs-blogging-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-blogging-plugin">

Generates a blog page listing selected pages by time, with customization support.

- author: Liang Yesheng [liang2kl](https://github.com/liang2kl)
- links: [PyPI](https://pypi.org/project/mkdocs-blogging-plugin/) | [Github](https://github.com/liang2kl/mkdocs-blogging-plugin)
- installation: `pip install mkdocs-blogging-plugin`

### [Social cards](https://squidfunk.github.io/mkdocs-material/setup/setting-up-social-cards/) (for [mkdocs-material](https://squidfunk.github.io/mkdocs-material/))

Social cards, also known as social previews, are images that are displayed when a link to your project documentation is shared on social media. Material for MkDocs can generate beautiful social cards automatically, using the colors, fonts, and logo defined in `mkdocs.yml`.

- author: [squidfunk](https://github.com/squidfunk)
- links: [GitHub](https://github.com/squidfunk/mkdocs-material)
- installation: see [documentation](https://squidfunk.github.io/mkdocs-material/setup/setting-up-social-cards/)

----

## Web services

### [Swagger UI Tag](https://github.com/blueswen/mkdocs-swagger-ui-tag)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-swagger-ui-tag">

Support for add [Swagger UI](https://github.com/swagger-api/swagger-ui) in page.

- author: Blueswen Liu [blueswen](https://github.com/blueswen)
- links: [PyPI](https://pypi.org/project/mkdocs-swagger-ui-tag/) | [Github](https://github.com/blueswen/mkdocs-swagger-ui-tag) | [Demo](https://blueswen.github.io/mkdocs-swagger-ui-tag/)
- installation: `pip install mkdocs-swagger-ui-tag`

### [swagger](https://github.com/allevo/mkdocs-swagger-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-swagger-plugin">

Lets you create a form to invoke APIs from [swagger](https://swagger.io/) definition easily.

- author: Tommaso Allevi [allevo](https://github.com/allevo)
- links: [Github](https://github.com/allevo/mkdocs-swagger-plugin) \| [Docs](https://github.com/allevo/mkdocs-swagger-plugin/blob/master/README.md)
- installation: `pip install git+https://github.com/allevo/mkdocs-swagger-plugin`

### [factsheet](https://github.com/inuits/mkdocs-factsheet)

Generates overviews from YAML descriptions, intended for micro-services and their deployments.

- author: Jakub Zárybnický [inuits](https://github.com/inuits)
- links: [Github](https://github.com/inuits/mkdocs-factsheet) \| [Docs](https://github.com/inuits/mkdocs-factsheet/blob/master/mkdocs_factsheet/factsheet.py)
- installation: `pip install git+https://github.com/inuits/mkdocs-factsheet`

### [ko-fi-button](https://pypi.org/project/mkdocs-ko-fi-button-plugin/)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-ko-fi-button-plugin">

Lets you add a Ko-fi button with configurable text and color.

- author: Tony Bergh [berghton](https://gitlab.com/berghton/)
- links: [PyPI](https://pypi.org/project/mkdocs-ko-fi-button-plugin/) | [GitLab](https://gitlab.com/berghton/mkdocs-ko-fi-button-plugin/) | [Docs](https://gitlab.com/berghton/mkdocs-ko-fi-button-plugin/-/blob/master/README.md)
- installation: `pip install mkdocs-ko-fi-button-plugin`

## Citations & bibliography

### [bibtex](https://github.com/materialsproject/mkdocs-bibtex)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-bibtex">

Citation management using bibtex.

- author: Materials Project [materialsproject](https://github.com/materialsproject)
- links: [Github](https://github.com/materialsproject/mkdocs-bibtex) \| [Docs](https://github.com/materialsproject/mkdocs-bibtex/blob/master/README.md)
- installation: `pip install mkdocs-bibtex`

## Images, Tables, Charts & Graphs

### [img2fig](https://github.com/stuebersystems/mkdocs-img2fig-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-img2fig-plugin">

Converts markdown encoded images like

```markdown
![An image caption](\assets\images\my-image.png)
```

into

```html
<figure class="figure-image">
  <img src="\assets\images\my-image.png" alt="An image caption" />
  <figcaption>An image caption</figcaption>
</figure>
```

- author: Stüber Systems [stuebersystems](https://github.com/stuebersystems)
- links: [Github](https://github.com/stuebersystems/mkdocs-img2fig-plugin) \| [Docs](https://github.com/stuebersystems/mkdocs-img2fig-plugin/blob/develop/README.md)
- installation: `pip install git+https://github.com/stuebersystems/mkdocs-img2fig-plugin`

### [import-statement](https://github.com/Rj40x40/mkdocs-import-statement-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-import-statement-plugin">

Support `@import "file"` statement to directly insert a jpg/gif/png file as image, and a csv file as a table.

- author: Rj40x40 [Rj40x40](https://github.com/Rj40x40)
- links: [PyPI](https://pypi.org/project/mkdocs-import-statement-plugin/) | [Github](https://github.com/Rj40x40/mkdocs-import-statement-plugin) | [Docs](https://github.com/Rj40x40/mkdocs-import-statement-plugin/blob/main/README.md)
- installation: `pip install mkdocs-import-statement-plugin`

### [table-reader](https://github.com/timvink/mkdocs-table-reader-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-table-reader-plugin">

Adds a `{{ read_csv('table.csv') }}` markdown tag to directly insert CSV files in a page.

- author: Tim Vink [timvink](https://github.com/timvink)
- links: [PyPi](https://pypi.org/project/mkdocs-table-reader-plugin/) \| [Github](https://github.com/timvink/mkdocs-table-reader-plugin) \| [Docs](https://github.com/timvink/mkdocs-table-reader-plugin/blob/master/README.md)
- installation: `pip install mkdocs-table-reader-plugin`


### [charts](https://github.com/timvink/mkdocs-charts-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-charts-plugin">

Mkdocs plugin to add charts to your pages.

- author: Tim Vink [timvink](https://github.com/timvink)
- links: [PyPi](https://pypi.org/project/mkdocs-charts-plugin/) \| [Github](https://github.com/timvink/mkdocs-charts-plugin) \| [Docs](https://timvink.github.io/mkdocs-charts-plugin/)
- installation: `pip install mkdocs-charts-plugin`

### [drawio-exporter](https://github.com/LukeCarrier/mkdocs-drawio-exporter)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-drawio-exporter">

Exports your Draw.io diagrams at build time for easier embedding into your documentation. Just embed them like any other image.

- author: Luke Carrier [LukeCarrier](https://github.com/LukeCarrier)
- links: [Pypi](https://pypi.org/project/mkdocs-drawio-exporter/) \| [Github](https://github.com/LukeCarrier/mkdocs-drawio-exporter) \| [Docs](https://github.com/LukeCarrier/mkdocs-drawio-exporter/blob/master/README.md)
- installation: `pip install mkdocs-drawio-exporter`

### [markdownmermaid](https://github.com/pugong/mkdocs-mermaid-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-mermaid-plugin">

This is a mkdocs plugin that could enable the mermaid graph in the markdown file.

- author: PuGong [pugong](https://github.com/pugong)
- links: [Pypi](https://pypi.org/project/mkdocs-mermaid-plugin/) \| [Github](https://github.com/pugong/mkdocs-mermaid-plugin) \| [Docs](https://github.com/pugong/mkdocs-mermaid-plugin/blob/master/README.md)
- installation: `pip install mkdocs-mermaid-plugin`

### [mermaid2](https://github.com/fralau/mkdocs-mermaid2-plugin)

![PyPI - Downloads](https://img.shields.io/pypi/dm/mkdocs-mermaid2-plugin)

An expanded mkdocs plugin (based on the excellent [markdownmermaid](https://github.com/pugong/mkdocs-mermaid-plugin)) for rendering mermaid graphs. It features improved documentation and it is now possible to define arguments that will be passed to the `mermaid.initialize(...)` sequence.

- author: Laurent Franceschetti [fralau](https://github.com/fralau)
- links: [Pypi](https://pypi.org/project/mkdocs-mermaid2-plugin/) \|  [Github](https://github.com/fralau/mkdocs-mermaid2-plugin) \| [Docs](https://github.com/fralau/mkdocs-mermaid2-plugin/blob/master/README.md)
- installation: `pip install mkdocs-mermaid2-plugin`

### [markdownwavedrom](https://github.com/kuri65536/mkdocs-wavedrom-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-wavedrom-plugin">

Renders waveform charts in the wavedrom style.

- author: Shimoda dragon [kuri65536](https://github.com/kuri65536)
- links: [Pypi](https://pypi.org/project/mkdocs-wavedrom-plugin/) \| [Github](https://github.com/kuri65536/mkdocs-wavedrom-plugin) \| [Docs](https://github.com/kuri65536/mkdocs-wavedrom-plugin/blob/master/README.md)
- installation: `pip install mkdocs-wavedrom-plugin`

### [build_plantuml](https://pypi.org/project/mkdocs-build-plantuml-plugin/)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-build-plantuml-plugin">

Helps building plantuml images.

- author: Christoph Galler [christo-ph](https://github.com/christo-ph)
- links: [Pypi](https://pypi.org/project/mkdocs-build-plantuml-plugin/) \| [Github](https://github.com/christo-ph/mkdocs_build_plantuml) \| [Docs](https://github.com/christo-ph/mkdocs_build_plantuml/blob/master/README.md)
- installation: `pip install mkdocs-build-plantuml-plugin`

### [sequence-js](https://github.com/fcannizzaro/mkdocs-sequence-js-plugin)

Renders [js-sequence-diagrams](https://bramp.github.io/js-sequence-diagrams/) blocks.

- author: Francesco Saverio Cannizzaro [fcannizzaro](https://github.com/fcannizzaro/)
- links: [Github](https://github.com/fcannizzaro/mkdocs-sequence-js-plugin) | [Docs](https://github.com/fcannizzaro/mkdocs-sequence-js-plugin/blob/master/README.md)
- installation `pip install git+https://github.com/fcannizzaro/mkdocs-sequence-js-plugin`

### [kroki](https://github.com/AVATEAM-IT-SYSTEMHAUS/mkdocs-kroki-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-kroki-plugin">

Renders [Kroki-diagram](https://kroki.io/) blocks.  
Kroki provides a unified API with support for BlockDiag (BlockDiag, SeqDiag, ActDiag, NwDiag, PacketDiag, RackDiag), BPMN, Bytefield, C4 (with PlantUML), Ditaa, Erd, Excalidraw, GraphViz, Mermaid, Nomnoml, Pikchr, PlantUML, SvgBob, UMLet, Vega, Vega-Lite, WaveDrom... and more to come!

- author: Benjamin Bittner [b-bittner](https://github.com/b-bittner)
- links: [Kroko](https://kroki.io) | [Pypi](https://pypi.org/project/mkdocs-kroki-plugin/) | [Github](https://github.com/AVATEAM-IT-SYSTEMHAUS/mkdocs-kroki-plugin) | [Docs](https://github.com/AVATEAM-IT-SYSTEMHAUS/mkdocs-kroki-plugin/blob/main/README.md)
- installation `pip install mkdocs-kroki-plugin`

### [MkDocs GLightbox](https://github.com/blueswen/mkdocs-glightbox)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-glightbox">

Support image lightbox with [GLightbox](https://github.com/biati-digital/glightbox).

GLightbox is pure Javascript lightbox library with mobile support.

- author: Blueswen Liu [blueswen](https://github.com/blueswen)
- links: [PyPI](https://pypi.org/project/mkdocs-glightbox/) | [Github](https://github.com/blueswen/mkdocs-glightbox) | [Demo](https://blueswen.github.io/mkdocs-glightbox/)
- installation: `pip install mkdocs-glightbox`

### [plotly charts](https://github.com/haoda-li/mkdocs-plotly-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-plotly-plugin">

Mkdocs plugin to embed plotly charts to your pages using the plotly JSON export.

- author: Haoda Li [haoda-li](https://github.com/haoda-li)
- links: [PyPi](https://pypi.org/project/mkdocs-plotly-plugin/) \| [Github](https://github.com/haoda-li/mkdocs-plotly-plugin) \| [Docs](https://haoda-li.github.io/mkdocs-plotly-plugin/)
- installation: `pip install mkdocs-plotly-plugin`

### [mkdocs-excel-plugin](https://github.com/Wangjunyu/mkdocs-excel-plugin)

  [![PyPI 
  version](https://badge.fury.io/py/mkdocs-excel-plugin.svg)](https://badge.fury.io/py/mkdocs-excel-plugin)

  A MkDocs plugin that renders Excel files as beautiful HTML tables with complete style preservation including
  colors, fonts, borders, and merged cells.

  *   author: Wangjunyu [Wangjunyu](https://github.com/Wangjunyu)
  *   links: [PyPI](https://pypi.org/project/mkdocs-excel-plugin/) |
  [Github](https://github.com/Wangjunyu/mkdocs-excel-plugin) |
  [Docs](https://github.com/Wangjunyu/mkdocs-excel-plugin#readme)
  *   installation: `pip install mkdocs-excel-plugin`

## Other

### [mkdocs-tooltips](https://roipoussiere.frama.io/mkdocs-tooltips/)

Add and customize tooltips in MkDocs.

- author: Nathanaël Jourdane [@roipoussiere](https://framagit.org/roipoussiere)
- links: [Documentation](https://roipoussiere.frama.io/mkdocs-tooltips/) \| [GitLab](https://framagit.org/roipoussiere/mkdocs-tooltips)
- installation: `pip install mkdocs-tooltips`

### [mkdocs-coverage](https://github.com/pawamoy/mkdocs-coverage)

Integrate your coverage HTML report into your MkDocs site.

- author: Timothée Mazzucotelli [@pawamoy](https://github.com/pawamoy)
- links: [Pypi](https://pypi.org/project/mkdocs-coverage/) \| [Github](https://github.com/pawamoy/mkdocs-coverage) \| [Docs](https://pawamoy.github.io/mkdocs-coverage)
- installation: `pip install mkdocs-coverage`

### [mkdocs-spellcheck](https://github.com/pawamoy/mkdocs-spellcheck)

Spell check your pages.

- author: Timothée Mazzucotelli [pawamoy](https://github.com/pawamoy)
- links: [Pypi](https://pypi.org/project/mkdocs-spellcheck/) \| [Github](https://github.com/pawamoy/mkdocs-spellcheck) \| [Docs](https://pawamoy.github.io/mkdocs-spellcheck)
- installation: `pip install mkdocs-spellcheck`

### [webmsx](https://github.com/fmaida/webmsx-mkdocs-plugin)

Replaces custom tags with web players that launch the WebMSX game emulator.

- author: Francesco Maida [fmaida](https://github.com/fmaida)
- links: [Github](https://github.com/fmaida/webmsx-mkdocs-plugin)
- installation: `pip install git+https://github.com/fmaida/webmsx-mkdocs-plugin`

### [pico-8](https://github.com/fmaida/pico8-mkdocs-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/pico8-mkdocs-plugin">

Looks in each MkDocs article for the presence of a tag like this `{{ pico-8: 12345 }}`. Then, it will replace it with a web player that will allow the reader of a page to enjoy pico-8 games through the page.

- author: Francesco Maida [fmaida](https://github.com/fmaida)
- links: [PyPI](https://pypi.org/project/pico8-mkdocs-plugin/) \| [Github](https://github.com/fmaida/pico8-mkdocs-plugin) \| [Docs](https://github.com/fmaida/pico8-mkdocs-plugin/blob/master/README.md)
- installation: `pip install pico8-mkdocs-plugin`

### [file-selector](https://pypi.org/project/mkdocs-file-selector/)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-file-selector">

_No description at this point._

- author: Avente LLC
- links: [PyPI](https://pypi.org/project/mkdocs-file-selector/)
- installation: `pip install mkdocs-file-selector`

### [same-dir](https://github.com/oprypin/mkdocs-same-dir)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-same-dir">

Allows placing **mkdocs.yml** into the same directory as documentation sources (**docs/**).
 
- author: Oleh Prypin [oprypin](https://github.com/oprypin)
- links: [PyPI](https://pypi.org/project/mkdocs-same-dir/) | [GitHub](https://github.com/oprypin/mkdocs-same-dir) | [Docs](https://oprypin.github.io/mkdocs-same-dir/) | [Example](https://github.com/oprypin/mkdocs-same-dir/tree/master/example)
- installation: `pip install mkdocs-same-dir`


### [ThumbnailMaker](https://pypi.org/project/mkdocs-thumbnails/)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-thumbnails">

Provides a mechanism to indicate, in Markdown, the desire for PDF files and YouTube links to have a thumbnail image, automatically generated/downloaded.

- author: Norman Lorrain [normanlorrain](https://github.com/normanlorrain)
- links: [PyPI](https://pypi.org/project/mkdocs-thumbnails/) | [Github](https://github.com/normanlorrain/mkdocs-thumbnails) | [Docs](https://github.com/normanlorrain/mkdocs-thumbnails#readme)
- installation: `pip install mkdocs-thumbnails`

### [badges](https://github.com/six-two/mkdocs-badges)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-badges">

Add badges to your pages.

- author: [six-two](https://github.com/six-two)
- links: [PyPI](https://pypi.org/project/mkdocs-badges/) | [Github](https://github.com/six-two/mkdocs-badges) | [Docs](https://mkdocs-badges.six-two.dev/)
- installation: `pip install mkdocs-badges`

### [placeholder](https://github.com/six-two/mkdocs-placeholder-plugin)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/mkdocs-placeholder-plugin">

Add placeholders to your pages, that can dynamically be replaced with values supplied by the site's visitors.

- author: [six-two](https://github.com/six-two)
- links: [PyPI](https://pypi.org/project/mkdocs-placeholder-plugin/) | [Github](https://github.com/six-two/mkdocs-placeholder-plugin) | [Docs](https://mkdocs-placeholder-plugin.six-two.dev/)
- installation: `pip install mkdocs-placeholder-plugin`

## Example & custom plugins

These plugins don’t offer obvious out-of-the-box functionality but may contain useful code that can be adapted for your purposes.

### [your-plugin](https://github.com/byrnereese/mkdocs-plugin-template)

This is a template for a MkDocs plugin.

- author: Byrne Reese [byrnereese](https://github.com/byrnereese)
- links: [GitHub](https://github.com/byrnereese/mkdocs-plugin-template)

### [hello-dolly](https://github.com/fmaida/hello-dolly-mkdocs-plugin)

A very basic MkDocs plugin which substitutes every occurrence of `{{dolly}}` in your documents with random lyrics from the song “Hello Dolly!”.

- author: Francesco Maida [fmaida](https://github.com/fmaida)
- links: [GitHub](https://github.com/fmaida/hello-dolly-mkdocs-plugin) \| [Docs](https://github.com/fmaida/hello-dolly-mkdocs-plugin/blob/master/README.md)
- installation: `pip install git+https://github.com/fmaida/hello-dolly-mkdocs-plugin`

### [tiexport](https://github.com/t-vnznt/tdev/tree/master/mkdocs-tiexport-rename)

Example renaming plugin.

- author: Tim VanZant [t-vnznt](https://github.com/t-vnznt)
- links: [GitHub](https://github.com/t-vnznt/tdev/tree/master/mkdocs-tiexport-rename)

### [mkrename](https://github.com/t-vnznt/tdev/tree/master/mkdocs-mkrename-plugin)

Example renaming plugin.

- author: Tim VanZant [t-vnznt](https://github.com/t-vnznt)
- links: [Github](https://github.com/t-vnznt/tdev/tree/master/mkdocs-mkrename-plugin)

## Additional resources

- Find more MkDocs plugins on **[Wheelodex](https://www.wheelodex.org/entry-points/mkdocs.plugins/)**
- Find more MkDocs plugins on **[Github](https://github.com/search?l=Python&o=desc&q=%22from+mkdocs.plugins+import%22&s=indexed&type=Code)**

_(If you discover an interesting plugin there that isn’t listed here, please add it to this page.)_

### More plugins (links only)

This section contains only simple links to some plugin locations. _Feel free to turn these links into proper entries on this page._

- https://github.com/Netflix/atlas-docs/blob/master/plugins/mkdocs-atlas-formatting-plugin/README.md

## Contributing to this page

If you add info about a new plugin, you may use the following template. The plugins are categorized in some broad categories. Place the info about the plugin into the most appropriate category. If you’re unsure, place it into the “Other” category, or — if it makes sense — add a new category (then also add it in the top list of categories, with a link).

```markdown
### [name-of-plugin](source-to-obtain-plugin) (optional-variant)

<img alt="PyPI - Downloads" src="https://img.shields.io/pypi/dm/<NAME OF YOUR PACKAGE>">

Does this or that. Concise description of what the plugin does,
one paragraph or a few. No need to write “An MkDocs plugin that...”,
just start the sentence with the verb, such as “Adds more headings”
or “Lets you merge” etc.

- author: name-of-author [handle-of-author](url-to-author)
- links: [PyPI](https://pypi.org/project/link-to-plugin-on-pypi/) | [Github](https://github.com/plugin-url) | [Docs](link-to-docs-page-or-readme)
- installation: `pip install plugin-location`
```

As `name-of-plugin` on this page, please use the `mkdocs.plugins` entry point name in `setup.py` (see below), linked to the “best” location where more info about the plugin can be found. If multiple plugins with the same name exist, add an `optional-variant` in parantheses after the linked `name-of-plugin`, for example `(handle-of-author)`.

```python
entry_points={
        'mkdocs.plugins': [
            'name-of-plugin = name_of_module...',
        ]
    },
```

If the plugin is on Pypi, add a `[Pypi](https://pypi.org/project/link-to-plugin-on-pypi/)` link in the `links` line. Follow with additional links, separating them with `|`. Use a short link descriptor such as `Github`, `Gitlab`, `Site`, `Docs`, `Demo` etc.

If the plugin is on PyPI, the `plugin-location` in the `installation` line should be the Pypi package name. If it’s only available as a publicly hosted git repo, the `plugin-location` should be `git+https://url-to-the-public-repo`.
