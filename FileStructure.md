[Page recovered from here](https://web.archive.org/web/20200918203539/https://github.com/cyberwarriorx/pcrown/wiki/FileStructure)

# Filetypes

| Filename     | Description                                                                                                                             |
|--------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| 0*.EVN       | EVN Format                                                                                                                              |
| *.CHR        | Sprite texture data. Goes with *.PAK of the same base name. CHR Format                                                                  |
| *.PAK        | Sprite Pack. [PAK Format]                                                                                                                           (https://web.archive.org/web/20200918203537/https://github.com/cyberwarriorx/pcrown/wiki/PAKFormat)|
| *.PCM        | A symlink to a cd audio track. The LBA in the cd's file table for the file must match the actual location on the disc or it won't play. |
| *.PRG        | Program binary(SH2). Most of them handle some NPC behavior or enemy AI.                                                                 |
| *.CHB        | 8x8 4/8 BPP Tile data. Used for VDP2 backgrounds.                                                                                       |
| *.MCB        | Tile Map data for above files. [MCB Format](https://web.archive.org/web/20200918203537/https://github.com/cyberwarriorx/pcrown/wiki/MCBFormat)                                                                                               |
| *.SND        | TON banks. Basically audio for Sound effects, music, etc.                                                                               |
| *.MPB        | More tile map data. 2 bytes map data per tile?                                                                                          |
| *.CLB        | Color Palette. Each entry is 2 bytes, rgb 555, highest bit is unused.                                                                   |

# Special files

| Filename     | Description                                                                                                                             |
|--------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| 0.BIN        | Main Program. Pretty much anything related to the main part of the game including game events, text rendering, etc. is handled here.    |
| KANJI.BIN    | Main font for dialogue, etc. 12x12 tiles. See https://github.com/eadmaster/pcrown/issues/3                                                                                                |
| OPENING0.EVN | Opening events before starting the game. EVN Format                                                                                     |
| COCKPIT.CHB | Save Menu Tile data See https://github.com/eadmaster/pcrown/issues/90
|                                                                                    |
| OP_EDOW.EVN  | Edward's opening. EVN Format                                                                                                            |
| OP_GRAD0.EVN | Gradriel's opening. EVN Format                                                                                                          |
| OP_HIND.EVN  |                                                                                                                                         |
| OP_PORT.EVN  | Portgus's opening. EVN Format                                                                                                           |
| OP_PURO.EVN  | Proserpina's opening. EVN Format                                                                                                        |
| SDDRVS.TSK   | Sound Driver(68K code)                                                                                                                  |
| SELECT.EVN   | Book Selection area when you start a game. EVN Format                                                                                   |
| SOUNDDAT.BIN | More sound data. Sound DSP Program, sound sequence data for a few sequenced songs and sequence data for sound effects.                  |


Event files