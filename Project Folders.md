## Files & Folders

Only a few folders are required for a project to build.
The rest of the folders are from the [Live LibreOffice Python](https://github.com/Amourspirit/live-libreoffice-python) that this project was generated from.

### Files

#### pyproject.toml

The `./pyproject.toml` file is the main configuration file for the project.

See the [pyproject.toml](./pyproject.toml) file for more information.

#### make.py

The `./make.py` file is the main entry point for building the extension.

See Also: [How do I build my extension?](./FAQ#user-content-how-to-build)

### Folders

#### Source Folders

##### src

The `./src` folder is where the source code for building the extension is located.
Generally speaking it will not be necessary to modify the contents of this folder.

##### oxt

The `./oxt` folder is the extension source code.
When the extension is built the modified output of this folder is placed in the [build](#build) folder and the contents of the [build](#build) folder is packaged into the [dist](#tmp_dist) folder.

If your are doing extras for your extension then this is generally where you will be working.

The `./oxt/___lo__pip___` folder contains the module that is used to install python packages into the extension. This folder is renamed to the value of [lo_pip](./pyproject.toml#lo_pip) when the extension is built. Do not rename this folder manually.

The `./oxt/config` folder contains the configuration files for the extension. These files are automatically updated by the build process and do not need to be modified.

The `./otx/icons` folder contains icons for your extension. Replace the icons in this folder with your own icons.

The `./otx/pythonpath` folder contains the python code for your extension. If you have no python code then this folder should be deleted.

The `./oxt/resource` folder contains the various language files for the extension.

#### Generated Folders

##### build

- `./build` folder is where the extension is built to by default.
- `./build` folder is not tracked by git.
- `./build` folder is created/replaced when the extension is built.
- `./build` location can be changed by modifying the [build_dir](./pyproject.toml#build_dir) config value.

##### dist

By default this folder is named `./tmp_dist`.
The name of this folder is set in the [dist_dir](pyproject.toml#dist_dir) configuration setting.
The `./tmp_dist` folder is excluded in `.gitignore` and therefore the [dist_dir](pyproject.toml#dist_dir) configuration setting should not be changed to something like `dist_dir = "dist"`.

When the the extension is built the outputted extension (`.oxt`) and update file will be placed in this folder.

### test

`./test` folder is where the tests are located.

To run test type `pytest` on the command line.

### Other Files and Folders

Other files and folders are from project setup and the [Live LibreOffice Python](https://github.com/Amourspirit/live-libreoffice-python) project that this project was generated from.
