# Main BEAGLES Window
## Adding New Actions to the Main Window
Say you want to add an action `myAction` to the main BEAGLES window `File` menu that is checkable and disabled by default with the keyboard shortcut Ctrl+m,
- Open `resources/actions/actions.json` and add:
```
...],
"myAction":[
      "Ctrl+m",
      true,
      false
   ]
```

- Open `libs/ui/callbacks/fileCallbacks` and add the callback method `myAction` to the class `FileCallbacks`

- Add your icon `myAction-icon.png` to `resources/icons` and open `resources.qrc` and add the line:
```
<file alias="myAction">resources/icons/myAction-icon.png</file>
```
### Caveats
- Actions are global variables - Avoid namespace collisions with imports
