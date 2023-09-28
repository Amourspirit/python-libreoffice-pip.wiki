
<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [Configuration](#configuration)
  - [\[tool.oxt.requirements\]](#tooloxtrequirements)
  - [\[tool.oxt.preinstall.pure\]](#tooloxtpreinstallpure)

<!-- /code_chunk_output -->

## Configuration

The `pyproject.toml` contains all the configuration for this template.

### [tool.oxt.requirements]

This is the section that requirements are entered.
The format is basically the same as `[tool.poetry.dependencies]` uses.
The package name followed by ` = ` and then the version constraint.

If the package you are using has no version constraint then the constraint can be set to empty string or `"==*"`

See Poetry [Dependency specification](https://python-poetry.org/docs/dependency-specification/) for constraint formats

```toml
[tool.oxt.requirements]
typing-extensions = ""
verr = ">=1.1.2"
lxml = "^4.9"
```

### [tool.oxt.preinstall.pure]

This is an optional section.  
Similar to [[tool.oxt.requirements]](#tooloxtrequirements). Any package added here is included in the extension and can be imported in a normal python manor.

During Build the packages in this section are downloaded via pip and copied into the extension.

If `zip_preinstall_pure=true` then during build the downloaded packages are zipped into a zip file named `pure.zip` that is copied into the root of the extension. The extension will add `pure.zip` to the python `sys.path`.

If `zip_preinstall_pure=false` then the downloaded files are copied into `pythonpath` in the root of the extension. LibreOffice automatically adds `pythonpath` into `sys.path`.

The advantage of this method is the packages include here do not have to be pip installed on the end user system. They will be part of the extension.

The disadvantages are the packages and any dependencies must be %100 pure python scripts (unless your are building on the same hardware and os that the extension will be limited to) due to how binaries are handled on different platforms.

```toml
[tool.oxt.preinstall.pure]
verr = ">=1.1.2"
ooodev = ">=0.12"
```
