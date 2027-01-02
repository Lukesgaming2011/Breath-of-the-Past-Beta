# Breath of the Past | Beta 1.0

**What if Breath of the Wild had been built for the original Nintendo DS?**

Breath of the Past is an unofficial fan demake project exploring what a native 3D open-world adventure can look like within the limits of the Nintendo DS and DS Lite.

[Watch the latest Beta 1.0 gameplay update on YouTube](https://youtube.com/shorts/Ws_CH_Cg6Kg)

## Beta 1.0 development checkpoint - January 1, 2027

The Beta 1.0 normal gameplay baseline, LL450, passed 26 focused emulator checks. The Great Plateau's four shrine trials, blessing choice, rooftop story and paraglider are the current development focus. The rest of the world remains unfinished.

| Latest candidate | Result |
|---|---|
| ROM size (private test build) | 288.49 MiB |
| Focused emulator checks | 26 passed |
| Peak triangle count in tested scenes | 2,036 / 2,048 |
| Peak submitted vertices | 4,038 / 6,144 |
| DS Lite timing diagnostic | Glider award reached; 32/32 final counters verified |
| Fourth-orb underflow intervals in separate hardware tests | 531 to 98 (82% fewer) |

[Full test results and current development notes](docs/TEST_STATUS.md)

## What you can do in Beta 1.0

These features describe the LL450 **Beta 1.0** gameplay baseline, not the separate diagnostic ROMs or newer experimental builds.

| System | Playable features |
|---|---|
| Exploration | Explore the Great Plateau in a native 3D world; run, sprint, jump, climb up/down/sideways, swim, wade through shallow water, re-grab tower handholds and paraglide after unlocking the sail. |
| Shield surfing | Equip a shield, hold **L**, jump with **X**, then press **A** in the air to start surfing; press **B** to dismount. |
| Combat | Equip weapons, shields and bows; swing melee weapons, use chained strikes, charged spin attacks and jump attacks, guard, dodge and counter after a well-timed dodge. Use **R + Y** to shoot a bow at a nearby enemy. Fight Bokoblins and avoid Guardian beams. |
| Survival | Gather food, eat meals to restore hearts, manage stamina and cold exposure, wear the Warm Doublet or eat spicy food before entering cold areas. |
| Day and time | Time-of-day clock in the map's detail view, time-dependent lighting and ambience. Rest in the Old Man's hut to recover hearts and stamina and start a new morning. |
| Cooking | Pick up **Spicy Peppers**, interact with the cooking pot at the Old Man's hut and make **Spicy Sautéed Peppers**. Eat immediately or keep the meal in the inventory. The meal provides **2 minutes 30 seconds** of cold resistance and restores up to 1½ hearts. |
| Interactions | Open treasure chests, collect loose equipment and food, talk with the Old Man, read his diary, rest at the hut, cut down a tree to make a bridge, examine terminals and interact with the Goddess Statue. |
| Sheikah Slate and towers | Obtain the Slate, activate the Great Plateau Tower, reveal map coverage, examine landmarks, place pins, zoom in/out and fast-travel to supported registered destinations. Beyond the Plateau, many markers and interiors are still unfinished. |
| Four starting shrine trials | Oman Au (Magnesis), Ja Baij (round/cube Remote Bombs), Owa Daim (Stasis), Keh Namut (Cryonis). Solve the puzzles, operate the entrance lifts, claim Spirit Orbs and earn a heart or stamina upgrade. |
| Story progression | Shrine of Resurrection opening, Great Plateau Tower reveal, Old Man encounters, Goddess Statue blessing, Temple of Time rooftop story and King Rhoam's paraglider award. |
| Inventory and settings | Equipment categories, food, key items, Adventure Log, quest tracking, HUD and camera options, free-camera/photo mode, manual/automatic saving and Continue with a compatible writable save setup. |

### Collectible items and equipment

The Beta 1.0 inventory catalog and pickup/reward logic includes the following items. Food and equipment may be found in specific regions, chests, shrines or camps; some rewards require progress first. This is the implemented catalog, not a claim that every individual acquisition route has been tested end-to-end on a physical DS.

| Category | Items |
|---|---|
| Weapons (15) | Tree Branch, Traveler's Claymore, Iron Sledgehammer, Traveler's Spear, Woodcutter's Axe, Traveler's Sword, Boko Club, Throwing Spear, Rusty Broadsword, Korok Leaf, Torch, Spiked Boko Club, Soldier's Broadsword, Boko Spear, Farmer's Pitchfork |
| Bows (3) | Traveler's Bow, Boko Bow, Spiked Boko Bow |
| Shields (4) | Traveler's Shield, Boko Shield, Spiked Boko Shield, Pot Lid |
| Clothing (4) | Old Shirt, Well-Worn Trousers, Hylian Trousers, Warm Doublet |
| Food and ingredients (7) | Apple, Hylian Shroom, Wildberry, Palm Fruit, Spicy Pepper, Spicy Sautéed Peppers, Seared Steak |
| Materials (1) | Amber |
| Key items and quest rewards (3) | Sheikah Slate, Spirit Orbs, Paraglider |

Master Sword, Hylian Shield, Hero of the Wild and Champion Tunic inventory art is present in development, but these are not confirmed obtainable through the normal LL450 beta route. Captured Memories are also still in private development testing.

For button combinations, see [Controls](docs/CONTROLS.md).

## Gameplay highlights

### Cinematic moments

Earlier in-engine captures from the opening and Great Plateau Tower sequence (pre-LL450 development builds).

| Link awakens | Receiving the Sheikah Slate |
| --- | --- |
| ![Close-up of Link awakening in the Shrine of Resurrection](highlights/17-earlier-link-awakening.png) | ![Link receiving the Sheikah Slate](highlights/18-earlier-sheikah-slate.png) |

![The Great Plateau overlook](highlights/13-earlier-great-plateau-overlook.png)

| The tower emerges | The tower revealed |
| --- | --- |
| ![Sheikah Tower rising from the ground](highlights/14-earlier-tower-emergence.png) | ![Sheikah Tower against the sky](highlights/15-earlier-tower-reveal.png) |

![Calamity Ganon at Hyrule Castle during the tower cutscene](highlights/16-earlier-calamity-ganon-cutscene.png)

### Latest LL450 gameplay

Captured in the Nintendo DS emulator at native screen resolution and enlarged 4× for clarity.

![Paragliding over the Temple of Time](highlights/01-LL450-paraglider-over-the-temple.png)

| Ja Baij altar | Keh Namut Cryonis gate |
|---|---|
| ![The blue altar inside Ja Baij Shrine](highlights/02-LL450-ja-baij-altar.png) | ![Cryonis raising the Keh Namut gate](highlights/03-LL450-cryonis-gate.png) |

![Approaching Ja Baij Shrine](highlights/04-LL450-ja-baij-approach.png)

### Explore the Great Plateau

| Climbing the tower | Exploring the overworld |
| --- | --- |
| ![Link climbing a tower with the stamina wheel](highlights/06-LL450-tower-climb.png) | ![Link running through the forest meadow](highlights/07-LL450-great-plateau.png) |

### Shrine puzzles and the Temple of Time

| Remote Bomb in Ja Baij | Goddess Statue blessing |
| --- | --- |
| ![Remote Bomb rune in Ja Baij Shrine](highlights/08-LL450-remote-bomb.png) | ![Goddess Statue inside the Temple of Time](highlights/09-LL450-goddess-statue.png) |

### The Great Plateau finale

| King Rhoam reveal | Receiving the paraglider |
| --- | --- |
| ![King Rhoam on the Temple of Time roof](highlights/10-LL450-rooftop-story.png) | ![Link receives the paraglider](highlights/11-LL450-paraglider-award.png) |

![Link gliding past the Temple of Time](highlights/12-LL450-flight.png)

## Test highlights

![LL450 emulator checks and separate DS Lite diagnostic results](highlights/05-beta-1.0-LL450-emulator-and-L06-hardware.png)

The DS Lite diagnostic is a separate test, not a complete normal-game hardware run.

## Explore the beta

- [What's new](RELEASE_NOTES.md)
- [Controls](docs/CONTROLS.md)
- [Testing results and exact candidate checksum](docs/TEST_STATUS.md)
- [Known issues and next steps](docs/KNOWN_ISSUES.md)
- [Installation and save safety for authorized testers](docs/INSTALLATION.md)
- [How to report a bug](docs/REPORTING.md)
- [Distribution review](docs/DISTRIBUTION_REVIEW.md)

## About this project

This is an independently developed, unofficial fan project, not affiliated with or endorsed by Nintendo. The Legend of Zelda and related names and characters belong to their respective rights holders. This repository documents the project, its gameplay features and testing progress. See the release notes and known issues for the current development scope.

Thanks for following along!
