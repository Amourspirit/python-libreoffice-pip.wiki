## Debugging using IDE

By default this extension installs [debugpy]. This allows you to debug your extension using an IDE. In this example we will use Visual Studio Code. The debugger is only available when the `ENABLE_LIBREOFFICE_DEBUG` environment variable is set to `1`.

### Test Debugging

If you have the [APSO](https://extensions.libreoffice.org/en/extensions/show/apso-alternative-script-organizer-for-python) extension installed you can debug the `hello_world` function.

First Open VS Code in the extension folder. See [Extension install folder](#extension-install-folder) and [Starting VS Code](#starting-vs-code) for more information.

Next set the `ENABLE_LIBREOFFICE_DEBUG` environment variable to `1` and start LibreOffice from the terminal. See [Setting debug mode in Linux/MacOS](#setting-debug-mode-in-linuxmacos) and [Setting debug mode in Windows](#setting-debug-mode-in-windows) for more information.

Attach VS Code to the debug session. See [Attach VS Code to Debug Session](#attach-vs-code-to-debug-session) for more information.

With VS Code attached to debug session now go back to running LibreOffice and start a APSO Python console.

In the APSO Python console run the following code:

```python
>>> from pip_hello_world import hello_world
>>> hello_world()
```

When the `hello_world` function is called the debugger should stop at the breakpoint set in the `pip_hello_world` module.

![break_mgr breakpoint hit](https://github.com/user-attachments/assets/df06968c-b253-4f86-8e44-0b1d18e27efe)

Now you can step through the code and set breakpoints as needed.

### launch.json

The extension template provide `.vscode/launch.json` file that you can use to configure the debugger. The `launch.json` file is located in the `.vscode` folder in the root of your project. The `launch.json` file contains the configuration settings for the debugger.

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Attach to LibreOffice Extension",
            "type": "debugpy",
            "request": "attach",
            "connect": {
                "host": "localhost",
                "port": 5678
            },
            "pathMappings": [
                {
                    "localRoot": "${workspaceFolder}",
                    "remoteRoot": "${workspaceFolder}"
                }
            ],
            "justMyCode": false
        },
        {
            "name": "Python: Current File",
            "type": "debugpy",
            "request": "launch",
            "program": "${file}",
            "console": "integratedTerminal",
            "justMyCode": true
        },
    ]
}
```

The port number is determined by the [libreoffice_debug_port](./pyproject.toml#libreoffice_debug_port) value. The default value is `5678`.

When the extension is installed into LibreOffice that extension install folder will contain a `.vscode` folder with the `launch.json` file. The location of the `.vscode` folder is where VS Code should be started from. This will allow VS Code to use the `launch.json` file to configure the debugger and connect to the running LibreOffice instance.

### Extension install folder

This is a little more tricky to locate. LibreOffice extensions are installed in the user profile folder.

On Linux and MacOs this is located in

```
~/.config/libreoffice/4/user/uno_packages/cache/uno_packages/random_name.tmp_
```

On Windows this is located in:
```
c:\Users\username\AppData\Roaming\LibreOffice\4\user\uno_packages\cache\uno_packages\random_name.tmp_
```

Where `random_name.tmp_` is a randomly generated folder name. For each extension installed a new folder is created with a random name. Futhermore when an extension is updated or reinstalled the folder name will change.

![Screen shot of uno packages folder containig randomly named files and folders](https://github.com/user-attachments/assets/91fd8616-371f-4ef3-94ad-6025312e564c)

Once you have located the random folder name, if the extension is freshly installed you can use the the most recently created folder, you can open it and you should see a folder that matches the name of the extension. In this case the extension is named `OooPip.oxt` 

![Screen shot of randomly named folder that contains subfolder of OooPip.oxt](https://github.com/user-attachments/assets/940fecc2-07e3-4d42-8237-2e67deaa5038)

Inside the extension folder you will find the `.vscode` folder with the `launch.json` file.

![Screen shot showing contents of OooPip.oxt folder](https://github.com/user-attachments/assets/d93bbbcf-4c34-48b4-965e-7c44806e3ec4)

This is the folder that you need to start Visual Studio Code from. This will allow Visual Studio Code to use the `launch.json` file to configure the debugger and connect to the running LibreOffice instance.

### Starting VS Code

Once you have located the extension folder (`OooPip.oxt`) that contains the `.vscode` folder you can start Visual Studio Code from that folder. This will allow Visual Studio Code to use the `launch.json` file to configure the debugger and connect to the running LibreOffice instance.

One way to start VS Code here is to open a terminal and navigate to the folder and run `code .` to start VS Code in the current folder.

```bash
user@computer:~/.config/libreoffice/4/user/uno_packages/cache/uno_packages/lu1324471dxhf9.tmp_/OooPip.oxt
$ code .
```

**Note:** Visusal Studio Code must have the `Python Debugger` extension installed. You can install it from the Extensions view by searching for `Python Debugger` and clicking on the Install button.

### Setting debug mode

#### Setting debug mode in Linux/MacOS

In Linux and MacOS, you can set the debug mode by running the following command in a terminal:

```bash
export ENABLE_LIBREOFFICE_DEBUG=1
```

The `ENABLE_LIBREOFFICE_DEBUG` environment variable must be set before starting LibreOffice. This will enable the debugger for the current terminal session. You can now start LibreOffice from the terminal:


```bash
soffice --calc
Waiting for debugger attach on port  5678
```

Optionally you can also set the `PYDEVD_DISABLE_FILE_VALIDATION` environment variable to `1` to disable file validation. This will hide the frozen modules warning message.

```bash
export PYDEVD_DISABLE_FILE_VALIDATION=1
```

#### Setting debug mode in Windows

In Windows, you can set the debug mode by running the following command in a terminal:

```cmd
set "ENABLE_LIBREOFFICE_DEBUG=1"
```

The `ENABLE_LIBREOFFICE_DEBUG` environment variable must be set before starting LibreOffice. This will enable the debugger for the current terminal session. You can now start LibreOffice from the terminal:


```cmd
soffice --calc
Waiting for debugger attach on port  5678
```


### Attach VS Code to Debug Session

Once LibreOffice is started from the terminal and you see `Waiting for debugger attach on port 5678`, you can attach VS Code to the running process. You can do this by selecting the `Attach to LibreOffice Extension` configuration in the `Run and Debug` view and clicking the `Start Debugging` button.

![Screen shot of VS Code window with mouse over Run and debug - Attach to LibreOffice Extension](https://github.com/user-attachments/assets/a49cfbec-0aa1-4cc4-bf20-a32d9eb79d0b)

Once Attached you will see the Debug and Run toolbar.

![Sceen shot of VS Code Run and Debug Toolbar](https://github.com/user-attachments/assets/88b12b7a-eff6-4c95-ad93-fe06e05f9154)

### Setting Breakpoints

The extension has a sepecial `BreakMgr` class that is used to set breakpoints in the extension code.

In the `pip_hello_world` module we can see an example of how to use the `BreakMgr` class to set a breakpoint.

```python
1.  from __future__ import annotations
2.  from lo_pip.debug.break_mgr import BreakMgr
3. 
4.  break_mgr = BreakMgr()
5.  break_mgr.add_breakpoint("oxt.pythonpath.pip_hello_world")
6.
7.  def hello_world() -> None:
8.     break_mgr.check_breakpoint("oxt.pythonpath.pip_hello_world")
9.     hello = "Hello"
10.    world = "World!"
11.    print(f"{hello} {world}")
```

`break_mgr` is an instance of the `BreakMgr` class.
The `add_breakpoint` method on line 5 is used to notify the `BreakMgr` that if a check is done for `oxt.pythonpath.pip_hello_world` then it is a valid break point.
The `check_breakpoint` on line 8 method is used to check if a breakpoint is set. If a breakpoint is set the debugger will stop at on that line.

![break_mgr breakpoint hit](https://github.com/user-attachments/assets/df06968c-b253-4f86-8e44-0b1d18e27efe)

If Line 5 were commented out, the debugger would not stop at line 8.
This is by design. I allow for a easy way to control breakpoint locations in the code at the top of the module.

Once the first breakpoint is hit, VS Code should respect normal breakpoint behavior.

![Screen shot of VS code in debug mode stopped on a manual breakpoint](https://github.com/user-attachments/assets/a656d503-a930-4612-a546-72ba94c4872a)


[debugpy]: https://pypi.org/project/debugpy/