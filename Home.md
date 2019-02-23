Enchantment Control is utility designed for editing enchantment properties. It gives you almost complete control over any vanilla or modded enchantment, but it wont let you change its behavior. Configuration available via chat commands and manual settings file editing (an json file).

_Supported MC versions: 1.12.2_

Features
-----
With EC you can:

* **Disable Enchantment**

Make enchantment unobtainable in survival mode.

* **Renaiming** 

Set custom name, it can be easily localized for any language without editing .lang files.

* **Rarity Changing**

Change chances to obtain enchantment at enchantment table.

* **Levels Changing** 

Manage enchantment levels. You able to increase or decrease level amount. New levels will be fully supported (available in creative tab, can be aquired at enchanted table, stacked at anvil). 

* **Custom Enchantability Evaluations**

Setup custom expressions for enchantability range calculation for every enchantment level. This property defines levels range to get some enchantment. Expressions parsing provided with [EvalEx](https://github.com/uklimaschewski/EvalEx) library.

* **Type Changing**

Different enchantments can be applied to specific item groups (tools, armor, etc.) and you free to change it.

* **Applicable Equipment Changing**

Some effects will affect player only if enchanted item equipped at specific slot and you able to change applicable slots.

* **Incompatible Enchantments Management**

Overwrite or expand enchantment incompatibility settings.

* **Compatible Items Management**

Overwrite or add items blacklists or whitelists. Blacklisted items can't be enchanted and only whitelisted items can be enchanted.

This settings are individually for each enchantment and managed via json config, it will be created in mod configuration folder after first game start.

Navigation
-----

[User Guide]()