# Beta 1.0 installation and saves

**The review bundle contains documentation only.** There is no approved public game download or build kit. These steps apply to a tester who already has an authorized copy and its matching checksum.

## Before launching

1. Use an isolated DS-mode profile or a spare test card and an existing homebrew loader. The targets are the original Nintendo DS and DS Lite. Compatibility depends on the loader, cartridge and storage. No specific hardware combination has passed release testing for this candidate.
2. Keep an independent backup of your normal saves, settings and previous game. Use an empty save directory where possible. Check both the card and the loader's save folder for filename collisions. Some loaders select a save by game identity, so a different filename alone may be insufficient.
3. Verify the SHA-256 of the authorized normal file against its matching manifest. On Windows, run `Get-FileHash -Algorithm SHA256 -LiteralPath .\LL450.nds` in PowerShell from its folder. A differing hash means the results in these notes do not apply.
4. If using a test card, copy the normal game to a fresh folder. Recheck the hash on the destination, safely eject the card, and launch the game in DS mode. A screen with a countdown and tones identifies the separate timing test. Do not use that program to play.
5. Check for **Beta 1.0** and **DS Build 209** on the upper screen. More than one build shares this title. Record the filename and hash. Choose **New Game** only on a disposable profile.

## Verify saving early

In a safe location, press **Start**, then **R** from Inventory to open System. Choose Save and follow the prompts. Wait for a successful write and verification. After leaving the menu, return to the title with **Start + Select** when free to move. Use **Continue** and verify the location and progress. Test a full restart after the loader has finished saving.

Autosave checks for changed progress about every 30 seconds. Movement, combat, climbing, menus, transitions and some rooms delay the write. Stop somewhere safe and release the controls. Do not depend on a save when the game or loader reports an error. If saving fails, leave existing files alone and report the loader, device and message. Never pull the card or cut power to test recovery.

Map zoom is remembered separately for the Plateau and world map. A compatible writable settings record can retain the last fully drawn zoom when returning to the title. An immediate shutdown can lose a selection.

## Rolling back

Close the test after saving is complete, then return to the previous game and its original profile. Keep any test saves separate. This beta does not require migration of a personal save.

[Controls](CONTROLS.md) · [Testing limits](TEST_STATUS.md) · [Report an issue](REPORTING.md)
