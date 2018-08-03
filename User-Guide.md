By default ReBind uses external configs. Files will be created in ".../config/rebind" directory after first game start. Configs are json files, so mind syntax while editing it. If you want hide your settings or redistribute it, there are ability to switch to internal configs, they are located in jar file at ".../assets/rebind". To do this open "rebind.json" (within jar) and change "external_config" field to "true". Copy your external settings to internal configs and save it, update files in jar.

Changing Names
-----
You can set custom keybindings names, but you will need to add localization for new names manually.

1. Open configuration file and find key which you want to change and set “name” to desired value (e.g. “name”: “testName”) and then add localization to ReBind lang files in (e.g. testName =Test Key - example). Look for lang files in “rebind.jar/assets/rebind/lang/”.
2. Save changes and update files in archive (if you changed lang files or using internal config).

The game uses value from this field as localization key, so if you will not provide localization, it will be displayed "as is" (e.g. "name": "My Key" -> "My Key" in controls menu with any language).

**Example**

Line in "keybindings.json":

`"mc_inventory": { "holder": "", "name": "key.backpack", "category": "mc.inventory", "key": 18, "mod": "", "enabled": true},`

Line in lang file (e.g. "en_US.lang"):

`key.backpack=Backpack`

Result:
![](https://github.com/AustereTony-MCMods/ReBind/blob/info/images/example_change_name.png)

Changing Categories
-----
With this you can move keybindings to other categories or even create custom one.

1. Open configuration file and find key which you want to change and set “category” to one of other vanilla categories. You must move changed binding line to appropriate category block. If you want set a custom directory just set give it new name (e.g. “category”: “category.test”) and then add localization to mod lang files (e.g. category.test=Test Category).
2. Save changes.

The game uses value from this field as localization key, so if you will not provide localization, it will be displayed "as is" (e.g. "category": "My Category" -> "My Category" in controls menu with any language).

Changing Default Keys
-----
Keybindings will use specified key as default. Also you can create combinations with ALT, SHIFT and CONTROL.

1. Open configuration file and find key which you want to change and set “key” to desired value (see [Key Codes](https://minecraft.gamepedia.com/Key_codes)). To create default combination set “mod” to desired value (e.g. “mod”: “SHIFT”).
2. Save changes.

Sorting In Controls Menu
-----
The keybindings order in controls is defined by the order of appropriate line with description in configuration file. Replace lines to change the keybindings and categories order in controls menu. Keybindings from same categories must follow each other.

Hiding 
-----
Keybindings will be removed from controls menu but still work in game.

1. Open configuration file and find key which you want to hide and set “enabled” flag to “false”.
2. Save changes.

Disabling
-----
Keybindings will be removed from controls menu and disabled in game.

1. Open configuration file and find key which you want to disable and set “key” to 0 (zero) and “enabled” flag to “false”.
2. Save changes.

Merging
----
_This is experimental feature. Not all merged keybindings will work properly or even just work. Test it attentively._

You can merge keybindings with similar functions for more flexible control. Is no limit to the number of merged keybindings. Merged keybindings will be hidden from controls menu (except main one).

1. Open configuration file and choose key which you want use as main (it will present in controls menu and all changes will affect merged keybindings). All merged keybindings will be bound to it. Copy that key id (something like “mc_attack”) and paste it to the “holder” section of every keybinding you want bound to it. All merged keybindings functions will fire when main keybinding is pressed.
2. Save changes.

_If some merged keybindings functions doesn’t work or work bad try to change main keybinding to other. You can configure main keybinding as you want (give it new name, category, key, etc.)_



