Overview
-----

To configure enchantments "enchantments.json" file is used. It will be created after first game start and will contain base setting for all vanilla enchantments. Mod enchantments also can be managed, but you need to add them to config first. There are bunch of useful chat commands, some of them will help you add support for new enchantments.

Enchantment configuration must be performed in _singleplayer_. Commands which affect "enchantments.json" file will be unaviable at dedicated server. Such measures should prevent desynchronization (settings file on client and server will be different) while settings debug. 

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

Will show all infirmation about enchantment. You should provide its regstry name. Registry names will be shown along other info with "/ec list-all". Helpful while settings debug. 

* "/ec eval /expression/"

Will evaluate provided expression. Used to debug custom enchantability evaluations. Expressions parsing provided with  EvalEx library.

More info will be provided in according instructions below.

Enchantments Management
-----

Enchantment managed available via "enchantments.json" file. You can reload settings ingame with "/ec reload" and check settings with "/ec info /enchantment registry name/".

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
3. Save changes and restart game (recommended). You also can type "/ec reload" to reload settings for debug. It should instantly affect gameplay.

To enable enchantment just set "enabled" to "true".

### Renaiming

You can setup custom name aand even easily provide localization. Localization instructions available [here](https://github.com/AustereTony-MCMods/Enchantments-Control/wiki/Mod-Configuration#external-custom-localization).

Instruction:
1. Open "enchantments.json" file and navigate to enchantment.
2. Set "name" to desired. It can be translation key (eg. "enchantment.digging") or just final name (eg. "Efficiency")
3. Save changes and restart game (recommended). You also can type "/ec reload" to reload settings for debug. It should instantly affect gameplay.

To reset it just change "name" to default value.

### Rarity Management

Change chances to obtain enchantment at enchantment table. You able to change it only in vanilla range.
There are four rarity types: "COMMON", "UNCOMMON", "RARE" and "VERY_RARE". You should use this values only.

Instruction:
1. Open "enchantments.json" file and navigate to enchantment.
2. Set "rarity" to one of available values. 
3. Save changes and restart game (recommended). You also can type "/ec reload" to reload settings for debug. It should instantly affect gameplay.

To reset it just change "rarity" to default value.

### Levels Management

You able to increase or decrease level amount. New levels will be fully supported (books will be available in creative tabs, can be aquired at enchanted table, stacked at anvil, properties will be scaled and etc.).

Instruction:
1. Open "enchantments.json" file and navigate to enchantment.
2. Set "max_lvl" to desired value. It is not recommended to change "min_lvl".
3. Save changes and restart game (recommended). You also can type "/ec reload" to reload settings for debug. It should instantly affect gameplay.

To reset it just change "max_lvl" to default value.

### Custom Enchantability Evaluations

You can setup custom expressions for enchantability range calculation for every enchantment level. This property defines levels range to get some enchantment with specific level.

File "enchantments.json" will contain same expressions, as used to calculate enchantability for this enchantments
in game code. If you want to setup custom evaluations:
1. Open "enchantments.json" file and navigate to enchantment.
2. Set "custom_evaluations" to "true". Now game will use expresiions defined in "min_ench_eval" and "max_ench_eval" for forenchantability range calculation for each enchantment level.
3. Setup custom evaluations in "min_ench_eval" and "max_ench_eval". It must be math expressions only. Settings file containe examples of vanilla enchantability calculations for each enchantment.

Also note there are some variables, which can be used in expressions:
- "LVL" is enchantment level (available for _BOTH_ "min_ench_eval" and "max_ench_eval" expressions)
- "MIN" minimum enchantability for this enchantment level (available for "max_ench_eval" expression _ONLY_)
4. Save changes and restart game (recommended). You also can type "/ec reload" to reload settings for debug. It should instantly affect gameplay.

You can debug your expressions evaluations with "/ec eval /expression/", but you can use numbers only. Check evaluations after reloading ("/ec reload") with "/ec info /registry name/".

See [EvalEx](https://github.com/uklimaschewski/EvalEx) readme have questions about available math operators and over.
It is pretty easy, but if it is not clear enough, let me know and i may add examples.

To reset it just change "custom_evaluations" to default "false" and enchantment will use its hardcoded expressions.

### Type Management

Enchantments can be applied to specific item groups (tools, armor, etc.) and you free to change it. Available types is: "ALL" (all items), "ARMOR" (any armor piece), "ARMOR_FEET" (boots only), "ARMOR_LEGS", "ARMOR_CHEST", "ARMOR_HEAD" "WEAPON", "DIGGER" (tools), "FISHING_ROD", "BREAKABLE" (anything with durability), "BOW" and "WEARABLE" (any accessories).


Instruction:
1. Open "enchantments.json" file and navigate to enchantment.
2. Set "type" to one of available values. 
3. Save changes and restart game (recommended). You also can type "/ec reload" to reload settings for debug. It should instantly affect gameplay.

To reset it just change "type" to default value.

### Applicable Equipment Slots Management

Some effects will affect player only if enchanted item equipped at specific slot and you able to change applicable slots. Available values is: "MAINHAND", "OFFHAND", "FEET", "LEGS", "CHEST", and "HEAD". You can use any of its combinations and them all (just use "ALL" instead of enumeration of all values).

Instruction:
1. Open "enchantments.json" file and navigate to enchantment.
2. Change "equipment_slots" array. Add or remove values. 
3. Save changes and restart game (recommended). You also can type "/ec reload" to reload settings for debug. It should instantly affect gameplay.

To resetit just change "equipment_slots" to default value.

### Incompatible Enchantments Management

Overwrite or expand enchantment incompatibility settings.

There are additional setting "incompat_mode", which defines would enchantment check its hardcoded base settings or EC setting only. So set it to:
- "0" - if enchantment should use both hardcoded settings and config setting
- "1" - use config settings only

Instruction:
1. Open "enchantments.json" file and navigate to enchantment.
2. Change "incompatible" array. Add registry names of enchantments you want to make incompatibble with it.
Note. You should also add this enchantment to "incompatible" array for defined inchantments to make incompatibility vise versa.
3. Save changes and restart game (recommended). You also can type "/ec reload" to reload settings for debug. It should instantly affect gameplay.

To reset it just change "incompat_mode" to "0" and clear "incompatible" array.

### Compatible Items Management

Overwrite or add items blacklists or whitelists. Blacklisted items can't be enchanted and only whitelisted items can be enchanted.

There are additional setting "applicability_mode", which defines would enchantment check its hardcoded base settings or EC setting only. So set it to:
- "0" - if enchantment should use both hardcoded settings and config setting
- "1" - use config settings only

Instruction:
1. Open "enchantments.json" file and navigate to enchantment.
2. Set item list mode: "0" - blacklist, "1" - whitelist. 
3. Change "items_list" array. Add items registry names.
4. Save changes and restart game (recommended). You also can type "/ec reload" to reload settings for debug. It should instantly affect gameplay.

To reset it just change "applicability_mode" and "items_list_mode" to "0" and clear "items_list" array.