## Using the CONFIG.JSON file

To configure the options included in this mod, open the **example-config.json** file from the mod folder with a text editor on your computer (TextEdit on Mac, Notepad/Notepad++ on Windows, or any code-editing application will work). If this is your first time using the mod, rename the file to **config.json**.

In the file, you will see a long list of options formatted like:

`"AbigailVariant": "vanilla",`

The text in the first set of quotes (e.g. "AbigailVariant") is the name of the option, which is used in the code of the mod: do not change this text, or the option won’t work properly!

The text in the second set of quotes (e.g. "vanilla") is the option that is currently chosen; this is what you will change to whichever option you prefer for that character. A full list of all the options and their possible choices, with reference images, is provided on this wiki; see the links in the section below, or browse in the sidebar to the right.

Some options in the **config.json** only apply to certain variants of characters or depend on the values of other options. Do not delete options from the config file even if they seem irrelevant to your game!

If for some reason you delete, rename or corrupt the config.json file, it will be recreated automatically the next time the game launches, with default options selected. 

## Options FAQ

### How to use the toggle options

* Almost all of the toggle options ("[NPC]Variant", etc) have three options: `vanilla`, `modded`, and `disable`. (Alex, Evelyn, and George have `vanilla`, `samoan`, `hispanic`, and `disable`; Leah has `vanilla`, `native`, `butch`, and `disable`.)
  * Choosing `vanilla` will show the vanilla version of the NPC with different outfits for each season. This is equivalent to using the **Seasonal Villager Outfits** mod.
  * Choosing `modded` will show the Diverse Stardew Valley version of the NPC, with different outfits for each season. **IMPORTANT**: Some NPCs have **multiple** Diverse Stardew Valley versions; they are marked on the [List of options](https://github.com/minervamaga/SVO-for-DSV/wiki/List-of-options) page as such, and you **must** review their [individual options](https://github.com/minervamaga/SVO-for-DSV/wiki/List-of-options#character-specific-options) to use them correctly.
  * Choosing `disable` will turn off this mod's function entirely for the NPC. They will be in their vanilla style and default outfit all year-round. This option allows you to use other NPC mods (for example, if you prefer another mod for one character) without conflicts.

### NPC-specific options
* All NPC-specific options will start with a default value selected in the **config.json**. For example, when there is a choice between two different-colored outfits, one color (usually the first alphabetically) will be the starting default. All of these options work fine without review, if you prefer to just load the mod without spending much time setting options.