# FAQ

## PYPROJECT.TOML

<details>
<summary><a id="add-new-token-value">How do I add new Tokens for my project?</a></summary>

[&#x1F517;](#user-content-add-new-token-value)

Tokens are only available during the build process.

[Tokens](./pyproject.toml#tooloxttoken) can be added by simply adding in a key value pair to the `pyproject.toml` file. The key is the name of the token and the value is the token itself.

```toml
[tool.oxt.token]
my_token = "some_value
```

When tokens are read in then are stored in a dictionary and each token key is modified to have `___` appended and prepended to the token key. This is to make it easier to use tokens in code.

During the build process the tokens are replaced with their values. The files that are automatticley processed are determined by the config value [token_file_ext](./pyproject.toml#token_file_ext)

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

<details>
<summary><a id="add-new-config-value">How can I add a new config value that can be accessed by the extension?</a></summary>

[&#x1F517;](#user-content-add-new-config-value)

This is a multi step process.

1. Add the new config value to the `pyproject.toml` file.
2. Add the new config value to the `JsonConfig` class.
3. Add the new config value to the `Config` class.

**Step 1:** Add the new config value to the `pyproject.toml` file.

Add your config value to the `pyproject.toml` file under the [[tool.oxt.config]](./pyproject.toml#tooloxtconfig) section. The key is the name of the config value and the value is the default value.

```toml
[tool.oxt.config]
my_config = "some_value"
```

**Step 2:** Add the new config value to the `JsonConfig` class.

The `JsonConfig` class is found in the `src\processing\json_config.py` file.

The `JsonConfig` class is responsible for reading and updating the `config.json` file. The `config.json` file is used by the extension to get the config values.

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

**Step 3:** Add the new config value to the `Config` class.

The `Config` class if found in the `oxt\___lo_pip___\config.py` file.

The `Config` class automatically reads the `config.json` file that was updated by the `JsonConfig` class. The `Config` class is used by the extension to get the config values.

Add your config value to the `Config` class under the `__init__` method.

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

Now your new config value can be accessed by the extension.

```python
from .config import Config
# other code ...
config = Config()
self._logger.info(config.my_config)
```

Note that the `Config` class is a singleton and only one instance of the class is created. This is done to prevent the `config.json` file from being read multiple times.

</details>