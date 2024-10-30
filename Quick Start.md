## Quick Start Steps

1. Create a new repository from this template.
2. Run in Codespace or Dev Container.
3. Running Locally
4. Update configuration
5. Clean up OXT
6. Icons

### Step 1. Create a new repository

Create a new repository by clicking the green "Use this template" button on the repository's GitHub page.

### Step 2. Run in Codespace or Dev Container

Because this project is a template of [Live LibreOffice Python](https://github.com/Amourspirit/live-libreoffice-python) is is possible to run this project in a Codespace or a Dev Container. This is not required. All of the following steps can be done right in the Codespace. Of course that project can also be cloned to your local machine and run there.

The default port is `3020`. See [Opening LibreOffice in Vs Code](https://github.com/Amourspirit/live-libreoffice-python/wiki/Getting-Started#opening-libreoffice-in-vs-code)

**Note** the default port of the SDK development container is `3022`.

When starting a Codespace or Dev Container select `LibreOffice Python App` from the list of containers.
The `LibreOffice Python App SDK` container is used to build `*.idl` files into `*.rdb` files.
Hint: After you compile `*.idl` files into `*.rdb` files via the SDK development container copy the `*.rdb` files into the `./oxt` folder. Then you do no need the SDK and you can build using `python -m make build -i`



See Also: Live LibreOffice Python [Getting Started](https://github.com/Amourspirit/live-libreoffice-python/wiki/Getting-Started)

### Step 3. Running Locally

Clone your new repository to your local machine.

This project used [poetry](https://python-poetry.org/) to manage the python packages. If you are not familiar with poetry, it is a python package manager that is similar to npm for nodejs or pip for python.

After your project is cloned run the following command to create and virtual environment and install dependencies.

```bash
poetry install
```

See Also: Guide [Configure a Poetry environment](https://python-ooo-dev-tools.readthedocs.io/en/latest/guide/virtual_env/poetry_env.html)

### Step 4. Update configuration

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
display_name = "LibreOffice Extension for Cool Things"
description = "Adds Python code that can do cool things"
publisher = "MyPublisherName"
publisher_url = "https://github.com/MyPublisherName/python-libreoffice-cool-ext"
update_url_xml = "https://raw.githubusercontent.com/MyPublisherName/python-libreoffice-cool-ext/main/___dist_dir___/___update_file___"
update_url_oxt = "https://raw.githubusercontent.com/MyPublisherName/python-libreoffice-cool-ext/main/___dist_dir___/___oxt_name___.oxt"
log_file = "my_extension.log"
log_name = "My Extension"
lo_pip = "my_extension"
```

Configure [publisher](./pyproject.toml#tooloxtlocalepublisher), [name](./pyproject.toml#tooloxtlocalename) and [desc](./pyproject.toml#tooloxtlocaledesc) sections.

Remove existing packages and add your python package requirements to the `pyproject.toml` file:

```toml
[tool.oxt.requirements]
verr = ">=1.1.2"
```

See Also: [[tool.oxt.requirements]](pyproject.toml#tooloxtrequirements)

Configure poetry section.

```toml
[tool.poetry]
name = "My LibreOffice Extension"
version = "1.0.0"
description = "My really cool extension for for LibreOffice"
authors = ["My Name <myname@nonexisting.com>"]
```

See Also: [pyproject.toml](./pyproject.toml)

### Step 5. Clean up OXT

The `oxt` directory contains a sub-directory named `pythonpath` with a snippet of code for example purposes.
If you are not replacing this code then delete the `pythonpath` sub-directory.

### Step 6. Icons

`oxt/icons` contains three icons. These are the icons for your extension. They should be replaced with your custom icons.

- `icon.png` is a `42x42` pixel file.
- `icon26.png` is a `26x26` pixel file.
- `icon16.png` is a `16x16` pixel file.

## Build the extension

Build the extension by running the following command:

```bash
python -m make build
```

Because we set the `dist_dir` to `dist` in the `pyproject.toml` file, the extension will be built in the `dist` directory of the project root.

## Install the extension

Now the the extension is built, we can install into LibreOffice.

Now that your extension is installed into LibreOffice you should be able to open up the [APSO](https://extensions.libreoffice.org/en/extensions/show/apso-alternative-script-organizer-for-Python) Macro Organizer if you have it installed and start the console.

With the console open you should be able to import any python packages that you added to the `pyproject.toml` file.

```python
>>> import verr
>>> verr.__file__
'/home/user/.local/lib/python3.10/site-packages/verr/__init__.py'
```
