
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

## I want to help, but i have 0 coding and hacking skills

Ask some of your friends with these skills to take a look at the [open issues](https://github.com/eadmaster/pcrown/issues) and reach me back if they can help.

## I want to make a translation for another language, or inject my own English script

General procedure:

1. fork this repository, and update its description
2. edit the txt files in the [events folder](https://github.com/eadmaster/pcrown/tree/master/script/eng/events), [items.txt](https://github.com/eadmaster/pcrown/blob/master/script/eng/items.txt) and [names.txt](https://github.com/eadmaster/pcrown/blob/master/script/eng/names.txt), preserving the Shift-JIS encoding and all the tags. 
   - option: if you want to translate from the original Japanese script, copy all the files from [here](https://github.com/eadmaster/pcrown/tree/master/script/jap) to [here](https://github.com/eadmaster/pcrown/tree/master/script/eng), before starting to replace any text
3. run [this script](https://github.com/eadmaster/pcrown/blob/master/src/buildcd/_build_patch.sh) to generate the patch, after [installing all the dependencies](https://github.com/eadmaster/pcrown/blob/master/src/buildcd/_install_prereq.sh) (req. some basic linux cmdline knowledge, i can help if in need)
3. share back your work with others under the GPL-2.0 license (no license change is allowed).

