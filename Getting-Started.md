# Getting Started

## Before you install

Andy's Configurable Vein Miner and Tree Capacitor 2.2.1 requires Minecraft Bedrock Edition 1.26.30 or newer. It is a behavior-only pack:

- no resource pack is required;
- no experimental gameplay switch is required;
- no companion add-on is required;
- Standard graphics and Vibrant Visuals can both be used;
- every add-on setting starts off.

## Install on Windows, Android, or iOS

1. Download `Andys Configurable Vein Miner and Tree Capacitor 2.2.1.mcaddon` from the official CurseForge project or GitHub release.
2. Check that the filename ends in `.mcaddon`. A browser must not change it to `.zip` or `.mcaddon.zip`.
3. Do not extract or recompress the file.
4. Open the file with Minecraft.
5. Wait for Minecraft to report a successful import.
6. Create a world or select the edit button beside an existing world.
7. Open **Behavior Packs**.
8. Select **My Packs**.
9. Select **Andy's Configurable Vein Miner and Tree Capacitor** (Main Pack 1 of 2) and choose **Activate**.
10. Confirm **Andy's Configurable Vein Miner - Required Block Settings (2 of 2)** is also in the active list. The declared dependency should add it automatically; activate it manually if necessary.
11. Select the gear/settings button on both active entries.
12. Enable only the groups you want available in this world.
13. Start the world.

The world stores the pack and its chosen settings. In multiplayer, those world settings apply to every player. Hosted dedicated servers can instead use the operator menu or server-console commands described in [[Dedicated Server Configuration|Dedicated-Server-Configuration]].

### Why there are two entries

Bedrock accepts no more than 50 setting elements in one pack manifest. The add-on has 72 switches, so one `.mcaddon` installs two linked behavior packs. The main entry holds the mining engine; the Required Block Settings entry holds only the settings that do not fit on the main page. They are two parts of one add-on, and both must remain active.

| Entry | Settings location |
|---|---|
| Main Pack (1 of 2) | Categories, tree behavior, tool safety, original materials, Natural Stone & Terrain |
| Required Block Settings (2 of 2) | Building & Storage Blocks; Special, Shears & Hoe Blocks |

## Install for console play through a Realm

Xbox, PlayStation, and Nintendo Switch do not provide a general-purpose local `.mcaddon` file importer. A common route is:

1. Import the add-on on a supported Windows or mobile copy of Bedrock.
2. Activate and configure it on the world.
3. Upload or replace a Realm slot with that world.
4. Join the Realm from the console.

Realm and platform behavior can change. Keep a backup before replacing a Realm slot.

## Configure the first test

Use a new Creative test world before applying the release to an important Survival world.

1. Activate the behavior pack.
2. Open its settings.
3. Turn on **Stone + Smooth Stone** or **Ores**.
4. Leave every other switch off.
5. Enter the world and place a small connected cluster of the selected material.
6. Hold the correct pickaxe.
7. Crouch, break the first block, and stay crouched.

The connected blocks should process as a short visible wave and each additional block should play a break sound. In Creative, the add-on does not create Survival drops or consume durability.

## Everyday controls

There is no command or custom item required for normal mining. Version 2.2.1 includes operator-only administration commands for dedicated servers.

- **Start:** crouch before breaking the first enabled block with the correct tool.
- **Continue:** remain crouched and keep the same tool in the main hand.
- **Stop:** release crouch, change the held item, leave the dimension, or let the tool break.
- **Configure locally or on a Realm:** edit the world, open its active behavior packs, select both gear/settings buttons, and change switches.
- **Configure a dedicated server:** run `/scriptevent andy_vmtc:config` as an operator or use the hosted server console.

A visible `|` means a switch is enabled. `O` means disabled.

## Update from an older version

1. Back up important worlds.
2. Exit the world and close Minecraft.
3. Open the newest official `.mcaddon`.
4. Allow Minecraft to update the existing pack.
5. Edit the world and confirm version **2.2.1** appears on the active behavior pack.
6. Recheck its settings. All newly added switches start off.
7. Test in a copy of the world before resuming normal play.

The pack uses the same identity across releases so it updates in place. If an older version stays cached, see [[Compatibility and Troubleshooting|Compatibility-and-Troubleshooting]].

## Backups and safe testing

Make a world backup before enabling large terrain or building-material groups. A connected operation can remove up to 512 additional blocks, and there is no automatic undo. Start with small test deposits, especially for gravity blocks, decorative builds, and archaeology sites.

Never test **Suspicious Sand + Gravel** on valuable archaeology content. Vein mining is not brushing and can destroy hidden archaeology items.
