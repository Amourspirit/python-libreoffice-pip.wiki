
<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [Configuration](#configuration)
  - [[tool.oxt.requirements]](#tooloxtrequirements)
  - [[tool.oxt.preinstall.pure]](#tooloxtpreinstallpure)
  - [[tool.oxt.token]](#tooloxttoken)
    - [Other Tokens](#other-tokens)
    - [Tokens](#tokens)
      - [lo_identifier](#lo_identifier)
      - [lo_implementation_name](#lo_implementation_name)
      - [display_name_en_us](#display_name_en_us)
      - [description_en_us](#description_en_us)
      - [publisher_en_us](#publisher_en_us)
      - [update_url_xml](#update_url_xml)
      - [update_url_oxt](#update_url_oxt)
      - [url_pip](#url_pip)
      - [log_file](#log_file)
      - [log_name](#log_name)
      - [log_level](#log_level)
      - [log_format](#log_format)
      - [lo_pip](#lo_pip)
  - [[tool.oxt.config]](#tooloxtconfig)
    - [Config](#config)
      - [auto_install_in_site_packages](#auto_install_in_site_packages)
      - [build_dir](#build_dir)
      - [dist_dir](#dist_dir)
      - [install_wheel](#install_wheel)
      - [log_pip_installs](#log_pip_installs)
      - [oxt_name](#oxt_name)
      - [pip_wheel_url](#pip_wheel_url)
      - [py_pkg_dir](#py_pkg_dir)
      - [py_pkg_files](#py_pkg_files)
      - [py_pkg_names](#py_pkg_names)
      - [test_internet_url](#test_internet_url)
      - [token_file_ext](#token_file_ext)
      - [update_file](#update_file)
      - [zip_preinstall_pure](#zip_preinstall_pure)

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

During the build process the packages in this section are downloaded via pip and copied into the extension.

If `zip_preinstall_pure=true` then during build the downloaded packages are zipped into a zip file named `pure.zip` that is copied into the root of the extension. The extension will add `pure.zip` to the python `sys.path`.

If `zip_preinstall_pure=false` then the downloaded files are copied into `pythonpath` in the root of the extension. LibreOffice automatically adds `pythonpath` into `sys.path`.

The advantage of this method is the packages include here do not have to be pip installed on the end user system. They will be part of the extension.

The disadvantages are the packages and any dependencies must be %100 pure python scripts (unless your are building on the same hardware and os that the extension will be limited to) due to how binaries are handled on different platforms.

```toml
[tool.oxt.preinstall.pure]
verr = ">=1.1.2"
ooodev = ">=0.12"
```

See Also: [zip_preinstall_pure](#zip_preinstall_pure)

### [tool.oxt.token]

The key value paris in this sections are part of the configuration used in the build process.
Not ony are these values configuration values they can be used in various files, such as `txt, xml, xcu` files as placeholders. When used has placeholders a prefix and a suffix of `___` must be used.

For example the file contains the `otx/LICENSE-en.txt` starts with several placeholders.
At build time the placeholders are replaced with values from `[tool.oxt.token]`.
In code these tokes are managed by `src/processing/token.py`.

```txt
___display_name_en_us___
Copyright (c) 2023 ___authors___

This extension is under ___license___ license

___description_en_us___

```

Token values can contain other tokens. For example `update_url_oxt` value contains `___dist_dir___` and `___oxt_name___`.

#### Other Tokens

During build other tokens are available. This is a list of other tokens loaded by `src/processing/token.py`.

- `authors` set in `[tool.poetry]`
- `license` set in `[tool.poetry]`
- `version` set in `[tool.poetry]`
- `dist_dir` set in `[tool.oxt.config]`
- `oxt_name` set in `[tool.oxt.config]`
- `py_pkg_dir` set in `[tool.oxt.config]`
- `update_file` set in `[tool.oxt.config]`
  
#### Tokens

##### lo_identifier

This is the unique identifier for you extension an must be changed from the default.

See [Extension Identifiers](https://wiki.openoffice.org/wiki/Documentation/DevGuide/Extensions/Extension_Identifiers) on OpenOffice Wiki.

##### lo_implementation_name

The Implementation Name of your project. Must not contains white spaces.

In `oxt/py_runner.py` the full `implementation_name` is the [lo_identifier](#lo_identifier)
combined with [lo_implementation_name](#lo_implementation_name).

For example, `lo_identifier= "org.openoffice.extensions.ooopip"` and `lo_implementation_name = "OooPipRunner"`. The full implementation name is `org.openoffice.extensions.ooopip.OooPipRunner`.

##### display_name_en_us

The English display name of your extension.

This is used in `otx/description.xml` as a placeholder.

```xml
<display-name>
    <name lang="en">___display_name_en_us___</name>
</display-name>
```

If you want to add other languages then add them to the `[tool.oxt.token]` section.

For example to add a french display name add the following to `[tool.oxt.token]`.

```toml
[tool.oxt.token]
display_name_fr = "Modèle Pip Python LibreOffice"
```

Update the `otx/description.xml` to include the new display name.

```xml
<display-name>
    <name lang="en">___display_name_en_us___</name>
    <name lang="fr">___display_name_fr___</name>
</display-name>
```

See Also Element [/description/display-name/name](https://wiki.openoffice.org/wiki/Documentation/DevGuide/Extensions/Description_of_XML_Elements#Element_.2Fdescription.2Fdisplay-name) on OpenOffice Wiki.

##### description_en_us

The English description of your extension.

This is used in `oxt/pkg-desc/descr-en.txt` as a placeholder.

If you want to add other languages then add them to the `[tool.oxt.token]` section.

For example to add a french description add the following to `[tool.oxt.token]`.

```toml
[tool.oxt.token]
description_fr = "Modèle pour la création d'extensions basées sur pip pour LibreOffice"
```

Create a new file `oxt/pkg-desc/descr-fr.txt` and add the french description.
Add the token placeholder to `oxt/pkg-desc/descr-fr.txt`.

```txt
___description_fr___
```

Update the `otx/description.xml` to include the new description.

```xml
<extension-description>
    <src xlink:href="pkg-desc/descr-en.txt" lang="en" />
    <src xlink:href="pkg-desc/descr-fr.txt" lang="fr" />
</extension-description>
```

See Also Element [/description/extension-description](https://wiki.openoffice.org/wiki/Documentation/DevGuide/Extensions/Description_of_XML_Elements#Element_.2Fdescription.2Fextension-description) on OpenOffice Wiki.

##### publisher_en_us

The English publisher of your extension.

This is used in `otx/description.xml` as a placeholder.

```xml
<publisher>
    <name lang="en" xlink:href="___publisher_url___">___publisher_en_us___</name>
</publisher>
```

If you want to add other languages then add them to the `[tool.oxt.token]` section.

For example to add a french publish add the following to `[tool.oxt.token]`.

```toml
[tool.oxt.token]
publisher_fr = "AmourSpirit"
```

Update the `otx/description.xml` to include the new publisher name.

```xml
<publisher>
    <name lang="en" xlink:href="___publisher_url___">___publisher_en_us___</name>
    <name lang="fr" xlink:href="___publisher_url___">___publisher_fr___</name>
</publisher>
```

See Also Element [/description/publisher](https://wiki.openoffice.org/wiki/Documentation/DevGuide/Extensions/Description_of_XML_Elements#Element_.2Fdescription.2Fpublisher) on OpenOffice Wiki.


##### update_url_xml

This is the url to the extension update XML file. This is the update file url that LibreOffice uses to check for updates.

Used in `otx/description.xml` as a placeholder.

```xml
<update-information>
    <src xlink:href="___update_url_xml___" />
</update-information>
```

##### update_url_oxt

This is the url to the extension update OTX file. This is the file that LibreOffice downloads when updating the extension.

Used in `src/ext.update.xml` as a placeholder.

```xml
<update-download>
    <src xlink:href="___update_url_oxt___" />
</update-download>
```

##### url_pip

This the url to `get-pip.py`. This link us used by the extension to download `get-pip.py` and install pip if it is not already installed. With the exception of [Flatpak](https://www.flatpak.org/). Flatpak does not allow the extension to download `get-pip.py` and install pip. So instead the extension installs pip using a wheel (zip) file that is download from `pip_wheel_url` set in configuration setting.

##### log_file

This is the name of the log file that is created in the user directory.  The log file is used to log messages from the extension. The user directory path is determined by LibreOffice.

If you want to turn off logging set this value to an empty string (`log_file = ""`).

##### log_name

Name used by Logger.

##### log_level

The log level used by Logger. Valid values are `NONE`, `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`.

##### log_format

The format string used by the logger. See [LogRecord attributes](https://docs.python.org/3/library/logging.html#logrecord-attributes) for a list of attributes that can be used in the format string.

##### lo_pip

This is the name that the `oxt/___lo_pip___` directory is renamed to during the build process. This is the directory that contains the pip files that are copied into the extension.

For example `lo_pip = "my_extension_pip"` will copy `oxt/___lo_pip___` to `build/my_extension_pip` during the build process.

It is critical the each project have a unique value for `lo_pip`. If two projects have the same value for `lo_pip` then it will cause a conflict for end users that have more then one extension installed that uses the same `lo_pip` value.

Even though the module gets unloaded when the extension class is destructed, Python does not always destruct the extension class before the next extension is loaded. So if two extensions have the same `lo_pip` value then the second extension will not be able to load the module.

### [tool.oxt.config]

This is the section that contains configuration values used by the build process. In the build process tokens are loaded before configuration values. So configuration values can contain tokens from [[tool.oxt.token]](#tooloxttoken).

#### Config

##### auto_install_in_site_packages

Determines if pip will install the extension in the user site packages directory. The default is `true`. If set to `false` then the extension will be installed in the user directory. In most cases the result will be the same, so the default value is usually fine.

Flatpak ignores this setting and always installs packages in the `~/.var/app/org.libreoffice.LibreOffice/sandbox/lib/python<VER>/site-packages` where `<VER>` is the python major and minor version.

This setting is also ignored if the `All User` option is selected during install in LibreOffice.

##### build_dir

This is the directory that the extension is built in. This directory is deleted and recreated during the build process. The default is `build` and does not require changing.

##### dist_dir

This is the directory that the extension is comiled to during the build process. The default is `tmp_dist` and should be changed. Setting this value to `dist` will cause the extension to be compiled `dist` directory in the project root.

By default `tmp_dist` is added to the `.gitignore` file. This means the `tmp_dist` directory will not be added to the git repository. By setting this value to `dist_dir = "dist"` it will be include on GitHub. This is usually a good idea. By including the `dist` directory on GitHub it makes it possible for LibreOffice to update the extension from GitHub. Also it makes it possible for users to download the extension from GitHub.

The [update_url_xml](#update_url_xml) and [update_url_oxt](#update_url_oxt) tokens can be used to create the update url for the extension by taking advantage of the `dist_dir` and adding the `oxt_name` to it.

##### install_wheel

If this value is set to `true` then the extension will attempt to install [wheel](https://pypi.org/project/wheel/) via `pip install wheel`. The default is `true`. If your project does not use wheel to install its pip requirements (which will be most cases) then set this value to `false`.

##### log_pip_installs

If logging is turned on and this value is set to `true` then pip installs will be logged the the log file. The default is `false`.

Because pip installs can be very verbose it is recommended to set this value to `false` for production extensions.

##### oxt_name

This is the name of the compiled OTX file. The default is `OooPip` and should be changed to suite your project. After building the extension the OTX file will be located in the directory set by the [dist_dir](#dist_dir) value.


##### pip_wheel_url

This is the url where pip can be downloaded as a wheel (zip) file. This is used by the extension to install pip on Flatpak. Flatpak does not allow the extension to download `get-pip.py` and install pip. So instead the extension installs pip using a wheel (zip) file that is download from `pip_wheel_url`.

This value does not require being updated. When pip is installed via its wheel file then `pip install --upgrade --force-reinstall pip` is used to upgrade pip to the latest version.


##### py_pkg_dir

When [py_pkg_files](#py_pkg_files) and/or [py_pkg_names](#py_pkg_names) are used then this is the name of the zip file that they will be compiled into in the root of the `build` directory. The default is `py_pkg.zip` and does not require changing.

See Also: [py_pkg_files](#py_pkg_files), [py_pkg_names](#py_pkg_names)

##### py_pkg_files

This is a list of directories that will be compiled into a zip file in the root of the `build` directory. The default is `[]` and does not require changing. Any files listed here must already be installed in the projects virtual environment. Also the names must be the same as the names in the virtual environment and **not necessarily the package name**.
For instance the package name `ooouno` is installed as `ooo` in the virtual environment. So the directory name must be `ooo` and not `ooouno`.

Any packages include in this manor must be pure python packages. If the package contains any binaries then it will not work on other platforms.

Example:

```toml
[tool.oxt.config]
py_pkg_names = ["ooodev", "ooo"]
```

Note in the above example `ooodev` requires `ooo` (`ooouno`) and therefore `ooo` must be included in the list.

This setting is for special case and should not be used in most cases. If you are not sure if you need this setting then you probably do not need it.

When this setting is used its output zip file is determined by [py_pkg_dir](#py_pkg_dir).

See Also: [py_pkg_dir](#py_pkg_dir), [py_pkg_names](#py_pkg_names)

##### py_pkg_names

This is a list of files that will be compiled into a zip file in the root of the `build` directory. The default is `[]` and does not require changing. Any files listed here must already be installed in the projects virtual environment. 

For example if you wanted to include the `typing_extensions.py` which is installed in the root of the virtual environments site-package directory then you would add `typing_extensions.py` to the list.

```toml
[tool.oxt.config]
py_pkg_files = ["typing_extensions.py]
```

This setting is for special case and should not be used in most cases. If you are not sure if you need this setting then you probably do not need it.

When this setting is used its output zip file is determined by [py_pkg_dir](#py_pkg_dir).

See Also: [py_pkg_dir](#py_pkg_dir), [py_pkg_files](#py_pkg_files)

##### test_internet_url

This is the url used to test for internet connection. The default is `https://duckduckgo.com` and does not require changing. If this value is omitted then the extension will always fail internet connection test and will no install requirements.

##### token_file_ext

This is a list of file extensions that will be processed for tokens. The default is `["xml", "txt", "xcu"]` and does not require changing.

```toml
[tool.oxt.config]
token_file_ext = ["txt", "xml", "xcu"]
```

When the build process is run it will search for files with the extensions listed in `token_file_ext` and replace any tokens found in those files.

The build process will also process other specific files such a the `oxt/py_runner.py` file.

##### update_file

This is the name given to the `src/ext.update.xml` when it is copied into the [dist_dir](#dist_dir) directory. The default is `update.xml` and does not require changing.

##### zip_preinstall_pure

When packages are included in [[tool.oxt.preinstall.pure]](#tooloxtpreinstallpure) they are downloaded via pip and copied into the extension. If `zip_preinstall_pure=true` then during build the downloaded packages are zipped into a zip file named `pure.zip` that is copied into the root of the extension. The extension will add `pure.zip` to the python `sys.path`.

If `zip_preinstall_pure=false` then the downloaded files are copied into `pythonpath` in the root of the extension. LibreOffice automatically adds `pythonpath` into `sys.path`.
