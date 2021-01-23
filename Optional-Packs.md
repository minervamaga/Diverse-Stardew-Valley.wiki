Diverse Stardew Valley offers additional content and compatibility with various mods. This page details the options.

## Table of Contents
<details>
<summary><b><a href="https://github.com/minervamaga/Diverse-Stardew-Valley/wiki/Optional-Packs#add-on-packs">Add-On Packs</a></summary>
</details>

<details>
<summary><b><a href="https://github.com/minervamaga/Diverse-Stardew-Valley/wiki/Optional-Packs#compatibility-patches">Compatibility Patches</a></summary>

* Stardew Valley Expanded (Permanently Unavailable)
* [Make Gunther Real](#make-gunther-real)
* [Make Marlon Real](#make-marlon-real)
* [Romanceable Rasmodius](#romanceable-rasmodius)
* [Surfing Festival](#surfing-festival)
* [Shane’s New Job](#shane's-new-job)
* [No More War - Kent as Journalist](#no-more-war-kent-as-journalist)
* [Rival Events for Sam and Sebastian](#rival-events-for-sam-and-sebastian)
* [Museum Expansion](#museum-expansion)
* [Gunther to NPC](#gunther-to-npc) (Work-In-Progress)
* [Looking For Love](#looking-for-love) (Work-In-Progress)
* [Mister Ginger](#mister-ginger) (Work-In-Progress)
* [Ranch Expansion](#ranch-expansion) (Work-In-Progress)

</details>

## Add-On Packs
## Compatibility Patches
Compatibility patches offer support for mods that would otherwise conflict with DSV. These compatibility patches are only for the main mod; for information about compatibility patches for add-on packs, please see the add-on packs readme instead.

Here, we'll explain the changes made by each non-DSV mod, how the DSV compatibility patch adapts to fit, and which options to select in both DSV and the parent mod. Generally, any characters affected by a compatibility patch must be set to `"off"` in the main Diverse Stardew Valley’s **`config.json`** - if you encounter any issues, please check that your options are set correctly before submitting a bug report!

If you discover a mod which conflicts with Diverse Stardew Valley, feel free to let us know and we might be able to put together a patch for it!

***

### Stardew Valley Expanded
**Author:** FlashShifter & Poltergeister
<details>
<summary>Show details</summary>

**Stardew Valley Expanded** makes changes to four characters: Sandy, Marlon, Morris, and Gunther. SVE has a configuration option to disable SVE's portraits for Sandy if you would rather use DSV's modded or vanilla Sandy, but Marlon, Morris, and Gunther must be set to `"off"` in Diverse Stardew Valley’s configuration options.

SVE also makes changes to Linus’s schedule which interferes with Marigold, Linus’s service dog added in his modded option. To avoid this, set Linus to `"off"` or `"vanilla"`.

**Due to a conflict of values, we will not make a compatibility patch for SVE. Please do not ask.**

[Back to top](https://github.com/minervamaga/Diverse-Stardew-Valley/wiki/List-of-options/)

</details>

***

### [Make Gunther Real](https://www.nexusmods.com/stardewvalley/mods/7102)
Author: WerewolfMaster
<details>
<summary>Show details</summary>

**Make Gunther Real** turns Gunther into a full, marriageable NPC and expands on his character. DSV’s compatibility patch enables seasonal outfits for Make Gunther Real’s version of Gunther and adds a new portrait and sprite for his daughter Cecily; either modded or vanilla Gunther can be selected in the configuration options. 

Make Gunther Real is incompatible with Gunther to NPC and Museum Expansion, so the DSV patches for these three mods cannot be used together.

To use Make Gunther Real, set Gunther to "off" in Diverse Stardew Valley’s **`config.json`**. In Make Gunther Real’s **`config.json`**, set **`"Sprite"`** to **`"vanilla"`** and **`"Cecily Portrait Style"`** to **`"vanilla"`**.

Choices in "DSV for Make Gunther Real":

* **`GuntherVariant: "modded", "vanilla"`**

[Back to top](https://github.com/minervamaga/Diverse-Stardew-Valley/wiki/List-of-options/)

</details>

***

### [Make Marlon Real](https://www.nexusmods.com/stardewvalley/mods/7018)
Author: WerewolfMaster
<details>
<summary>Show details</summary>

**Make Marlon Real** turns Marlon into a full, marriageable NPC and expands on his character. DSV’s compatibility patch enables seasonal and optionally festival outfits for Make Marlon Real’s version of Marlon; either modded or vanilla Marlon can be selected in the configuration options. 

To use Make Marlon Real, set Marlon to "off" in Diverse Stardew Valley’s **`config.json`**.

Choices in "DSV for Make Marlon Real":
* **`"MarlonVariant": "modded", "vanilla"`**
* **`"FestivalOutfits": "true", "false"`**

[Back to top](https://github.com/minervamaga/Diverse-Stardew-Valley/wiki/List-of-options/)

</details>

***

### [Romanceable Rasmodius](https://www.nexusmods.com/stardewvalley/mods/3073)
Author: WerewolfMaster
<details>
<summary>Show details</summary>

**Romanceable Rasmodius** changes the Wizard into a marriage candidate and expands on his character. DSV’s compatibility patch enables seasonal outfits and optionally mystical spirit familiars for Romanceable Rasmodius’s version of the Wizard; either modded or vanilla Wizard can be selected in the configuration options. 

To use Romanceable Rasmodius, set Wizard to **`"off"`** in Diverse Stardew Valley’s **`config.json`**. In Romanceable Rasmodius’s **`config.json`**, set **`"Sprite"`** to **`"vanilla"`**, **`"Portrait"`** to **`"vanilla"`**, and **`"Portrait Mode"`** to **`"NineExpressions"`**.

Choices in "DSV for Romanceable Rasmodius":
* **`"WizardVariant": "modded", "vanilla"`**
* **`"WizardFamiliars": "hatjunimos", "shoulderjunimos", "spiritcreatures"`**

**Note:** To use multiple options, type the options you want separated by a comma - e.g. `"hatjunimos, shoulderjunimos"`. To use none, leave the space blank.

[Back to top](https://github.com/minervamaga/Diverse-Stardew-Valley/wiki/List-of-options/)

</details>

***

### [Surfing Festival](https://www.nexusmods.com/stardewvalley/mods/6688)
Author: spacechase0 & ParadigmNomad
<details>
<summary>Show details</summary>

**Surfing Festival** adds a new festival themed around surfing on Summer 5. Diverse Stardew Valley includes compatibility for it by default and doesn’t require a separate patch; if Surfing Festival is installed, DSV will automatically detect it and enable swimwear for NPCs at the festival.

[Back to top](https://github.com/minervamaga/Diverse-Stardew-Valley/wiki/List-of-options/)

</details>