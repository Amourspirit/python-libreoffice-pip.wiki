## Configuration

The `pyproject.toml` contains all the configuration for this template.

### [tool.oxt.requirements]

This is the section that requirements are entered.
The format is basically the same as `[tool.poetry.dependencies]` uses.
The package name followed by ` = ` and then the version constraint.

If the package you are using has no version constraint then the constraint can be set to empty string or `"==*"`

For more fine grained control use [[tool.oxt.py_packages]](#tooloxtpy_packages)

See Poetry [Dependency specification](https://python-poetry.org/docs/dependency-specification/) for constraint formats

```toml
[tool.oxt.requirements]
typing-extensions = ""
verr = ">=1.1.2"
lxml = "^4.9"
```

### [tool.oxt.requirements_linux]

This section is no longer used and has been replaced by [[tool.oxt.py_packages]](#tooloxtpy_packages).


### [tool.oxt.requirements_macos]

This section is no longer used and has been replaced by [[tool.oxt.py_packages]](#tooloxtpy_packages).

### [tool.oxt.requirements_win]

This section is no longer used and has been replaced by [[tool.oxt.py_packages]](#tooloxtpy_packages).

```toml
[tool.oxt.requirements_win]
requests = ">=2.32.3"
```

### `[[tool.oxt.py_packages]]`

This is the section that python packages are entered with extra filters for platforms.

For each package a new `[[tool.oxt.py_packages]]` section is added.

I wrote a tool to help with this. The tool is called [Toml Builder]. It is a web based tool that helps build the `[[tool.oxt.py_packages]]` sections of the `pyproject.toml` file.

The possible fields are:

- `name` - The name of the package.
- `version` - The version constraint for the package.
- `restriction` - The restriction for the package.
  - The default is `">="`. The restriction can be `""`, `">"`, `"<"`, `">="`, `"<="`, `"=="`, `"!="`.
  - If the value is `""` then the version constraint is ignored and pip will install the latest version.
- `platforms` - A list of platforms that the package is installed on.
  - The default is `["all"]`. If the package is not installed on a platform then the package is not installed on that platform.
  - Allowed values are `all`, `linux`, `macos`, `windows`.
- `ignore_platforms` - A list of platforms that the package is not installed on.
  - Allowed values are `linux`, `macos`, `windows`, `flatpak`, `snap`.
- `python_versions` - A list of python versions that the package is installed on.
  - If ommited then the package is installed on all python versions.
  - Example `python_versions=[">=3.9", "!=3.11.3", "3.13"]`

This example instals `verr` version `1.0.0` on Windows only.

```toml
[[tool.oxt.py_packages]]
name="verr"
version="1.0.0"
restriction="=="
platforms=["win"]
```

This example installs `verr` version `1.1.0` or greater on Linux and Mac OS only.

```toml
[[tool.oxt.py_packages]]
name="verr"
version="1.1.0"
restriction=">="
platforms=["linux", "macos"]
ignore_platforms=["win"]
python_versions=[">=3.9", "<=3.11"]
```

This example installs `requests` version `1.1.2` on all platforms except `flatpak` and `snap`.

```toml
[[tool.oxt.py_packages]]
name="requests"
version="1.1.2"
platforms=["all"]
ignore_platforms=["flatpak", "snap"]
python_versions=[">=3.8"]
```

### [tool.oxt.isolate]

This section currently only applies to Windows.

This is the section that determines if a package is isolated or not. If a package is isolated then it will be installed into a separate `site-packages` folder for 64 bit and 32 bit versions of LibreOffice. If a package is not isolated then it will be installed into the common `site-packages` folder.

If an extension is installed for `All Users` this setting is ignored.

In some cases it might be advantages to isolate a package for instance if a user has 64 bit LibreOffice installed on Windows and also has a 32 bit portable version on Windows then the extension can be installed for both versions of LibreOffice without conflict. By default the window portable version of LibreOffice will install into the same `site-packages` folder as the 64 bit version. This will cause a conflict and the extension will not work when the python package has binary dependencies.

If you know this is not an issue for your extension then you can set to `windows = []`.

To add a package to the isolated list add the package name to the list.

On Windows the normal `site-package` folder location is something like `C:\Users\user\AppData\Roaming\Python\Python38\site-packages`.  
An isolated package will be installed into something like: `C:\Users\user\AppData\Roaming\Python\Python38\64\site-packages` or `C:\Users\user\AppData\Roaming\Python\Python38\32\site-packages`

When isolated packages are used the path is automatically added to the python `sys.path` at startup.

```toml
[tool.oxt.isolate]
windows = ["lxml"]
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

For example the file contains the `oxt/LICENSE-en.txt` starts with several placeholders.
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

- `authors` set in `[tool.poetry]`, comma separated string of authors
- `contributors` set in `[tool.poetry]`, new line separated string of contributors. Same as `authors` but with new line separators.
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

##### display_name

The display name of your extension.

See Also Element [/description/display-name/name](https://wiki.openoffice.org/wiki/Documentation/DevGuide/Extensions/Description_of_XML_Elements#Element_.2Fdescription.2Fdisplay-name) on OpenOffice Wiki.

##### description

The description of your extension.

See Also Element [/description/extension-description](https://wiki.openoffice.org/wiki/Documentation/DevGuide/Extensions/Description_of_XML_Elements#Element_.2Fdescription.2Fextension-description) on OpenOffice Wiki.

##### publisher_url

The Url to the publisher of your extension. This is often the url to your GitHub profile.

##### publisher

The publisher of your extension.

See Also: [[tool.oxt.locale.publisher]](./pyproject.toml#tooloxtlocalepublisher)

##### update_url_xml

This is the url to the extension update XML file. This is the update file url that LibreOffice uses to check for updates.

Used in `oxt/description.xml` as a placeholder.

```xml
<update-information>
    <src xlink:href="___update_url_xml___" />
</update-information>
```

##### update_url_oxt

This is the url to the extension update OXT file. This is the file that LibreOffice downloads when updating the extension.

Used in `src/ext.update.xml` as a placeholder.

```xml
<update-download>
    <src xlink:href="___update_url_oxt___" />
</update-download>
```

##### test_internet_url

This is the url used to test for internet connection. The default is `https://duckduckgo.com` and does not require changing. If this value is omitted then the extension will always fail internet connection test and will no install requirements.

##### url_pip

This the url to `get-pip.py`. This link us used by the extension to download `get-pip.py` and install pip if it is not already installed. With the exception of [Flatpak](https://www.flatpak.org/). Flatpak does not allow the extension to download `get-pip.py` and install pip. So instead the extension installs pip using a wheel (zip) file that is download from `pip_wheel_url` set in configuration setting.

##### pip_wheel_url

This is the url where pip can be downloaded as a wheel (zip) file. This is used by the extension to install pip on Flatpak. Flatpak does not allow the extension to download `get-pip.py` and install pip. So instead the extension installs pip using a wheel (zip) file that is download from [pip_wheel_url](#pip_wheel_url).

This value does not require being updated. When pip is installed via its wheel file then `pip install --upgrade --force-reinstall pip` is used to upgrade pip to the latest version.

##### log_file

This is the name of the log file that is created in the user folder.  The log file is used to log messages from the extension. The user folder path is determined by LibreOffice.

If you want to turn off logging set this value to an empty string (`log_file = ""`).

##### log_name

Name used by Logger.

##### log_level

The log level used by Logger. Valid values are `NONE`, `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`.

##### log_format

The format string used by the logger. See [LogRecord attributes](https://docs.python.org/3/library/logging.html#logrecord-attributes) for a list of attributes that can be used in the format string.

##### log_pip_installs

If logging is turned on and this value is set to `true` then pip installs will be logged the the log file. The default is `false`.

Because pip installs can be very verbose it is recommended to set this value to `false` for production extensions.

##### log_add_console

Determine if the logger will also log to the console. The default is `false`.

This setting is mainly for debugging and development and should be set to `false` for production extensions.

Is set to `true` then the logger will add a console handler and log to the console.

The output can be see when a APSO Console window is open.
Also, on Linux and in the Development Container,  the output can be seen when LibreOffice is started from the terminal.

Example starting LibreOffice Writer from the terminal in the Development Container or Linux terminal:

```sh
soffice --writer &
```

On Windows LibreOffice can be launched from `soffice.com` to start LibreOffice with a terminal window. Usually found in `C:\Program Files\LibreOffice\program`.

##### lo_pip

This is the name that the `oxt/___lo_pip___` folder is renamed to during the build process. This is the folder that contains the pip files that are copied into the extension.

For example `lo_pip = "my_extension_pip"` will copy `oxt/___lo_pip___` to `build/my_extension_pip` during the build process.

It is critical the each project have a unique value for `lo_pip`. If two projects have the same value for `lo_pip` then it will cause a conflict for end users that have more then one extension installed that uses the same `lo_pip` value.

Even though the module gets unloaded when the extension class is destructed, Python does not always destruct the extension class before the next extension is loaded. So if two extensions have the same `lo_pip` value then the second extension will not be able to load the module.

See Also [require_install_name_match](#require_install_name_match)

##### platform

This is the platform(s) that your extension can run on.
The default value is `platform = "all"`. For more then one platform separate the values by `,`.

Be careful with this setting. There is a table for [Platform Tokens](https://wiki.documentfoundation.org/Documentation/DevGuide/Extensions#Platform_Tokens); However, it seem to be incomplete.

For instance when platform is set to `windows_x86` your plugin will install into LibreOffice 32 bit but not LibreOffice 64 bit.

In `description.xml`:

```xml
<platform value="windows_x86"/>
```

The `windows_x86_64` platform value allows for 64 bit installation.

Set `platform = "windows_x86, windows_x86_64"` for 32 bit and 64 bit.

LiberOffice Windows platform install for 32 bit and 64 bit will look like the following:

```xml
<platform value="windows_x86,windows_x86_64" />
```

`windows_x86_64` was found in [core/configure.ac](https://github.com/LibreOffice/core/blob/master/configure.ac) source file. Search the source file for `PLATFORMID` to find other possible platform values.

##### startup_event

The LibreOffice Event that starts the extension. The default is `OnStartApp`. This is the event that the extension will be loaded and started. Can be `OnStartApp` or `onFirstVisibleTask`.

See Also: [List of Supported Events](https://wiki.openoffice.org/wiki/Documentation/DevGuide/WritingUNO/Jobs/List_of_Supported_Events) on OpenOffice Wiki.

##### show_progress

Determines if a progress bar is shown during installs. The default is `true`. If set to `false` then no progress window is shown during pip installs. [delay_startup](#delay_startup) affects how the progress window is shown.

If `delay_startup = false` then the progress window will be via the terminal window. However, this does not work for Flatpak, Snap or AppImage on Linux.

If `delay_startup = true` then the progress window will be show via GUI window dialog's. This works on all platforms.

In some cases your pip requirements (depends on requirements) may take several minutes to install. When you have a long running pip install it is recommended to set `show_progress = true` to prevent the user from thinking the extension has locked up LibreOffice.

The progress window currently works on Windows, Mac and Linux. The progress window does not current work with Flatpak, Snap or AppImage so,  `show_progress = true` is ignored in those.
It is always good to include in your documentation if the extension may take some time to install.

If your not sure about this setting then leave it at the default value of `true`.

##### delay_startup

Determines if startup is delayed until LibreOffice Gui Window is visible. The default is `true`. If set to `false` then the extension will start as soon as [startup_event](#startup_event) takes place. Without delayed startup there will be no GUI dialogs to indicate that the pip packages are being installed. It is recommended to leave this value at the default of `true`.

If `delay_startup = false` then all pip installs are done before the LibreOffice Window is displayed.
If `delay_startup = true` then the GUI Window is first displayed and all pip installs are done on a separate thread so the GUI Window is not blocked.

If `show_progress = true` and `delay_startup = false` then the progress window will be via the terminal window. This does not work for Flatpak, Snap or AppImage on Linux.

##### libreoffice_debug_port

This is the port that extensiion listens on for debugging. The default is `5678`. Generally this value does not need to be changed. See [debug](./Debug) for more information.


### [tool.oxt.config]

This is the section that contains configuration values used by the build process. In the build process tokens are loaded before configuration values. So configuration values can contain tokens from [[tool.oxt.token]](#tooloxttoken).

#### Config

##### auto_install_in_site_packages

Determines if pip will install the extension in the user site packages folder. The default is `true`. If set to `false` then the extension will be installed in the user folder. In most cases the result will be the same, so the default value is usually fine.

Flatpak ignores this setting and always installs packages in the `~/.var/app/org.libreoffice.LibreOffice/sandbox/lib/python<VER>/site-packages` where `<VER>` is the python major and minor version.

This setting is also ignored if the `All User` option is selected during install in LibreOffice.

##### build_dir

This is the folder that the extension is built in. This folder is deleted and recreated during the build process. The default is `build` and does not require changing.

##### dist_dir

This is the folder that the extension is compiled to during the build process. The default is `tmp_dist` and should be changed. Setting this value to `dist` will cause the extension to be compiled `dist` folder in the project root.

By default `tmp_dist` is added to the `.gitignore` file. This means the `tmp_dist` folder will not be added to the git repository. By setting this value to `dist_dir = "dist"` it will be include on GitHub. This is usually a good idea. By including the `dist` folder on GitHub it makes it possible for LibreOffice to update the extension from GitHub. Also it makes it possible for users to download the extension from GitHub.

The [update_url_xml](#update_url_xml) and [update_url_oxt](#update_url_oxt) tokens can be used to create the update url for the extension by taking advantage of the `dist_dir` and adding the `oxt_name` to it.

##### install_wheel

If this value is set to `true` then the extension will attempt to install [wheel](https://pypi.org/project/wheel/) via `pip install wheel`. The default is `true`. If your project does not use wheel to install its pip requirements (which will be most cases) then set this value to `false`.

##### oxt_name

This is the name of the compiled OXT file. The default is `OooPip` and should be changed to suite your project. After building the extension the OXT file will be located in the folder set by the [dist_dir](#dist_dir) value.


##### py_pkg_dir

When [py_pkg_files](#py_pkg_files) and/or [py_pkg_names](#py_pkg_names) are used then this is the name of the zip file that they will be compiled into in the root of the `build` folder. The default is `py_pkg.zip` and does not require changing.

See Also: [py_pkg_files](#py_pkg_files), [py_pkg_names](#py_pkg_names)

##### py_pkg_files

This is a list of directories that will be compiled into a zip file in the root of the `build` folder. The default is `[]` and does not require changing. Any files listed here must already be installed in the projects virtual environment. Also the names must be the same as the names in the virtual environment and **not necessarily the package name**.
For instance the package name `ooouno` is installed as `ooo` in the virtual environment. So the folder name must be `ooo` and not `ooouno`.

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

This is a list of files that will be compiled into a zip file in the root of the `build` folder. The default is `[]` and does not require changing. Any files listed here must already be installed in the projects virtual environment. 

For example if you wanted to include the `typing_extensions.py` which is installed in the root of the virtual environments site-package folder then you would add `typing_extensions.py` to the list.

```toml
[tool.oxt.config]
py_pkg_files = ["typing_extensions.py"]
```

This setting is for special case and should not be used in most cases. If you are not sure if you need this setting then you probably do not need it.

When this setting is used its output zip file is determined by [py_pkg_dir](#py_pkg_dir).

See Also: [py_pkg_dir](#py_pkg_dir), [py_pkg_files](#py_pkg_files)

##### token_file_ext

This is a list of file extensions that will be processed for tokens. The default is `["xml", "txt", "xcu"]` and does not require changing.

```toml
[tool.oxt.config]
token_file_ext = ["txt", "xml", "xcu"]
```

When the build process is run it will search for files with the extensions listed in `token_file_ext` and replace any tokens found in those files.

The build process will also process other specific files such a the `oxt/py_runner.py` file.

See Also: [tokes_files](#tokes_files)

##### tokes_files

This is similar to [token_file_ext](#token_file_ext) but is a list of specific files that will be processed for tokens. The default is `[]`.

For example if you need to process some `*.py` file for tokens then you would add the file name to the list.
To process all `*.py` files in the in the `oxt` folder you could alternatively use add  `["py"]` to [token_file_ext](#token_file_ext).

```toml
[tool.oxt.config]
tokes_files = ["python_impl.py"]
```


##### update_file

This is the name given to the `src/ext.update.xml` when it is copied into the [dist_dir](#dist_dir) folder. The default is `update.xml` and does not require changing.

##### zip_preinstall_pure

When packages are included in [[tool.oxt.preinstall.pure]](#tooloxtpreinstallpure) they are downloaded via pip and copied into the extension. If `zip_preinstall_pure=true` then during build the downloaded packages are zipped into a zip file named `pure.zip` that is copied into the root of the extension. The extension will add `pure.zip` to the python `sys.path`.

If `zip_preinstall_pure=false` then the downloaded files are copied into `pythonpath` in the root of the extension. LibreOffice automatically adds `pythonpath` into `sys.path`.

##### window_timeout

This is the timeout value in seconds used when [delay_startup](#delay_startup) is set to `true`. The default is `5`. If the LibreOffice GUI Window is no available before the timeout then the extension will go ahead and install pip package without anyways; However, if [show_progress](#show_progress) is `true` then will be terminal windows displayed to indicate install progress.

##### dialog_desktop_owned

When [show_progress](#show_progress) is `true` this setting determines how the install dialog's are displayed. The default is `true`. If set to `true` then the dialog's are owned by the LibreOffice GUI Window. If set to `false` then the dialog's are not owned by the LibreOffice GUI Window.

When `true` dialogs can be minimized or sent to the background. When `false` the dialogs are always on top of the LibreOffice GUI Window.

##### resource_dir_name

This is the name of the resource folder that is copied into the extension. The default is `resource_dir_name= "resources"` and does not require changing.

##### resource_properties_prefix

This is the prefix used for resource properties. The default is `resource_properties_prefix = "pipstrings"` and does not require changing. Unless you rename all of the locale files in the `resources` folder.

##### default_locale

This default locale. Default value is `default_locale = ["en", "US"]`.

Must be at least one value and no more then three values. The first value is the language code and the second value is the country code. The third value is the variant code and is optional.

##### sym_link_cpython

Boolean value. Determines if the extension will create a symbolic link to the CPython files if need.
The default is `false`.

If set to `true` then the extension will create a symbolic link to the CPython binary files for Mac and Linux AppImage when the LibreOffice extension installs.

**Reasoning:**

Mac Os and Linux AppImage installs of LibreOffice have an embedded version of python.

The embedded version of Python can only import from binary files that are compiled for the embedded version of Python.
However when pip installs packages that contain binary `.so` file it's name might be named something like `bit_generator.cpython-38-x86_64-linux-gnu.so`.
The issue is that the embedded python cannot import from this version of the binary file. For LibreOffice embedded python `3.8.10` the file would need to be named `bit_generator.cpython-3.8.so`. This is the reason that `numpy` cannot be imported when installed via pip into Mac OS and Linux AppImage versions of LibreOffice. The [Numpy for LibreOffice Extension](https://extensions.libreoffice.org/en/extensions/show/41995) takes care of this issue by using the techniques described here.

By setting `sys_link_cpython = true` the extension will create a symbolic link to the CPython binary files with the expected name.
This allows the embedded python to import from the CPython binary files for the python package.

If you know the packages you are installing have no binaries then leave this setting at the default of `false`.

See also: [Python bug 36716](https://bugs.python.org/issue36716)


##### uninstall_on_update

Boolean value. Determines if the extension will uninstall python package before updating them. The default is `true`.
It is recommended to leave this value at the default of `true`. Changing to `false` can cause issues when updating python packages,
such as a package may report more then one version installed.

##### install_on_no_uninstall_permission

Gets the flag indicating if a package cannot be uninstalled due to permission error,
then it will be installed anyway. This is usually the case when a package is installed
in the system packages folder. Defaults to `true`.

For example the [Numpy Extension](https://extensions.libreoffice.org/en/extensions/show/41995) installs numpy;
However, on some systems numpy may be installed in the system package folder. This is fine if the version required by the extension is installed.
However, if the version required by the extension is not installed then the extension will first attempt to uninstall numpy and then install the required version in the user packages folder.
When numpy is installed in the system packages folder then the extension will not be able to uninstall it due to permission errors.
In this case the extension will install the required version in the user packages folder anyway if `install_on_no_uninstall_permission = true`.
For this reason it is recommended to leave this value at the default of `true`.

On some systems such as Ubuntu the system packages folder is loaded after the user packages folder.
This means that if a package is installed in the system packages folder and the same package is installed in the user packages folder then the user packages folder version will be loaded.

##### oo_types_uno

This is the path to the `types.rdb` file.
The default is `oo_types_uno = "/usr/lib/libreoffice/program/types.rdb"` and should be changed to suite your system.

The `types.rdb` file is used to determine the UNO types that are available in LibreOffice.
This is usually only needed when building a Calc Addon.

`oo_types_office` and `oo_types_office` are related and usually located in the same place.
If your are running the (SKK) development container then the default values should be fine.

##### oo_types_office

This is the path to the `offapi.rdb` file.
The default is `oo_types_office = "/usr/lib/libreoffice/program/offapi.rdb"` and should be changed to suite your system.

The `offapi.rdb` file is used to determine the UNO types that are available in LibreOffice.
This is usually only needed when building a Calc Addon.

`oo_types_office` and `oo_types_office` are related and usually located in the same place.
If your are running the (SKK) development container then the default values should be fine.

##### require_install_name_match

This is a boolean value that determines if the package file name must match the [lo_pip](#lo_pip) name. The default is `false`.
If set to `true` then the package file name must match the [lo_pip](#lo_pip) name or a message box warning will be displayed.

So if the [lo_pip](#lo_pip) is set to `my_extension_pip` the file name is `my_extension_pip(1).oxt` a message box warning
will be displayed that warns the user that the file must be renamed to `my_extension_pip.oxt` and reinstalled.

##### run_imports

This is an optional list of python packages that must be installed before the extension can be run.
The default is `[]`.

##### run_imports_linux

This is an optional list of python packages that must be installed before the extension can be run on Linux.
These packages are in addition to the [run_imports](#run_imports) list.

##### run_imports_macos

This is an optional list of python packages that must be installed before the extension can be run on Mac OS.
These packages are in addition to the [run_imports](#run_imports) list.

##### run_imports_win

This is an optional list of python packages that must be installed before the extension can be run on Windows.
These packages are in addition to the [run_imports](#run_imports) list.

##### no_pip_remove

This is a list of python packages that should not be removed when packages are being removed. The default is `["pip", "setuptools", "wheel"]`.


##### unload_after_install

This is a boolean value that determines if the extension will be unloaded after the install process is complete. The default is `true`.
If set to `false` then the extension will not be unloaded after the install process is complete.

If you extension needs to use the install library after the install process is complete then set this value to `false`.

##### cmd_clean_file_enabled

This is a boolean value that determines if the extension create uninstall scripts. The default is `true`.

The Extension installs Python packages depending on [[tool.oxt.requirements]](#tooloxtrequirements) and [[tool.oxt.py_packages]](#tooloxtpy_packages) that are configured.
When this parameter is set to `true` then cleanup scripts are created (`.sh` or `.ps1`) during install. Also this will add a `Copy Command` button the uninstall dialog in the extension settings under the uninstall options.

##### cmd_clean_file_prefix

This is the prefix used for the cleanup scripts. The default is `cmd_clean_file_prefix = "cleanup_"` and does not require changing. This is use when cleanup scripts are created.
Requires [cmd_clean_file_enabled](#cmd_clean_file_enabled) to be `true`.

##### pip_shared_dirs

This is the list of folders that are searched for file changes in Python environment.
The default is `["bin", "lib", "include", "inc", "docs", "config"]`. Theses folders are usually in the `site-packages` folder. This only comes into play for uninstalling packages.
Generally speaking there is no reason to change this value.


### [tool.oxt.locale.publisher]

This section contains the various language names for the publisher.

Can contain any number of languages. Must be in the format shown below.
Tokens [publisher](#publisher) and [publisher_url](#publisher_url) can be used in the values.

```toml
[tool.oxt.locale.publisher]
en = { name = "___publisher___", url="___publisher_url___" }
fr = { name = "AmourEsprit", url="___publisher_url___/fr" }
```

The values here are used to update the `build/description.xml` file ( [build_dir](#build_dir) ) and the `dist/update.xml` file, ( see [dist_dir](#dist_dir) ).

See Also Element [/description/publisher](https://wiki.openoffice.org/wiki/Documentation/DevGuide/Extensions/Description_of_XML_Elements#Element_.2Fdescription.2Fpublisher) on OpenOffice Wiki.

**NOTE:** Language codes are not the same as country codes. For example `en` is the language code for English and `US` is the country code for United States. The language code and country code are separated by a `_` (underscore) and not a `-` (dash). Example: `en_US`.

### [tool.oxt.locale.name]

This section contains the names of the extension in various languages.

The values here are used to update the `build/description.xml` file ( [build_dir](#build_dir) ).

Tokens can also be used in the values.

```toml
[tool.oxt.locale.name]
en = "___display_name___"
fr = "Modèle LibreOffice Python Pip"
de = "LibreOffice Python Pip Vorlage"
pt = "Modelo LibreOffice Python Pip"
es = "Plantilla LibreOffice Python Pip"
```

See Also Element [/description/display-name/name](https://wiki.openoffice.org/wiki/Documentation/DevGuide/Extensions/Description_of_XML_Elements#Element_.2Fdescription.2Fdisplay-name) on OpenOffice Wiki.

**NOTE:** Language codes are not the same as country codes. For example `en` is the language code for English and `US` is the country code for United States. The language code and country code are separated by a `_` (underscore) and not a `-` (dash). Example: `en_US`.

### [tool.oxt.locale.desc]

This section contains the description of the extension in various languages.

The values here are used to update the `build/description.xml` file ( [build_dir](#build_dir) ).

Each value here also creates a language file in the `build/pkg-desc` folder.

Tokens can also be used in the values.

```toml
[tool.oxt.locale.desc]
en = "___description___"
fr = "Modèle pour créer des extensions basées sur pip pour LibreOffice"
de = "Vorlage zum Erstellen von pip-basierten Erweiterungen für LibreOffice"
pt = "Modelo para criar extensões baseadas em pip para o LibreOffice"
es = "Plantilla para crear extensiones basadas en pip para LibreOffice"
```

See Also Element [/description/extension-description](https://wiki.openoffice.org/wiki/Documentation/DevGuide/Extensions/Description_of_XML_Elements#Element_.2Fdescription.2Fextension-description) on OpenOffice Wiki.

**NOTE:** Language codes are not the same as country codes. For example `en` is the language code for English and `US` is the country code for United States. The language code and country code are separated by a `_` (underscore) and not a `-` (dash). Example: `en_US`.

---

## Other Resources

- [Toml Builder]

[Toml Builder]: https://amour_spirit.pyscriptapps.com/version-runner/latest/py_packages.html