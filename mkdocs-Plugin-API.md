GitHub issue #206 provides some insight into a long planned plugin API. The design and requirements for this API should be stated here.

## Requirements
- Custom YAML Loader (utils.yaml_load)
- Custom Markdown converter (utils.convert_markdown)
- Custom livereload watcher (commands.serve._livereload)

## Proposal
The [Config](https://github.com/mkdocs/mkdocs/blob/master/mkdocs/config/base.py) class seems to be ubiquitous within the framework; it is available in all the functions listed above. Thus, this seems like a good place to construct the plugins system. I am used to object-oriented design, so allowing the user to inherit from Config and tweak it to meet their needs seems like a natural choice. 


Another option is to have set methods within this class (or a Plugins class) that accept functions.

```
Plugins.setYamlLoader(MyYamlLoader)
Plugins.setConvertMarkdown(MyMarkdownConvertFunction)
Plugins.setWatcher(MyWatcher)
```

This class or list of functions could be named 'plugins.py` and just live next to the mkdocs.yml, if it is there it is loaded, otherwise just use the defaults.


