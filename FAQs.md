
# FAQs

## use a VWF (Variable Width Font)?

There is [some code here](https://github.com/eadmaster/pcrown/blob/master/src/satcode/patch.s), but needs time to be integrated and tested, not top priority atm.

## PSP port?

not top priority atm.

## Found a bug?

Please report game-breaking bugs (like soft-locks) while providing a savegame and instructions to reproduce.
Most bugs related to text dialogs were already reported and are known.

## When next release? 

Upcoming releases timing depends on my free time and incoming code contributions, so don't expect any regular release schedule.

## When v1.0?

There is no guarantee this will be finished by me. Even if i discontinue working on this for a long time, being a GPL-licensed project, anyone is free to pick up from were i left and make their own improvements, no need to ask for permission.

## I want to help, but i have no coding and hacking skills

Ask some of your friends with these skills to take a look at the [open issues](https://github.com/eadmaster/pcrown/issues) and reach me back if they can help.

Since this is a long of game, playtesting can also be useful. Take the savegame in the [extras section](https://github.com/eadmaster/pcrown/wiki/Extras#savegames) and play some of the late scenarios still untested (from the 3rd book onward). Report game-breaking bugs if you find it.

## Who is the translator of the script?

Current script is still based on the old 2014 SamIAm translation. Some missing lines were contributed by [MiYakuGaming](https://github.com/MiYakuGaming/). More changes were done by me for the sake of consistency and readability.
If you want to point out translation errors or propose a new script feel free to [contact me](https://github.com/eadmaster/pcrown#contributions).


## How do i convert the patched iso back to bin format?

use CDMage:
 - [all tracks merged into a single bin](https://github.com/libretro/FBNeo/tree/master/src/burner/libretro#how-do-i-launch-a-neogeo-cd-game-)
 - convert only the 1st track via the ["Extract Tracks..." menu](https://segaxtreme.net/threads/converting-isos.1010/#post-7145). Then rename the `.tao` output file to `.bin`.


