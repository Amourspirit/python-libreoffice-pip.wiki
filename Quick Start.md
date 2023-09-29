## Create a new repository

Create a new repository by clicking the green "Use this template" button on the repository's GitHub page.

## Update configuration

In the `pyproject.toml` file, update the following fields:


Configure main [config](./pyproject.toml#tooloxtconfig) section.

```toml
[tool.oxt.config]
dist_dir = "dist"
oxt_name = "MyExtension"
```

Configure [token](./pyproject.toml#tooloxttoken) section.

```toml
[tool.oxt.token]
lo_identifier = "org.openoffice.extensions.my_extension"
lo_implementation_name = "MyCoolExtension"
display_name_en_us = "LibreOffice Extension for Cool Things"
description_en_us = "Adds Python code that can do cool things"
publisher_en_us = "MyPublisherName"
publisher_url = "https://github.com/MyPublisherName/python-libreoffice-cool-ext"
update_url_xml = "https://raw.githubusercontent.com/MyPublisherName/python-libreoffice-cool-ext/main/___dist_dir___/___update_file___"
update_url_oxt = "https://raw.githubusercontent.com/MyPublisherName/python-libreoffice-cool-ext/main/___dist_dir___/___oxt_name___.oxt"
log_file = "my_extension.log"
log_name = "My Extension"
lo_pip = "my_extension"
```

Add your python package requirements to the `pyproject.toml` file:

```toml
[tool.oxt.requirements]
typing-extensions = ">=4.7.0"
verr = ">=1.1.2"
```

Configure poetry section.

```toml
name = "My LibreOffice Extension"
version = "1.0.0"
description = "My really cool extension for for LibreOffice"
authors = ["My Name <myname@nonexisting.com>"]
```

See Also: [pyproject.toml](./pyproject.toml)
