## Files & Folders

Only a few folders are required for a project to build.
The rest of the folders are from the [Live LibreOffice Python](https://github.com/Amourspirit/live-libreoffice-python) that this project was generated from.

### Files

#### make.py

The `./make.py` file is the main entry point for building the extension.

See Also: [How do I build my extension?](./FAQ#user-content-how-to-build)

### Folders

#### src

The `./src` folder is where the source code for building the extension is located.

#### oxt

The `./oxt` folder is the extension source code.

#### build

The `./build` folder is where the extension is built to by default.

The `./build` folder is not tracked by git.

The `./build` folder is created/replaced when the extension is built.

The `./build` can be changed by modifying the [build_dir](./pyproject.toml#build_dir) config value.

#### tmp_dist

The `./tmp_dist` folder is where the extension is packaged to by default.
The name of this folder is set in the [dist_dir](pyproject.toml#dist_dir) configuration setting.
The `./tmp_dist` folder is excluded in `.gitignore` and therefore the [dist_dir](pyproject.toml#dist_dir) configuration setting should not be changed to something like `dist_dir = "dist"`.

When the the extension is built the output will be placed in this folder.
