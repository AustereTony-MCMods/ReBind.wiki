By default ReBind uses external configs. Files will be created in ".../config/rebind" directory after first game start. Configs are json files, so mind syntax while editing it. If you want hide your settings or redistribute it, there are ability to switch to internal configs, they are located in jar file at ".../assets/rebind". To do this open "rebind.json" (within jar) and change "external_config" field to "true". Copy your external settings to internal configs and save it, update files in jar.

Changing Names
-----
You can set custom keybindings names, but you will need to add localization for new names manually.

1. Open configuration file and find key which you want to change and set “name” to desired value (e.g. “name”: “testName”) and then add localization to mod lang files in (e.g. testName =Test Key - example). Look for lang files in “rebind.jar /assets/rebind/lang/”.
2. Save changes and update files in archive (if you changed lang files or using internal config).

The game uses value from this field as localization key, so if you will not provide localization, it will be displayed "as is".

Changing categories
-----
With this you can move keybindings to other categories or even create custom one.

1. Open configuration file and find key which you want to change and set “category” to one of other vanilla categories. You must move changed binding line to appropriate category block. If you want set a custom directory just set give it new name (e.g. “category”: “category.test”) and then add localization to mod lang files (e.g. category.test=Test Category).
2. Save changes.

The game uses value from this field as localization key, so if you will not provide localization, it will be displayed "as is".

