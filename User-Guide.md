Overview
-----

To configure enchantments "enchantments.json" file is used. It will be created after first game start and will contain base setting for all vanilla enchantments. Mod enchantments also can be managed, but you need to add them to config first. There are bunch of useful chat commands, some of them will help you add support for new enchantments.

Chat Commands
-----

Available commands can be displayed with "/ec help". Command list:

* "/ec list-all"

Will show in chat list of all existing enchantments with domain, localized name and registry name. Enchantments will be ordered by domains (mod names). 

* "/ec file-all"

Will create file in config folder with all existing enchantments list. Enchantments will be ordered by domains (mod names). It is helpful if enchantment list not fits available chat history size (list may be cutted).
* "/ec list-unknown"

Will show list of all unknown enchantments - probably modded ones, which absent in "enchantments.json" file.

* "/ec file-unknown"

Same as "/ec file-all", but for unknown enchantments.

* "/ec clear"

Will clear "enchantments.json" file.

* "/ec reload"

Will reload settings from "enchantments.json" file. Most of the settings will be applied, but it recommended to restart game. Helpful while settings debug.

* "/ec backup"

Will create timestamped "enchantments.json" file backup in mod config directory.

* "/ec update"

Will add base settings for unknown enchantments to "enchantments.json" file.

* "/ec info /registry name/"

Will show all infirmation about enchantment. You should provide its regstry name. Helpful while settings debug.

* "/ec eval /expression/"

Will evaluate provided expression. Used to debug custom enchantability evaluations. Expressions parsing provided with  library.

More info will be provided in according instructions below.

Enchantments Management
-----

Enchantment managed available via "enchantments.json" file.

The structure:

![](https://github.com/AustereTony-MCMods/Enchantments-Control/blob/info/wiki/images/configs/enchantments.png)

### Navigation
* [Disabling Enchantments](https://github.com/AustereTony-MCMods/Enchantments-Control/wiki/User-Guide#disabling-enchantments)
* [Renaiming](https://github.com/AustereTony-MCMods/Enchantments-Control/wiki/User-Guide#renaiming)
* [Rarity Management](https://github.com/AustereTony-MCMods/Enchantments-Control/wiki/User-Guide#rarity-management)
* [Levels Management](https://github.com/AustereTony-MCMods/Enchantments-Control/wiki/User-Guide#levels-management)
* [Custom Enchantability Evaluations](https://github.com/AustereTony-MCMods/Enchantments-Control/wiki/User-Guide#custom-enchantability-evaluations)
* [Type Management](https://github.com/AustereTony-MCMods/Enchantments-Control/wiki/User-Guide#type-management)
* [Applicable Equipment Slots Management](https://github.com/AustereTony-MCMods/Enchantments-Control/wiki/User-Guide#applicable-equipment-slots-management)
* [Incompatible Enchantments Management](https://github.com/AustereTony-MCMods/Enchantments-Control/wiki/User-Guide#incompatible-enchantments-management)
* [Compatible Items Management](https://github.com/AustereTony-MCMods/Enchantments-Control/wiki/User-Guide#compatible-items-management)

### Disabling Enchantments

Disabled enchantment will become unobtainable in survival mode, but still we available in creative tabs and with "/enchant" command.

Instruction:
1. Open "enchantments.json" file and navigate to enchantment.
2. Set "enabled" to "false".
3. Save changes and restart game (recommended). You also can type "/ec reload" to reload settings. It will instantly affect gameplay.

To enable enchantment just set "enabled" to "true".

### Renaiming

WIP

### Rarity Management

WIP

### Levels Management

WIP

### Custom Enchantability Evaluations

WIP

### Type Management

WIP

### Applicable Equipment Slots Management

WIP

### Incompatible Enchantments Management

WIP

### Compatible Items Management

WIP