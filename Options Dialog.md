## Extension Manager

By Opening the Extension Manager you can access the extensions options.

![2023-10-16_17-19-39](https://github.com/Amourspirit/python-libreoffice-pip/assets/4193389/b2d5dedf-d2e9-481c-bbb6-f03070ec1380)


## Options

The options dialog allows you to configure the extension logging options.

![2023-10-16_17-18-39](https://github.com/Amourspirit/python-libreoffice-pip/assets/4193389/45674bd3-83c4-41d5-8765-8e52fd235367)

It is possible to add your own options for you extension.

[./oxt/\_\_\_lo_pip\_\_\_/dialog/handler/example.py](https://github.com/Amourspirit/python-libreoffice-pip/blob/main/oxt/___lo_pip___/dialog/handler/example.py) contains a `ButtonListener` class and a `OptionsDialogHandler` class. Using these classes as an example you can add your own options to the options dialog.

To see the example in the options dialog do the following:

In [py_runner.py](https://github.com/Amourspirit/python-libreoffice-pip/blob/main/oxt/py_runner.py) add the following to the end of the file.

```python
from ___lo_pip___.dialog.handler import example

g_ImplementationHelper.addImplementation(
    example.OptionsDialogHandler, example.IMPLEMENTATION_NAME, (example.IMPLEMENTATION_NAME,)
)
```

In [options.xcu](https://github.com/Amourspirit/python-libreoffice-pip/blob/main/oxt/config/options.xcu) add the following node:

```xml
<node oor:name="___lo_identifier___.ex" oor:op="fuse">
    <prop oor:name="Id">
        <value>___lo_identifier___</value>
    </prop>
    <prop oor:name="Label">
        <value xml:lang="en-US">Example</value>
    </prop>
    <prop oor:name="OptionsPage">
        <value>%origin%/../dialogs/example.xdl</value>
    </prop>
    <prop oor:name="EventHandlerService">
        <value>___lo_implementation_name___.Example</value>
    </prop>
    <prop oor:name="GroupId">
        <value></value>
    </prop>
    <prop oor:name="GroupIndex">
        <value>0</value>
    </prop>
</node>
```

Rebuild and install extension. Now there will be an example tab in the options dialog.

![2023-10-16_17-36-48](https://github.com/Amourspirit/python-libreoffice-pip/assets/4193389/6454ecfd-e679-4c65-b7fd-f18ee7954866)
