# Dedicated Server Configuration

Version 2.2.1 includes native configuration for hosted Minecraft Bedrock Dedicated Servers and fixes the operator-menu binding issue present in 2.2.0. Administrators no longer need filesystem access, a locally configured world export, or a hosting panel that exposes behavior-pack gear icons.

The same 72 settings are available in two administration paths:

- a paged in-game menu for server operators;
- commands entered directly in the dedicated-server console or hosting-panel console.

Both paths save one persistent configuration in the world. The effective settings apply to every player.

## Requirements

- Minecraft Bedrock Edition 1.26.30 or newer;
- both linked behavior-pack entries active in the world;
- Script API behavior packs permitted by the host;
- operator permission for in-game configuration, or access to the dedicated-server console.

No experimental gameplay toggle, resource pack, custom item, or companion add-on is required.

## In-game operator menu

An operator joins the server and enters:

```text
/scriptevent andy_vmtc:config
```

The menu shows six manageable pages instead of placing all 72 switches in one form:

1. Categories, Trees & Safety
2. Earth, Sand & Stone Variants
3. Natural Terrain & Growth
4. Dimension & Masonry Blocks
5. Building & Storage Blocks
6. Special, Shears & Hoe Blocks

Each page reports how many settings are enabled. Open a page, change its toggles, and select **Save Server Settings**. Changes are world-wide and take effect for new mining operations immediately.

The root menu also includes **Disable All Server Settings** and **Reset to Gear-Icon Settings**. Both require a confirmation.

Players without operator permission cannot open the menu or change settings. Command blocks, NPCs, and non-player entities are also rejected.

## Dedicated-server console commands

Commands entered in the server console do not begin with `/`. Hosting panels may label this field **Console**, **Command**, or **Live Console**.

### Show help

```text
scriptevent andy_vmtc:help
```

### Check the active configuration source

```text
scriptevent andy_vmtc:status
```

The response says whether the world is using the persistent server override or the behavior-pack configuration already stored in the world, and reports the enabled count.

### Enable or disable one setting

```text
scriptevent andy_vmtc:set mud on
scriptevent andy_vmtc:set mud off
scriptevent andy_vmtc:set tree_logs on
scriptevent andy_vmtc:set protect_tools on
```

Values accept `on` or `off`. The canonical setting names use lowercase words separated by underscores.

### Read one setting

```text
scriptevent andy_vmtc:get mud
scriptevent andy_vmtc:get ice
```

### List settings

List all settings, grouped into readable console lines:

```text
scriptevent andy_vmtc:list
```

List one group:

```text
scriptevent andy_vmtc:list core
scriptevent andy_vmtc:list earth
scriptevent andy_vmtc:list natural
scriptevent andy_vmtc:list worlds
scriptevent andy_vmtc:list building
scriptevent andy_vmtc:list special
```

### Disable everything

```text
scriptevent andy_vmtc:disable_all
```

This creates or updates the persistent server configuration with all 72 settings off. It does not deactivate either behavior pack and does not delete the saved configuration.

### Remove the server override

```text
scriptevent andy_vmtc:reset
```

Reset deletes the persistent server override and restores the behavior-pack configuration already stored in the world. On a new hosted-server installation, that stored configuration will normally have all 72 options off. If the world was configured locally before upload, reset restores those previously saved selections. Hosted-server administrators do not need gear-icon access to use reset.

## First-save behavior and migration

Until an administrator saves a server change, version 2.2.1 reads the behavior-pack configuration already stored in the world. A new hosted-server installation normally begins with every option off. A world configured locally before upload retains its saved selections.

On the first menu save or `andy_vmtc:set` command, the add-on:

1. reads all 72 behavior-pack choices already stored in the world;
2. copies them into the persistent server configuration;
3. applies the administrator's requested change;
4. stores the complete result in the world.

This prevents the first server command from unexpectedly disabling existing selections in an uploaded, preconfigured world. After that first save, the persistent server override remains authoritative until `andy_vmtc:reset` is used.

## Setting names

The names printed by `andy_vmtc:list` are the authoritative command names. Examples include:

- `ores`, `tree_logs`, `leaves`;
- `combine_stripped_logs`, `protect_tools`;
- `mud`, `clay`, `sand`, `gravel`, `ice`;
- `concrete`, `concrete_powder`, `copper_blocks`;
- `stone_bricks`, `deepslate_bricks_tiles`, `packed_mud`;
- `wool`, `vines`, `glow_lichen`, `cobwebs`.

Spaces and hyphens are accepted for many names, but the underscore form shown by `list` is recommended for scripts and hosting panels.

## Backups and portability

The server configuration is a world dynamic property. It persists across normal server restarts and travels with a complete world backup or migration. Back up the world before enabling broad terrain or building groups.

Deleting and reinstalling the add-on does not guarantee removal of world-stored configuration. Use `scriptevent andy_vmtc:reset` before removing the pack if you want the override cleared cleanly.

## Troubleshooting

### The console says the command is unknown

- Confirm the Main Pack is active; it contains the script engine.
- Confirm the server loaded the Script API dependency without pack errors.
- Enter `scriptevent`, not `/scriptevent`, in a dedicated-server console.
- In player chat, include the leading `/`.

### A player is denied

The player must be a server operator. Grant operator permission using the host's normal player-management tools, reconnect if the host requires it, and try `/scriptevent andy_vmtc:config` again.

### The menu will not open

Close chat and other screens, then retry. If the client cannot display forms, configure the same settings through the server console.

### Gear changes appear to do nothing

Run `scriptevent andy_vmtc:status`. If it reports **persistent server configuration**, the saved server override is authoritative. Run `scriptevent andy_vmtc:reset` only if you intend to delete that override and restore the behavior-pack configuration already stored in the world.

### Settings disappear after a host transfer

Confirm the provider transferred the complete world database, not only the behavior-pack folders. The configuration lives with the world data.

## Security model

Configuration events are accepted only from the dedicated-server console or an in-game operator. Ordinary players, command blocks, NPCs, and other entities cannot modify the saved configuration. The server configuration controls only this add-on's existing switches; it does not grant player permissions or execute arbitrary commands.
