# Compatibility and Troubleshooting

## Supported environment

| Item | Support |
|---|---|
| Minimum game version | Minecraft Bedrock Edition 1.26.30 |
| Standard graphics | Yes |
| Vibrant Visuals | Yes; behavior-only add-on with no custom rendering |
| Experiments | None required |
| Resource pack | Not required |
| Single-player | Yes |
| Local multiplayer | Yes |
| Realms | Supported when the Realm accepts the pack and Script API version |
| Dedicated Bedrock servers | Supported, including native operator and hosted-console configuration |
| Dimensions | Overworld, Nether, and End |
| Required companion add-ons | None |

The configuration belongs to the world and applies to all players. Both linked behavior-pack entries must remain active.

## All In One Tool

Recognized All In One Tool items act as pickaxes, axes, shovels, and hoes. Their durability and enchantments remain attached to the item.

AIOTs do not act as shears. Use shears for Leaves, Wool, Vines, Glow Lichen, Cobwebs, and hanging moss.

If All In One Tool is absent, the add-on continues to work with normal tools.

## Core Craft

Core Craft 1.2.1 compatibility recognizes:

- Ruby Ore and Deepslate Ruby Ore;
- Voidshard Ore;
- compatible Core Craft mud;
- recognized palm, end-spire, thin, hollow, and tagged tree blocks;
- compatible leaves and moss;
- tools that publish standard Bedrock pickaxe or axe tags.

Core Craft is not bundled. If it is absent, vanilla behavior is unaffected.

## Other third-party content

Non-vanilla ores with an `_ore` identifier can be recognized by the Ores category. Logs can be recognized by standard log tags or expected log/wood/stem/hyphae naming. Third-party tools need a recognized identifier or standard Bedrock tool tag.

Unknown content is ignored safely. Support is not guaranteed for every third-party block because custom identifiers, loot tables, components, tags, and tool rules are controlled by that add-on's creator.

## Troubleshooting by symptom

### The add-on does nothing

1. Confirm both Main Pack (1 of 2) and Required Block Settings (2 of 2) are active on the correct world.
2. Confirm both active entries show version 2.2.1.
3. Open the appropriate gear/settings menu and turn on at least one group.
4. Verify a visible `|` appears for that group.
5. Hold the correct tool.
6. Crouch before the first block breaks and remain crouched.
7. Try a small vanilla test cluster in a new world.

### Minecraft shows two similarly named entries

This is expected and required. One `.mcaddon` installs a Main Pack containing the engine and a Required Block Settings companion containing the remaining toggles. Keep both active and use both gear buttons. Do not delete the companion as a duplicate.

### Only the first block breaks

- The next block must touch using the applicable rule.
- Ores, logs, and individual materials allow face, edge, or corner contact.
- Leaves allow face contact only.
- Individual materials require the exact same block type even when several related types share a setting.
- Ores must belong to the same normalized ore family.
- The held tool and crouch state must remain unchanged.

### Leaves do not work

- Enable **Leaves**.
- Use shears to begin on leaves.
- Keep the player crouched.
- Confirm the leaves are the exact same type and touch face-to-face.
- AIOTs are not shears.

### The tree trunk works but leaves remain

Enable both **Tree Logs** and **Leaves**. The log setting alone removes only eligible trunk blocks. A disconnected or different leaf type is intentionally excluded.

### Side branches or stripped logs remain

Side branches must touch by a face, edge, or corner. Enable **Combine Stripped + Normal Logs** when one tree mixes those variants. Different species and disconnected logs remain separate.

### A material in a combined setting does not spread into another material

This is intentional. Ice and blue ice, packed mud and mud bricks, copper oxidation states, and similar related blocks share convenient enable switches but remain exact-type connected networks.

### Gravel, sand, or concrete powder misses blocks

Remain crouched while blocks settle. The live tracker follows exact-type blocks in their original columns and briefly retries. Blocks that move elsewhere, transform, or exceed the 512-block operation limit can be left behind.

### Suspicious sand or gravel lost an archaeology item

Vein mining is not brushing. Hidden archaeology contents are not protected. Restore from a backup if available, and leave **Suspicious Sand + Gravel** disabled until archaeology blocks have been brushed normally.

### The tool breaks too quickly

One durability opportunity per additional block is expected. Unbreaking is rolled separately. Enable **Protect Tools at 3%** to preserve a reserve, or use a more durable tool. Minecraft still applies the first block's normal durability.

### Fortune or Silk Touch appears wrong

Confirm the enchantment is on the exact tool that remained in the main hand. Minecraft evaluates each additional block's loot table. Some blocks do not have a Fortune or Silk Touch result, and suspicious blocks do not preserve hidden archaeology loot with Silk Touch.

### No additional drops appear

- Confirm the world is in Survival or Adventure as appropriate.
- Check the `doTileDrops` game rule.
- Confirm the held tool satisfies the block's normal loot condition.
- Look at the first broken block, where additional drops gather.

### Import says invalid ZIP or invalid pack

1. Ensure the file ends in `.mcaddon`, not `.zip` or `.mcaddon.zip`.
2. Do not extract, rename to ZIP, or recompress it.
3. Download again from the official page.
4. Close Minecraft fully and restart it.
5. Remove an incomplete installed copy under **Settings → Storage → Behavior Packs**.
6. Import the untouched download again.

### Minecraft shows an older add-on version

1. Back up important worlds.
2. Remove the installed copy under **Settings → Storage → Behavior Packs**.
3. Restart Minecraft.
4. Import the 2.2.1 file.
5. Edit the world, reactivate the pack if needed, and recheck all settings.

Removing the installed cache does not remove the original download, but it can affect worlds relying on that installed copy until the new version is imported.

### A Realm or server does not run the add-on

- Verify the behavior pack is attached to the uploaded world.
- Verify the host supports Minecraft Bedrock 1.26.30 and the required stable Script API module.
- Re-upload a tested copy of the world if the active pack was not transferred.
- Confirm server policy permits script behavior packs.

### A hosted server cannot access the gear icons

Use the native server administration included in version 2.2.1. Run `scriptevent andy_vmtc:help` in the hosting panel or server console. An in-game operator can run `/scriptevent andy_vmtc:config` to open the paged menu. See [[Dedicated Server Configuration|Dedicated-Server-Configuration]].

## Reporting a useful bug

Include:

- Minecraft Bedrock version;
- add-on version;
- platform and whether it is local, Realm, or server play;
- exact enabled switches;
- block name or identifier;
- held tool, durability, and enchantments;
- Survival/Creative mode;
- shape and approximate size of the connected group;
- whether it reproduces in a new world with only this add-on enabled.

Support: [AndyTheMakerMC.xyz](https://andythemakermc.xyz/)
