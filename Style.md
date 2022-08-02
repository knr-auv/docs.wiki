# General

We agreed upon usage of some tools in our organization, to keep our code clean and consistent:
- **Auto-formatter** _Black_
- **Imports sorter** _isort_
- **Linter** _Pylint_

This wiki page shows how to setup and configure those tools :nerd_face:

# Visual Studio Code
## Installation
Setup for VSC is really easy! Just download these 3 extensions!
Below there are links to marketplace and commands for VSC to actually install extensions without serching in GUI.
To install them, just copy the code after lunching VSC Quick Open (`Ctrl+P`).

### [_Black_](https://marketplace.visualstudio.com/items?itemName=ms-python.black-formatter) 
```
ext install ms-python.black-formatter
```

### [_isort_](https://marketplace.visualstudio.com/items?itemName=ms-python.isort) 
```
ext install ms-python.isort
```

### [_Pylint_](https://marketplace.visualstudio.com/items?itemName=ms-python.pylint) 
```
ext install ms-python.pylint
```

## Configuration
### _Black_ and _isort_

To configure auto-formatter and import sorter, simply open global settings.json (`Ctrl+Shift+P` > Preferences:Open Settings(JSON)) or add workspace setting. 
In these settings, just put lines that enable these tools with on-save actions just like in [example settings](https://github.com/knr-auv/docs/blob/main/settings.json). This config differs from standard _Black_ config in length of the line (_PEP_ 80 vs _Black_ 88 vs _Ours_ 120 for 4K/Wide screens).

### _Pylint_

Pylint will run right after installation in VSC. Most likely you need to provide some kind of per-workspace config, so called `.pylintrc`, just like in [zed-utils .pylintrc](https://github.com/knr-auv/zed-utils/blob/main/.pylintrc).

Linter results will be shown in _Problems_ tab in VSC. Try to minimize the number of problems, but don't bother if you lack _docstring_ to `main()` function :wink:.