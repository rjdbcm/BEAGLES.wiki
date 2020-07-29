# Main BEAGLES Window
## Adding New Actions to the Main Window
Say you want to add an action `myAction` to the main BEAGLES window that is checkable and disabled by default with the keyboard shortcut Ctrl+m,
start by opening `resources/actions/actions.json` and adding:
```
...],
"myAction":[
      "Ctrl+m",
      true,
      false
   ]
```
