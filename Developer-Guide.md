<details>
  <summary>Table of Contents:</summary>

* [Contributing](#contributing)
* [Style](#style)
    * [Naming](#naming)
    * [Documentation](#documentation)
    * [Imports](#imports)
        * [Imports Example](#imports-example)
* [Project Directory Structure](#project-directory-structure)
* [Main BEAGLES Window](#main-beagles-window)
    * [Adding New Actions to the Main Window](#adding-new-actions-to-the-main-window)
        * [New Action Caveats](#new-action-caveats)

</details>

# Contributing
`A note on exec() Usage:`  

- In the `__init__()` for BeaglesMainWindow you will find a bit of metaprogramming for setting up menu actions in the nested function `createActions()`. Replacement pull requests for this will likely be outright rejected; unless the replacement is simpler and easier to maintain than the business logic using the exec() statement. To quote Ray Hettinger, "There is nothing unholy about using exec."([source](https://bugs.python.org/issue3974)) . 


# Style 
🏴‍☠️`The PEP8 is more what you'd call 'guidelines' than actual rules.`🏴‍☠️
- Wrap at ~90 characters
## Naming
- camelCase for modules, methods, actions, and class attributes that touch PyQt
- snake_case for parameters and local variables but also for backend modules, methods, and class attributes.
- SCREAMING_SNAKE_CASE for global constants
- PascalCase for classes; XmlHttpParser is preferable to XMLHTTPParser
- Icon file names should be descriptive of the icon's pictogram  
(avoids needing duplicate icons for actions with the same icon)
## Documentation
- [Google style](https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html) docstrings
- [PEP484](https://www.python.org/dev/peps/pep-0484/) type hinting
## Imports
- Do not use relative imports; `from libs.io.yolo import YoloWriter` is preferred to `from ..yolo import YoloWriter`
1. Standard Library - shortest name → longest name; then alphabetically by module name
2. Third-party - alphabetical by module name
3. Local Library - alphabetical by module name
### Imports Example
```python
import os
import sys
import errno
from django.urls import include, path
import numpy as np
import PyQt5
import tensorflow
import libs.actions
import libs.module
```
# Project Directory Structure
* libs → local modules library
    * cythonUtils → cython modules
    * dark → darknet layers and operations
    * net → backend interface modules
    * scripts → miscellaneous functionality to be moved and non-python scripts
    * ui → BEAGLES user interface library
        * callbacks → callbacks for actions from `resources/actions/actions.json`
        * functions → methods used by callbacks
    * util → utility modules that extend backend functionality
* requirements → requirements files for pip
* resources → BEAGLES GUI resources


# Main BEAGLES Window
## Adding New Actions to the Main Window
Say you want to add an action `myAction` to the main BEAGLES window `File` menu that is checkable and disabled by default with the keyboard shortcut Ctrl+m,
- Open `resources/actions/actions.json` and add:
```json
...],
"myAction":[
      "Ctrl+m",
      true,
      false
   ]
```

- Open `libs/ui/callbacks/fileCallbacks` and add the callback method `myAction` to the class `FileCallbacks`

- Add your icon `myAction-icon.png` to `resources/icons` and open `resources.qrc` and add the line:
```xml
<file alias="myAction">resources/icons/myAction-icon.png</file>
```
### New Action Caveats
- Actions are global variables - avoid creating namespace collisions with imports; when in doubt print the globals() dict with something like:
```python
print([': '.join([str(key), str(globals()[key])]) for key in globals()])
```
