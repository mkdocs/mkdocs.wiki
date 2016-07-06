## Proposal

This is a proposal for a Plugin API based on events.

### Plugin Registration

Each Plugin would be packaged as a separate Python lib (distributed on PyPI) and would register as a Plugin via a setuptools entry_point (like [themes do][1] now). Perhaps something like:

[1]: http://www.mkdocs.org/user-guide/custom-themes/#package-layout

```py
entry_points={
    'mkdocs.plugins': [
        'pluginname = some_plugin',
    ]
}
```

The `pluginname` would be the name used by users (in the config file) and `some_plugin` would be the importable plugin itself (perhaps a module or class??).

Note that registering a plugin does not activate it. Like with themes, it only makes MkDocs aware of it. The user still needs to tell MkDocs to use if via the config.

### Activating Plugins

To activate a plugin, the user needs to add it to their config file as an item in the list of `plugins`. A `plugin` item may be one of either a string or an associative array (YAML's key value construct, Python dict). If a string, that string must be the name of a registered (and installed) Plugin with no config settings. If an associative array, The array must have one key which is the plugins name (as registered via an entry_point).  The value would be another associative array of keys and value config settings specific to the plugin. For example:

```yaml
plugins:
    - asimpleplugin
    - fancyplugin:
        setting1: some value
        setting2: other value
```

Plugins will be expected to supply validation for their config settings. The existing config validation may need to be modified to allow nested `Config` classes for this to work.

While plugins may be able to access the entire config (and alter values via post-validation, etc), they would only be permitted to add setting keys nested within their own config object. No global config settings will be permitted to be added by a plugin.

### Events

Plugins work by registering callables with an event. During the build process, MkDocs will come upon events during different stages and call out to the registered callables (passing the config, globals, page, etc) and those callables can modify and return the passed objects. The events available would be (a work in progress):

event       | vars   | Possible usage
----------- | ------ | --------------
pre-config  | ??     | project wide preprossesing
post-config | config | Alter config or prepossessing based on config values
pre-nav     | config, nav-item | Alter/intercept a nav item's creation
post-nav    | config, nav-item, global nav (so far) | Alter a just created nav item
pre-build   | config, global template vars, global nav | Alter global nav, template vars, etc.
pre-page    | config, template, context | Alter single page and/or template
post-page   | config, rendered template | Page specific post-processing
post-build  | config | project wide postprocessing

The specific events may need some work. For example, is the pre/post-page events enough or should we also have pre/post-template events specific to template rendering?