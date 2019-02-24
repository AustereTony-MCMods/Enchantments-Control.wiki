Base Configuration
-----

Base mod behavior configurated via "config.json" file. It will be created after first game start in ".../config/enchcontrol/" folder.

The structure:

![](https://github.com/AustereTony-MCMods/Enchantments-Control/blob/info/wiki/images/configs/config.png)

### Settings

1. **"external_config"**

Not used in external config. Defines which files will be used for mod init - external or internal. There are internal configs in mod jar in "/assets/enchcontrol/" folder. You can use it instead external configuration, more info below.

2. **"debug_mode"**

Defines ability to use configuration commands. It is recommended to set it to "false" after.

3. **"custom_update_checker"**

There are custom update checker with archaic update messages on world join along with forge checker. You can activate it, just set value to "true". Custom update checker will send chat messages (if new version available) with detailed info: version, releasy type, revision.

4. **"enable_custom_localization"**

Custom localization provided with additional json file, which will be available if this value set to "true". See more below.

External Custom Localization
-----

Mod supports custom localization injection, provided with "localization.json" file. It can be used to overwrite existing translation or provide new one for any cases (you may overwrite vanilla translations and any mod translations for any value (any item name, inscription, etc.). No .lang files creation and editing!

In case of Enchantments Control functions it can be useful to provide localization for overwritten enchantment names.

### Usage

First, you need enable file. Set "enable_custom_localization" in "config.json" to "true". Empty "localization.json"
file will be created after game start, it will be injected after all vanilla and modded .lang files initialization, so it have highest priority.

The structure:

![](https://github.com/AustereTony-MCMods/Enchantments-Control/blob/info/wiki/images/configs/localization.png)

Usage is very easy. If you need to overwrite some translation for some language you need:
1. Add language block (json objects array). Block key is language code in lower case. Just see the picture.
2. Add "translation line" (json object) to language block. It should contain pair of keys: "key" and "value".
"key" is translation key, "value" - localized value.
3. Save changes.

Keep in mind the syntax. If you did it right, this values will be injected to game. You may provide translation for any language and any existing translation key. Values from this file will _overwrite_ any over translation, provided in .lang files.

Internal Configuration Usage
-----

It may be helpful to distribute fully configured mod in single file (only jar archive) so you able to use internal configuration files. They are located in jar in "/assets/enchcontrol/" folder.

Setup is very simple. Just configure mod with external files and when move them into jar (replace existing) and also set "external_config" value (in "config.json") to "false" - mod will use internal files for settings initialization.