# FAQ

## General

<details>
<summary><a id="will-it-slow_down">Will extension generated with this template slow down LibreOffice?</a></summary>

[![permalink]](#user-content-will-it-slow_down)

No. The extension is run when LibreOffice starts. There is a build in version rules engine that checks if the required package versions are installed, no pip or internet required for this check. If the required package versions are installed then no other code is run. This usually takes less than a `1/10th` of a second.

If the required package versions are not installed then the extension will install the required packages. This can take some time and depends on several factors. Up to `5` minutes may be expected for python packages that take some time to install. This is not a limitation of the extension but rather a limitation of the python package that is being installed.

After initial install the extension will not slow down LibreOffice.

**Note:** Because some python packages take some time to install it is recommended that you test your extension and let your users know if the install process will take some time  set the [show_progress](./pyproject.toml#show_progress) config value to `True`.

</details>

<details>
<summary><a id="where-log-file">Where is the log file?</a></summary>

[![permalink]](#user-content-where-log-file)

The Log file location is available in the options. See [Options Dialog](./Options-Dialog) for more information.

If logging is enabled then the log file is located in the LibreOffice `user` folder. The log file name is determined by [log_name](./pyproject.toml#log_name) token value.

When the extension loads it adds the log file location into a custom environment variable.

The environment variable can be found in the log file when [log_level](./pyproject.toml#log_level) is set to `DEBUG` and the extension is loaded.

```log
2023-09-30 15:43:32,795 - uno_component - DEBUG - Log Path Environment Name: ORG_OPENOFFICE_EXTENSIONS_OOOPIP_LOG_FILE
```

The environment variable name is the [lo_identifier](pyproject.toml#lo_identifier) token value converted to upper case and `.` is replaced with `_` and finally `_LOG_FILE` appended to the end.

For example if the [lo_identifier](pyproject.toml#lo_identifier) token value is `org.openoffice.extensions.ooopip` then the environment variable name is `ORG_OPENOFFICE_EXTENSIONS_OOOPIP_LOG_FILE`.

This environment variable can be accessed by python code. In the following example the [APSO](https://extensions.libreoffice.org/en/extensions/show/apso-alternative-script-organizer-for-python) extension is used to access the environment variable.

```python
>>> import os
>>> os.environ["ORG_OPENOFFICE_EXTENSIONS_OOOPIP_LOG_FILE"]
'C:\\Users\\user\\AppData\\Roaming\\LibreOffice\\4\\user\\pip_install.log'
```

The environment variable and how to access it can be shared in your readme for your extension. This will allow users to easily find the log file.

</details>

<details>
<summary><a id="turn-off-logging">Can I turn of logging for my extension?</a></summary>

[![permalink]](#user-content-turn-off-logging)

Yes. Logging can be turned off by setting [log_file](./pyproject.toml#log_file) to an empty string. This will prevent a log file from being created.

Logging can also be turned off in the options for the extension. See [Options Dialog](./Options-Dialog) for more information.

```toml
[tool.oxt.token]
log_file = ""
```

</details>

<details>
<summary><a id="require-this-template">Am I required to use this template to create an extension with pip support?</a></summary>

[![permalink]](#user-content-require-this-template)

No. Although this template is designed to make it easier to create an extension with pip support it is not required to create your own pip enabled extension.

The short of it is you would need to copy the following into your project.

- [files](./Project-Folders#files)
- [Source Folders](./Project-Folders#source-folders)

It is not necessary to copy the entire `./pyproject.toml` file. Just the relevant sections. See [pyproject.toml](./pyproject.toml) for more information.

That being said it is highly recommended that you use this template to create your extension for the many advantages it offers.

</details>

## Build

<details>
<summary><a id="how-to-build">How do I build my extension?</a></summary>

[![permalink]](#user-content-how-to-build)

This project use [uv] for project management and it is uuse to rnu the `make.py` file is used to build the extension. Threre is also a Makefile that can be used to build the extension.


Building the extension is done by running the `make.py` file.

```bash
uv run make.py build -i
```

Using Makefile:

```bash
make build
```

The `-i` flag instructs the builder not to compile any `*.idl` file in the `sources` folder.
Building `*.idl` files requires the LibreOffice SDK to be installed and configured.

The SDK development container is not stable for running and installing your extension but is useful for building `*.idl` files. The SDK development container is not stable because it is not guaranteed to have the SDK version installed as the current Linux container.
Hint: After you compile `*.idl` files into `*.rdb` files via the SDK development container copy the `*.rdb` files into the `./oxt` folder. Then you do no need the SDK and you can build using `python -m make build -i`

If running the SDK development container then the command is:

```bash
uv run make.py build
```

Using Makefile:

```bash
make build_idx
```

This will build the extension and place the output in the `tmp_dist` folder.
The location of the `tmp_dist` folder is determined by the [dist_dir](./pyproject.toml#dist_dir) config value.

There is an intermediate step. Before the extension is built the `build` folder is created and the extension is built to this folder.
The `build` folder is excluded in `.gitignore` and therefore the [build_dir](./pyproject.toml#build_dir) config value should not be changed unless the `.gitignore` file is also updated.

The contents in the `build` folder are zipped into the extension file. The extension file is placed in the `tmp_dist` folder.

There are other build options that are available for debugging purposes. Run `python -m make build --help` will show the available options.

- See Also: [build folder](./Project-Folders#build)
- See Also: [dist folder](./Project-Folders#tmp_dist)

</details>

## Extension

<details>
<summary><a id="install-default-ext">Can the default template extension be installed?</a></summary>

[![permalink]](#user-content-install-default-ext)

Yes. The default template extension can be installed.

If your run this repository in a Codespace and run `python -m make build` on the command line it will build the extension in the `tmp_dist` folder. By default the `verr` and `typing-extensions` packages will be included. This is just for demonstration purposes and these packages can be removed from your extension.

The extension can then be installed by using the `Extension Manager` in LibreOffice.

The location that the extension is save in during build is determined by the [#dist_dir](./pyproject.toml#dist_dir) setting.

</details>

<details>
<summary><a id="how-lo-update-ext">How does LibreOffice know how to update my extension?</a></summary>

[![permalink]](#user-content-how-lo-update-ext)

Once the [dist_dir](pyproject.toml#dist_dir) config value is set to something like `dist` then your extension will be included in your source code when you build your extension.

The `update.xml` file is automatically generated when the extension is built. The `update.xml` file is placed in the [dist](./Project-Folders#tmp_dist) folder along with the extension. Your extension will include a link to the `update.xml` file in the `description.xml` file.

The `update.xml` contains version information and a link to your extension. The `update.xml` file is used by LibreOffice to check for updates.

See `description/update-information` in the the contents of the `description.xml` in the [build](./Project-Folders#build) folder for a reference.

Configuration settings used to set update information.

- [dist_dir](./pyproject.toml#dist_dir)
- [update_url_xml](pyproject.toml#update_url_oxt)
- [update_url_xml](pyproject.toml#update_url_oxt)
- [update_file](pyproject.toml#update_file)

The name of the `update.xml` file is determined by the [update_file](pyproject.toml#update_file) config value.

</details>

## Source Code

### Tokens

<details>
<summary><a id="what-are-tokens">What are tokens?</a></summary>

[![permalink]](#user-content-what-are-tokens)

Tokens are set in the [tool.oxt.token](./pyproject.toml#tooloxttoken) of the [pyproject.toml](./pyproject.toml) file.

Tokens are just more configuration settings that can also be used in your source code. Mainly in `xml, and text` files. The file extension that are automatically processed are determined by the config value [token_file_ext](./pyproject.toml#token_file_ext).

Tokens are also used in `oxt\py_runner.py` to replace various values during build.

Tokens are replaced during the build process. In the process file the token name will have a prefix and a suffix of `___`.

</details>

<details>
<summary><a id="add-new-token-value">How do I add new Tokens for my project?</a></summary>

[![permalink]](#user-content-add-new-token-value)

Token replacement takes place during the build process.

[Tokens](./pyproject.toml#tooloxttoken) can be added by simply adding in a key value pair to the [pyproject.toml](./pyproject.toml) file. The key is the name of the token and the value is the token itself.

```toml
[tool.oxt.token]
my_token = "some_value"
```

When tokens are read in then are stored in a dictionary and each token key is modified to have `___` appended and prepended to the token key. This is to make it easier to use tokens in code.

During the build process the tokens are replaced with their values. The files that are automatically processed are determined by the config value [token_file_ext](./pyproject.toml#token_file_ext)

To use your token value in a file you can use the following syntax:

```txt
___my_token___
```

The token can then be accessed in the code by using the `get_token()` method.

```python
from .processing.token import Token
# other code

token = Token()
print(token.get_token("my_token")
```

</details>

### Config

There are two types of configuration files in the extension `otx/___lo_pip__/config.json` and `oxt\config\config.xcs`.

During build `config.json` will have values written in from the [pyproject.toml](./pyproject.toml) file. This is managed by `src\processing\json_config.py`.
During build `config.xcs` will have values written in from the [pyproject.toml](./pyproject.toml) file. This is done by token replacement.

#### Config.json

<details>
<summary><a id="access-config-in-code">How do I access the config values in code?</a></summary>

[![permalink]](#user-content-access-config-in-code)

The `config.json` file is automatically generated during build. The `config.json` file is read by the singleton `BasicConfig` class to get the config values. However it is recommended that you use the `Config` class to access the config values. All of the config values are available in the singleton `Config` class as properties.

Because the `Config` class is a singleton it is only created once. Each time `Config()` is called it will always return the same instance of the `Config` class. The same is true for the `BasicConfig` class.

```python
from .config import Config
# other code ...
config = Config()
self._logger.info(config.lo_identifier)
```

The `BasicConfig` class is found in `oxt\___lo_pip___\basic_config.py`.
The `Config` class is found in `oxt\___lo_pip___\config.py`.

</details>

<details>
<summary><a id="add-new-config-value">How can I add a new config value that can be accessed by the extension?</a></summary>

[![permalink]](#user-content-add-new-config-value)

This is a multi step process.

1. Add the new config value to the [pyproject.toml](./pyproject.toml) file.
2. Add the new config value to the `JsonConfig` class.
3. Add the new config value to the `BasicConfig` class.
4. Add the new config value to the `Config` class.

**Step 1:** Add the new config value to the [pyproject.toml](./pyproject.toml) file.

Add your config value to the [pyproject.toml](./pyproject.toml) file under the [[tool.oxt.config]](./pyproject.toml#tooloxtconfig) section. The key is the name of the config value and the value is the default value.

```toml
[tool.oxt.config]
my_config = "some_value"
```

**Step 2:** Add the new config value to the `JsonConfig` class.

The `JsonConfig` class is found in the `src\processing\json_config.py` file.

The `JsonConfig` class is responsible for reading and updating the `config.json` file during build. The `config.json` file is used by `BasicConfig` class to get the config values.

Add your config value to the `src\processing\json_config.py` file under the `__init__` method. The key is the name of the config value and the value is the default value.

```python
def __init__(self) -> None:
    token = Token()
    self._config = Config()
    cfg = toml.load(self._config.toml_path)
    # other code ...
    try:
        self._my_config = str(cfg["tool"]["oxt"]["config"]["my_config"])
    except Exception:
        self._my_config = ""
```

In the `update_json_config()` method add the new config value to the `json_config()` method.

```python
def update_json_config(self, json_config_path: Path) -> None:
    """Read and updates the config.json file."""
    with open(json_config_path, "r") as f:
        json_config = json.load(f)
    token = Token()
    # other code ...
    json_config["my_config"] = self._my_config
    
    with open(json_config_path, "w") as f:
        json.dump(json_config, f, indent=4)
```

**Step 3:** Add the new config value to the `BasicConfig` class.

The `BasicConfig` class if found in the `oxt\___lo_pip___\basic_config.py` file.

The `BasicConfig` class automatically reads the `config.json` file that was updated by the `JsonConfig` class. The `BasicConfig` class is used by the extension to get the config values.

Add your config value to the `BasicConfig` class under the `__init__` method.

```python
def __init__(self, **kwargs):
    # other code ...
    self._my_config = str(kwargs["my_config"])
```

Add a property for the new config value.

```python
@property
def my_config(self) -> str:
    """Returns my config value."""
    return self._my_config
```

**Step 4:** Add the new config value to the `Config` class.

Optionally add property to `Config` class. This is not required but is recommended. The `Config` class already loads `BasicConfig` and it can be access via the `basic_config` property.

The `Config` class if found in the `oxt\___lo_pip___\config.py` file.

```python
@property
def my_config(self) -> str:
    """Returns my config value."""
    return self.basic_config.my_config
```

Now your new config value can be accessed by the extension.

```python
from .config import Config
# other code ...
config = Config()
self._logger.info(config.my_config)
```

Note that the `Config` class is a singleton and only one instance of the class is created. This is done to prevent the `config.json` file from being read multiple times.

</details>

### OXT

Questions related to the `./oxt` folder.

</details>

<details>
<summary><a id="pythonpath-needed">Is pythonpath necessary?</a></summary>

[![permalink]](#user-content-pythonpath-needed)

No. the `./otx/pythonpath` folder is not necessary. It is included for demonstration purposes.

For test purposed you can build and install your extension into LibreOffice. Then from the [APSO](https://extensions.libreoffice.org/en/extensions/show/apso-alternative-script-organizer-for-python) Macro Organizer you can start the console and import your python packages.

```python
APSO python console [LibreOffice]
>>> import pip_hello_world
>>> pip_hello_world.hello_world()
Hello World!
```

The `./otx/pythonpath` folder is added to the `sys.path` by LibreOffice automatically if it exist when the extension is loaded. This allows you to import python packages that are located in the `./otx/pythonpath` folder.

If you need custom python that is available to LibreOffice at runtime then you can add your custom python packages to the `./otx/pythonpath` folder.

</details>

</details>

### \_\_\_lo_pip\_\_\_ Folder

<details>
<summary><a id="rename-lo-pip-folder">Can I rename "___lo_pip___" folder?</a></summary>

[![permalink]](#user-content-rename-lo-pip-folder)

No. This folder is specially name and should not be renamed.
During the build process the `___lo_pip___` folder is renamed to the value set in [lo_pip](./pyproject.toml#lo_pip). It is essential that [lo_pip](./pyproject.toml#lo_pip) value be set to something unique for your extension. This is to prevent conflicts with other extensions that are generated from same template.

</details>

<details>
<summary><a id="lo-pip-add-class-folder">Can I add new classes to the "___lo_pip___" folder?</a></summary>

[![permalink]](#user-content-lo-pip-add-class-folder)

Yes. You can add new classes to the `___lo_pip___` folder. However this folder will be renamed during the build process. For this reason all your import statements for you class need to be relative imports.

```python
from .my_class import MyClass
```

</details>

<details>
<summary><a id="lo-pip-in-macros">Are the "___lo_pip___" classes available to macros?</a></summary>

[![permalink]](#user-content-lo-pip-in-macros)

Yes. The `___lo_pip___` folder is treated as a separate module. This module is unloaded after the extension is loaded as to not waist memory; However, the module is still available via `import ___lo_pip___` whereas `___lo_pip___` is the value of [lo_pip](./pyproject.toml#lo_pip).

</details>

[permalink]: https://user-images.githubusercontent.com/4193389/271795513-7155e6fa-e5aa-46c5-8023-77fbf80a3e4b.svg

[uv]: https://docs.astral.sh/uv/