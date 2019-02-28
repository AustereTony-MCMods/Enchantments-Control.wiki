Base Configuration
-----

Base mod behavior configurated via "config.json" file. It will be created after first game start in ".../config/enchcontrol/" folder.

The structure:

![](https://github.com/AustereTony-MCMods/Enchantments-Control/blob/info/wiki/images/configs/config.png)

### Settings

**Main**

Main settings.

1. **"external_config"**

Not used in external config. Defines which files will be used for mod init - external or internal. There are internal configs in mod jar in "/assets/enchcontrol/" folder. You can use it instead external configuration, more info below.

2. **"debug_mode"**

Defines ability to use configuration commands. It is recommended to set it to "false" after.

3. **"custom_update_checker"**

There are custom update checker with archaic update messages on world join along with forge checker. You can activate it, just set value to "true". Custom update checker will send chat messages (if new version available) with detailed info: version, releasy type, revision.

4. **"custom_localization"**

Custom localization provided with additional json file, which will be available if this value set to "true". See more below.

**Tweaks**

Improvements for enchantments.

1. **"hide_curses"**

Cursed enchantments will be removed from tooltips and description (if enabled).

2. **"notify_cursed"**

If curses hidden, and item enchanted with curse enchantments and this set to "true" item tooltip will contain "Cursed" hint.

3. **"roman_numerals"**

EC uses automatic conversion to roman numerals - now it capable to display any value properly. If set to "false" standard numbers will be displayed instead of roman numerals.

4. **"enchantment_table_level_cap"**

Defines maximum level of enchantment available at enchantment table. Useful only if enchantment level is increased with config.

5. **"anvil_level_cap"**

Defines maximum level of enchantment which can be stacked an anvil. Useful only if enchantment level is increased with config.

6. **"merchant_deals_level_cap"**

Defines maximum level of enchantment available from villager merchants. Useful only if enchantment level is increased with config.

7. **"dungeon_loot_level_cap"**

Defines maximum level of enchantment which can be spawned in chest. Useful only if enchantment level is increased with config.

8. **"creative_tab_level_cap"**

Defines amount of enchanted books for enchantment displayed at overall creative tab. Useful only if enchantment level is increased with config.

**Tooltips**

Tooltips settings.

1. **"enabled"**

If "true" enchanted items and books tolltips will contain enchantments description. You should provide description via "enchantments.json". Also mod will use description provided for Enchantment Descriptions Mod.

2. **"show_hint"**

If "true" hint about key to press to display descriptions will be displayed on tooltip.

3. **"location"**

If "0" - show descriptions after enchantment names, if "1" show descriptions in the end of tooltip.

4. **"separator"**

Separator is line between multiple descriptions. Shows defined symbols as separator line, if set to "" separator will absent.

5. **"for_books"**

If "true" description will be shown for enchanted books.

6. **"for_items"**

If "true" description will be shown for enchanted items.

7. **"show_domain"**

If "true" description also will contain mod name which add this enchantment.

**Mod Support**

Different mods enchantments mechanics support.

1. **"load_enchantment_descriptions_desc"**

Enchantments Control will use enchantment description from any mod, which provides Enchantment Descriptions Mod descriptions (only if EC config doesn't contain description for enchantment).

2. **"upload_desc_to_enchantment_descriptions"**

If EC config contains descriptions for some enchantments it will be used by Enchantment Descriptions Mod (only if there is no description, provided for ED). 

3. **"thermal_expansion"**

If "true" recipes for "Arcane Ensorcellator" with disabled enchantments will be unavailable. 

External Custom Localization
-----

Mod supports custom localization injection, provided with "localization.json" file. It can be used to overwrite existing translation or provide new one for any cases (you may overwrite vanilla translations and any mod translations for any value (any item name, inscription, etc.). No .lang files creation and editing!

In case of Enchantments Control functions it can be useful to provide localization for overwritten enchantment names or for descriptions.

### Usage

First, you need enable file. Set "enable_custom_localization" in "config.json" to "true". Empty "localization.json"
file will be created after game start, it will be injected after all vanilla and modded .lang files initialization, so it have highest priority.

The structure:

![](https://github.com/AustereTony-MCMods/Enchantments-Control/blob/info/wiki/images/configs/localization.png)

Usage is very easy. If you need to add translation for some language you need:
1. Add language block (json objects array). Block key is language code in lower case. Just see the picture.
2. Add "translation line" (json object) to language block. It should contain pair of objects: "key" and "value".
"key" is translation key, "value" - localized value.
3. Save changes.

Keep in mind the syntax. If you did it right, this values will be injected to game. You may provide translation for any language and any existing translation key. Values from this file will _overwrite_ any over translation, provided in .lang files.

Internal Configuration Usage
-----

It may be helpful to distribute fully configured mod in single file (only jar archive) so you able to use internal configuration files. They are located in jar in "/assets/enchcontrol/" folder.

Setup is very simple. Just configure mod with external files and when move them into jar (replace existing) and also set "external_config" value (in "config.json") to "false" - mod will use internal files for settings initialization.