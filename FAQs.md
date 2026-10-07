
## Which patch build should I pick?  🤷‍♂️

| Name | Featuring | Reccomended for... | Preview |
|------|----------|---------------------|---------|
| **Normal/base/vanilla/stock** | Extended items descriptions and basic QoL enhancements | First time players. 4:3 CRT players. | [Main readme](https://github.com/eadmaster/pcrown/blob/master/readme.md#preview) |
| **EX** | Same as the Normal version + increased resolution, transparency and other enhancements. [Minor gfx glitches](https://github.com/eadmaster/pcrown/issues?q=state%3Aopen%20label%3AEX-only) due to the resolution hack.  | Players who want the best possible experience, regardless of faithfulness to the original material. | [issue](https://github.com/eadmaster/pcrown/issues/18) |
| **LT/Lite** | Literal items descriptions, no QoL additions. Most of the [Engrish](https://github.com/eadmaster/pcrown/issues/94) kept unchanged. [RetroAchievements support](#retroachievements-support-). | Experienced players who enjoy figuring things out on their own without hand-holding. | [issue](https://github.com/eadmaster/pcrown/issues/100) |

> [!NOTE]
> All versions share the same exact font and script.


## Is it compatible with ...?  🕹

- **Emulators:**
	- fully tested on **Mednafen** v1.32.1 + [Mednaffe frontend](https://github.com/AmatCoder/mednaffe) ✅ 
		- partially tested on **Retroarch + [Bettle Saturn core](https://docs.libretro.com/library/beetle_saturn/)**, no issues found ✅ 
		- partially tested on **[BizHawk](https://tasvideos.org/Bizhawk)**, no issues found ✅ 
	- partially tested on **Yaba Sanshiro** v2.12.0, shows minor gfx glitches. Savestates are buggy. ⚠️


- **Real hardware:**
	- fully tested on **Terraonion MODE** ✅ 
	- may require a [custom config to work on **Saroo**](https://github.com/tpunix/SAROO/issues/273) ⚠️

> [!NOTE]
> Compatibility is the same for all builds (vanilla, EX, etc.).

> [!TIP]
> See [this wiki page for more alternatives](https://emulation.gametechwiki.com/index.php/Sega_Saturn_emulators).


## Why there is no music in game? 🔇

 - Don't load the patched bin file directly, use [this cue file](https://raw.githubusercontent.com/eadmaster/pcrown/refs/heads/master/src/buildcd/Princess%20Crown%20(Japan)%20(1M)%20(English).cue) (right click the link->save in the same folder with the other bin files).
 - Some Yabause builds have issues loading cue files, switch to a Mednafen-based emulator like Retroarch or [BizHawk](https://tasvideos.org/Bizhawk).


## I'm lost, I don't know how to proceed in the game  😵‍💫

Maybe you missed some required step. Check out [a game guide](https://github.com/eadmaster/pcrown/wiki/Extras#guides-and-faqs) or [video playthrough](https://www.youtube.com/playlist?list=PLegyQtkE9qr1JUoUwOWMnm09M_1U5lvnA).

[This one](https://gamefaqs.gamespot.com/saturn/574569-princess-crown/faqs/43259) is the most complete i know for the 1st scenario.


## I lost my game progress! 😱

Various possible reasons:

 - **Mednafen** saves by default have an hash of the CD data track in their filename (e.g. `Princess Crown (Japan) (1M) (English).6f4c17d6ed5d80bec7f55dcb742520be.bkr`). You may need to rename the old save to match the new hash after a patch update.
 - Loading an **old savestate** can also be a reason, since the default behaviour of most emulators is to restore the old save data along with the state, to avoid inconsistencies. In Retroarch this is controlled via [this setting](https://github.com/libretro/RetroArch/blob/936328e637c4abe275a6da6d50545f40a30f27d7/retroarch.cfg#L1000-L1002).

> [!TIP]
>  - Always do a **manual** backup of your latest save **after** each gaming session in a **separate** location (e.g. USB pendrive, cloud storage, etc.).
>  - Do not backup the save **while** the emulator is running. 
>  - Use the **last modification date** to identify the correct save file to backup.
>  - For some emulators like SSF and Yabause you may need to use [this tool](https://github.com/hitomi2500/ss-save-parser) to export the actual save.


## The game freezes at point X  🥶

- make sure you are running the [latest version](https://github.com/eadmaster/pcrown/releases) ([check on the title screen](https://github.com/eadmaster/pcrown/issues/96#issuecomment-2645979565)).

- if using an emulator, try restarting and proceed **without using any savestate**.

- if using cheats, try disabling all of them and restart the emulator.

- if everything fails, use the original Japanese version to pass that point, then save at the nearest Inn, and switch back to the English version.


## Found a bug? 🐛

Please report **game-breaking bugs** (like soft-locks) while providing a savegame and instructions to reproduce. Make sure the bug wasn't [reported already](https://github.com/eadmaster/pcrown/issues?q=is%3Aissue+label%3Abug) and you are using the latest release.

Obvious script errors/typos can also be fixed easily when reported.


## I want to help, but i have no coding and hacking skills  🤝

Ask some of your friends with these skills to take a look at the [open issues](https://github.com/eadmaster/pcrown/issues?q=is%3Aissue%20label%3A%22help%20wanted%22%20) and reach out if they can help.

Playtesting and reporting bugs can also be useful.


## Who is the translator of the script?  ✍️

Current script is based on the old 2014 SamIAm translation draft. Some missing lines were contributed by [MiYakuGaming](https://github.com/MiYakuGaming/). More changes were made by [eadmaster](https://github.com/eadmaster) and [Mentill](https://github.com/mentill) for the sake of consistency and readability.

> [!TIP]
> you can view the [current translated script here](https://github.com/eadmaster/pcrown/tree/master/script/eng/events). You can also use the Github builtin search engine to look for specific words or lines. e.g. ["Larva"](https://github.com/search?q=repo%3Aeadmaster%2Fpcrown+larva&type=code)


## Can I make a translation into another language/retranslate from scratch? 💬

Sure, you can fork the repository and start working on it already, but keep in mind:

 - Derivative works must be shared under the [same license](https://github.com/eadmaster/pcrown/blob/master/LICENSE) (share-alike), and follow its terms (give credits and provide the source code with all the changes). If you are new to the GPL, take some time to read [its FAQs](https://www.gnu.org/licenses/old-licenses/gpl-2.0-faq.html) and the [Free Software philosophy](https://www.gnu.org/philosophy/free-sw.html) it is based on.
 - I can provide some help kickstarting the project, but you are supposed to work independently after that.
 - Some [Latin letters with diacritics](https://en.wikipedia.org/wiki/Category:Latin_letters_with_diacritics) are [supported via an alternative font](https://github.com/eadmaster/pcrown/issues/114).

> [!TIP]
> - [Build instructions are here](https://github.com/eadmaster/pcrown/tree/master/src#how-to-build)
> - As an easier alternative, you can try [this overlay script for emulators](https://github.com/eadmaster/pcrown/issues/111).


## How do i convert the patched bin to another format?  🔄

use **[CDMage 1.02.1 (beta)](https://www.videohelp.com/software/CDMage)**:

 - [all tracks merged into a single bin](https://github.com/libretro/FBNeo/tree/master/src/burner/libretro#how-do-i-launch-a-neogeo-cd-game-)
 - Iso->Bin: convert only the 1st track via the ["Extract Tracks..." menu](https://segaxtreme.net/threads/converting-isos.1010/#post-7145). Then rename the `.tao` output file to `.bin`.
 - Bin->Iso: you can also use a [tool like this](https://www.ps2-home.com/forum/viewtopic.php?t=548).


## PSP port?

Released by [Pale Abyss on October 2, 2026](https://x.com/abyss/status/2105938487425867932).

Also check my [initial investigation here](https://github.com/eadmaster/pcrown/issues/92).


## Use a VWF (Variable Width Font)?  🔤

Not top priority, see the [related issue](https://github.com/eadmaster/pcrown/issues/99).


## RetroAchievements support? 🏆

Currently supported in the [v1.1 release](https://github.com/eadmaster/pcrown/releases/tag/v1.1b2), requires the [Satakore version](http://redump.org/disc/34212/) as the base image.

[RetroAchievements page](https://retroachievements.org/game/14543)
