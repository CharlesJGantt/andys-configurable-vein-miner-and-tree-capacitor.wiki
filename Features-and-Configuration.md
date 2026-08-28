# Features and Configuration

## Default behavior

Version 2.2.1 contains 72 settings: 3 mining categories, 2 behavior/safety controls, and 67 material groups. Every one defaults to off. Activating the pack without enabling a material changes nothing.

The settings are split across two linked entries because Bedrock limits one manifest to 50 elements. Main Pack (1 of 2) contains 49 elements; Required Block Settings (2 of 2) contains 30. Open the gear button on both entries to configure the complete list.

## Category settings

### Ores

Uses a pickaxe. Vanilla ores and recognized compatible custom ores connect through faces, edges, and corners. Stone/deepslate and lit/unlit forms of one ore family can join, but unrelated ores cannot.

### Tree Logs

Uses an axe. Connected logs, wood, stems, hyphae, and bamboo blocks are found through faces, edges, and corners so diagonal side branches can be included.

By default, the exact block type must match. Oak logs do not spread into spruce, stripped oak, or nearby disconnected trees.

### Leaves

Uses shears when a leaf block starts the operation. Leaves use exact block matching and face-only connections. Their bounded search prevents the operation from walking indefinitely through overlapping nearby canopies.

When Tree Logs and Leaves are both enabled, felling a tree also clears attached leaves inside the bounded canopy. Attached leaves do not consume extra axe durability.

## Behavior and safety settings

### Combine Stripped + Normal Logs

Off by default. When enabled, stripped and normal connected log forms in the same namespaced wood family can join the same operation. It does not join different wood species and does not allow disconnected trees to participate.

### Protect Tools at 3%

Off by default. When enabled, the additional wave stops before another durability-consuming block would take the held tool below its protected 3% reserve.

Minecraft handles the manually broken first block, so this option cannot protect against durability consumed by that first action.

## Exact-type rule

Most individual switches contain one or more related block types, but the connection itself remains exact runtime identifier. Examples:

- the Ice setting enables ice, packed ice, blue ice, and frosted ice, but blue ice does not spread into packed ice;
- Sandstone includes normal and red variants, but normal sandstone does not spread into red sandstone;
- Copper Blocks includes oxidation and wax states, but one state does not spread into a different state;
- Packed Mud and Mud Bricks share a setting, but remain separate connected targets.

This keeps a configured group convenient without allowing a wave to consume an entire mixed-identifier build. Some legacy Bedrock blocks store color or variant information as block states under one identifier; those states can connect because the runtime identifier is the same.

## Connection rules

| Target | Allowed connection | Matching rule |
|---|---|---|
| Ores | Faces, edges, and corners | Same normalized ore family |
| Individual material | Faces, edges, and corners | Exact block type |
| Logs | Faces, edges, and corners | Exact type, or same family when mixed-log option is on |
| Leaves started with shears | Faces only | Exact leaf type |
| Leaves attached to a felled tree | Faces only, bounded depth | Exact leaf type |

## Operation lifecycle

1. Minecraft breaks the first block normally.
2. The add-on confirms crouch state, held tool, pack setting, dimension, and source type.
3. It discovers connected candidates using the applicable rule.
4. Connected branches process as overlapping waves.
5. Each additional block is rechecked immediately before it is removed.
6. If the player releases crouch, changes tools, changes dimension, or loses the tool, the remaining operation stops.

## Limits and safety

- Maximum per operation: 512 additional blocks
- Global processing ceiling: 8 additional blocks per game tick
- First visible wave: normally 2–4 game ticks after the first block
- Per-branch weighted delay: 1–3 game ticks
- Gravity settling retries: brief and bounded

These limits reduce large same-tick bursts, but the add-on can still change many blocks. Back up important worlds and test broad terrain/building settings before using them in valued areas.

## World-wide settings

The effective configuration belongs to the world, not to an individual player. If Stone is enabled, any player in that world can trigger it while crouching with the correct pickaxe. Server and Realm owners should select settings appropriate for all members.

Local worlds and Realms use the two behavior-pack gear pages by default. A dedicated-server administrator can create a persistent world override through the operator menu or hosted console without gear-icon access. Once created, that override controls all 72 settings until an administrator resets it. Reset restores the behavior-pack configuration already stored in the world—normally all off for a new hosted installation, or the selections saved before a configured world was uploaded. See [[Dedicated Server Configuration|Dedicated-Server-Configuration]].

See [[Supported Blocks and Tools|Supported-Blocks-and-Tools]] for every group.
