# 🛠 This page is under construction. 🛠

Diverse Stardew Valley offers additional content and compatibility with various mods. This page details the options.

## Table of Contents
<details>
<summary><b><a href="https://github.com/minervamaga/Diverse-Stardew-Valley/wiki/Add-Ons-and-Compatibility#add-on-packs">Add-On Packs</a></summary>

* [Wedding Outfits](#wedding-outfits)
* [Abigail](#abigail)
  - Lavender's Plus-Size Vanilla Abigail
* [Caroline](#caroline)
  - Alkanthe's Modded Green Hair Caroline
  - Airyn's Vanilla Brown Hair Caroline
* [Elliott](#elliott)
  - Eemie's Front-facing Vanilla Elliott
  - Sabreene's Front-facing Vanilla Elliott
  - Lumen's Front-facing Vanilla Elliott
* [Evelyn](#evelyn)
  - Juelsy's Samoan Evelyn
* [George](#george)
  - Juelsy's Samoan George
* [Harvey](#harvey)
  - notsnufffie and Acerbicon's Alternate Non-Sikh Harvey
  - Medinaquirin and Pinzol's Harvey
* [Jas](#jas)
  - SarahSyna's Jas
* [Jodi](#jodi)
  - HopefulFox's Jodi
* [Leah](#leah)
  - Jo's Butch Native Leah
* [Marnie](#marnie)
  - SarahSyna's Latina Marnie
* [Maru](#maru)
  - Lavender's Maru with Natural Hair
  - Acerbicon's Maru
  - Rubyquester's Maru with Twists
* [Pam](#pam)
  - Siv's Younger Pam
* [Penny](#penny)
  - bitty-bee's Brunette Penny
* [Sam](#sam)
  - Ches's Vanilla Sam
  - Airyn's Punk Sam
  - Oenimo and Airyn's Modded Sam (Lighter)
  - Oenimo and Airyn's Modded Sam (Darker)
* [Sandy](#sandy)
  - Poltergeister's Front-facing Vanilla Sandy
* [Shane](#shane)
  - SarahSyna's Latino Shane
* [Willy](#willy)
  - Airyn's Long-haired Tongan Willy (Abled)
  - Airyn's Long-haired Tongan Willy (Disabled)

</details>

<details>
<summary><b><a href="https://github.com/minervamaga/Diverse-Stardew-Valley/wiki/Add-Ons-and-Compatibility#compatibility-patches">Compatibility Patches</a></summary>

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

<details>
<summary>Show list of compatibility patches</summary>

***

### Stardew Valley Expanded
Author: FlashShifter & Poltergeister
<details>
<summary>Show details</summary>

**Stardew Valley Expanded** makes changes to four characters: Sandy, Marlon, Morris, and Gunther. SVE has a configuration option to disable SVE's portraits for Sandy if you would rather use DSV's modded or vanilla Sandy, but Marlon, Morris, and Gunther must be set to `"off"` in Diverse Stardew Valley’s configuration options.

SVE also makes changes to Linus’s schedule which interferes with Marigold, Linus’s service dog added in his modded option. To avoid this, set Linus to `"off"` or `"vanilla"`.

**Due to a conflict of values, we will not make a compatibility patch for SVE. Please do not ask.**

[Back to top](#table-of-contents)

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

[Back to top](#table-of-contents)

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

[Back to top](#table-of-contents)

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

[Back to top](#table-of-contents)

</details>

***

### [Surfing Festival](https://www.nexusmods.com/stardewvalley/mods/6688)
Author: spacechase0 & ParadigmNomad
<details>
<summary>Show details</summary>

**Surfing Festival** adds a new festival themed around surfing on Summer 5. Diverse Stardew Valley includes compatibility for it by default and doesn’t require a separate patch; if Surfing Festival is installed, DSV will automatically detect it and enable swimwear for NPCs at the festival.

[Back to top](#table-of-contents)

</details>

***

### [Shane’s New Job](https://www.nexusmods.com/stardewvalley/mods/2894)
Author: Ranfuu
<details>
<summary>Show details</summary>

**Shane’s New Job** gives Shane a new job working at the Stardrop Saloon after JojaMart has been shut down, with custom sprites while at work. Diverse Stardew Valley will automatically detect if Shane’s New Job is installed and will patch the new custom sprites to reflect Shane’s vanilla or modded variant and his seasonal outfits.

[Back to top](#table-of-contents)

</details>

***

### [No More War - Kent as Journalist](https://www.nexusmods.com/stardewvalley/mods/4217)
Author: ShotFromGuns
<details>
<summary>Show details</summary>

**No More War - Kent as Journalist** changes dialogue so that the Ferngill Republic is not involved in the Gotoro Empire’s war and Kent is a war journalist covering the conflict instead of a soldier participating in it. If No More War is installed, DSV will automatically detect it and disable Kent’s military uniform Flower Dance outfit so that he will only wear his navy suit.

[Back to top](#table-of-contents)

</details>

***

### [Rival Events for Sam and Sebastian](https://www.nexusmods.com/stardewvalley/mods/4088?)
Author: Brinthehufflepuff
<details>
<summary>Show details</summary>

**Rival Events for Sam and Sebastian** adds new romantic heart events for Sam and Sebastian so that they become a couple over time. The DSV compatibility included in the mod is from an older version of DSV, so this compatibility patch is needed for the most recent version.

In Rival Events Sam/Seb’s **`config.json`**, set Sam and Sebastian to either **`"diverse"`** or **`"vanilla"`** (matching your DSV variant).

Choices in "DSV for Rival Events for Sam and Sebastian":
* **`"SamVariant": "moddeddarker", "moddedlighter", "vanilla", "off"`**
* **`"SebastianVariant": "moddedblack", "moddedpurple", "vanilla", "off"`**
* **`"SamBinder": "binder", "nobinder"`**
* **`"SamEyes": "default", "alternate"`**
* **`"SamExtras": "stubble", "beard", "piercings"`**
* **`"SebExtras": "glasses", "piercings"`**

**Note:** Match your configuration options to your Diverse Stardew Valley configuration options. To use multiple options, type the options you want separated by a comma - e.g. `"stubble, piercings"`. To use none, leave the space blank.

[Back to top](#table-of-contents)

</details>

***

### [Museum Expansion](https://www.nexusmods.com/stardewvalley/mods/6027)
Author: andril11
<details>
<summary>Show details</summary>

**Museum Expansion** turns Gunther into a full non-marriageable NPC as well as adding a new character, Gunther’s nephew Charlie. DSV’s compatibility patch enables seasonal outfits for Gunther; currently there is no matching version of Charlie, although this may be available in the future. Both modded and vanilla versions of Gunther are available.

Museum Expansion is incompatible with Gunther to NPC and Make Gunther Real and the DSV patches for these two mods cannot be used together.

To use Museum Expansion, set Gunther to **`"off"`** in Diverse Stardew Valley’s **`config.json`**.

Choices in "DSV for Museum Expansion":
* **`GuntherVariant: "modded", "vanilla"`**

[Back to top](#table-of-contents)

</details>

***

### [Gunther to NPC](https://www.nexusmods.com/stardewvalley/mods/6992) (Work-In-Progress)
Author: ChicoLopes
<details>
<summary>Show details</summary>

**Gunther to NPC** turns Gunther into a full, non-marriageable NPC and expands on his character. DSV’s compatibility patch enables seasonal outfits for Gunther to NPC’s version of Gunther; either modded or vanilla Gunther can be selected in the configuration options.

Gunther to NPC is incompatible with Make Gunther Real and Museum Expansion and the DSV patches for these two mods cannot be used together.

To use Gunther to NPC, set Gunther to **`"off"`** in Diverse Stardew Valley’s **`config.json`**.

Choices in "DSV for Gunther to NPC":
* **`GuntherVariant: "modded", "vanilla"`**

[Back to top](#table-of-contents)

</details>

***

### [Looking for Love](https://www.nexusmods.com/stardewvalley/mods/3054) (Work-In-Progress)
Author: Sivolobwho & Foggywizard
<details>
<summary>Show details</summary>

**Looking for Love** enables the player to romance many of the older Pelican Town residents: Clint, Gus, Lewis, Linus, Marnie, Pam, Sandy, Willy, or the Wizard. It expands on their characters by adding new heart events, portraits, and sprites; DSV’s compatibility patch allows seasonal outfits for both vanilla and DSV variants of the LFL-edited characters.

Looking for Love is incompatible with Romanceable Rasmodius; if you wish to use both, make sure the Wizard is set to **`off`** in both DSV and LFL.

[Back to top](#table-of-contents)

</details>

***

### [Mister Ginger](https://www.nexusmods.com/stardewvalley/mods/5295) (Work-In-Progress)
Author: Lemurkat
<details>
<summary>Show details</summary>

**Mister Ginger** adds a custom cat NPC called Mister Ginger as a pet for Jas and adds new heart events involving Jas, Shane, and Mister Ginger. One of these adds custom sprites for Shane; DSV’s compatibility patch ensures that these custom sprites accurately reflect Shane’s variant and seasonal clothing.

[Back to top](#table-of-contents)

</details>

***

### [Ranch Expansion](https://www.nexusmods.com/stardewvalley/mods/5070) (Work-In-Progress)
Author: Lemurkat
<details>
<summary>Show details</summary>

“Ranch Expansion” adds new story content for Jas and Marnie, including a number of new heart events and a potential romance between Marnie and Marlon. DSV’s compatibility patch enables seasonal outfits for both vanilla and modded Marlon’s new portraits and ensures that Jas’s custom sprites will match her DSV variant and outfits.

Ranch Expansion and DSV’s compatibility patch will automatically detect if Make Marlon Real is installed and disable all Marlon visual edits.

[Back to top](#table-of-contents)

</details>
</details>