# BotW 1.9.0 — Dynamic Resolution up to 1080p

An experimental dynamic 1080p resolution cheat for The Legend of Zelda: Breath of the Wild 1.9.0 on Nintendo Switch. It aims to raise the docked base rendering resolution from 1600 × 900 to 1920 × 1080 while preserving the game's dynamic resolution system.

**Observed:** Game Resolutions showed the resolution dropping to approximately 1020p in demanding scenes. This is an initial observation on one console, not a complete validation of resolution, stability, or compatibility in every scenario. The tool shows different render targets that need to be interpreted.

## Compatibility

- Title ID: `01007EF00011E000`
- Version: `1.9.0` (v1114112)
- Build ID: `CD57B23FA4BBAD65803D9788C01821EE`
- Reported test: Nintendo Switch in docked mode. Other versions and handheld mode have not been validated.

## Installation and use

1. Copy the `atmosphere/` folder from this repository to the root of your SD card and merge it with the existing folder. The file should be at `atmosphere/contents/01007EF00011E000/cheats/CD57B23FA4BBAD65.txt`.
2. Open the game in docked mode and use EdiZon or another cheat manager to enable **EXPERIMENTAL Docked 1080p dynamic**. Leave the 900p option disabled.
3. Close the game from the HOME menu and reopen it. Your cheat manager must save cheat states between launches so that the option can be applied during initialization.
4. To compare with the original, disable the 1080p cheat, enable **Docked 900p dynamic - original code**, and restart the game. Never enable both options at the same time: they write to the same address.

The patch changes an instruction used during video configuration, so switching options while the game is running may not update the resolution immediately. The 900p option restores the original instruction; you can also disable or remove the cheats and restart.

## Checking the result

With SaltyNX running, open **Status Monitor → Other → Game Resolutions** and compare the Depth and Viewport values in the same scene with the same settings. The menu displays candidates, including buffers used by other rendering stages; a single 1920 × 1080 value does not prove the internal rendering resolution. Also watch for changes in demanding scenes.

If you encounter visual artifacts, instability, or a black screen, disable the experimental cheat, return to the original configuration, and restart the game.

## How it works

In the indicated build's `main` executable, at `main + 0x12660C8`, the ARM64 instruction `F2E89908` loads the upper half of the floating-point value 1600.0; the cheat replaces it with `F2E89E08`, corresponding to 1920.0. The value is used when setting the docked base width. The dynamic resolution routine is not directly modified. The original instruction was checked against the identified executable, but the full behavior and buffer usage have not been exhaustively validated.

These are memory patch codes, not the game's source code. This repository does not include the executable, game files, keys, or saves.

## References

- [Independent analysis of the version 1.9.0 dynamic resolution routine](https://git.dukantic.fr/dukantic/nxnative_patch/src/commit/6b0cffbb5e5c5f1b9e78937b2287f3a2273e1aae/dm/games/01007EF00011E000/README.md)
- [Status Monitor: Game Resolutions documentation](https://github.com/masagrator/Status-Monitor-Overlay/blob/master/docs/modes.md)

An unofficial project, not affiliated with Nintendo.
