# Durability, Drops, and Performance

## Durability

Minecraft breaks the first block and applies its normal durability behavior. For every additional durability-consuming block, the add-on applies exactly one tool-use opportunity.

- Unbreaking is evaluated independently for each additional block.
- A custom tool without durability does not receive durability damage.
- The operation stops if the held tool breaks.
- Changing the main-hand item stops the active operation.
- Attached leaves cleared by felling a tree do not consume extra axe durability.
- Starting directly on leaves with shears consumes normal per-block durability.

An unenchanted iron tool has 250 total uses. If every block costs durability, it can break 250 blocks total: the first manually broken block plus up to 249 additional blocks. Unbreaking can increase the number of blocks processed.

## Protect Tools at 3%

This optional switch is off by default. When enabled, the add-on stops before another additional block would cross the protected durability reserve.

It does not cancel or refund Minecraft's durability use on the first block. A nearly broken tool can still break from the manual action before the add-on takes control.

## Drops

Additional blocks use Minecraft's own block loot table with the player's current main-hand tool.

- Fortune and Silk Touch are evaluated by Minecraft.
- Tool-based loot requirements still apply.
- Supported custom loot tables can participate.
- Additional drops spawn at the location of the first broken block.
- Existing item entities are not repeatedly scanned or moved.
- Creative mode produces no Survival drops.
- The `doTileDrops` game rule is respected.

## Experience

Known vanilla ore and sculk experience rewards are generated for additional blocks when Silk Touch is not present. Random vanilla experience ranges are preserved where implemented.

## Sound and pacing

Every additional block receives one matching material break sound. Branches run as overlapping waves so a deposit does not disappear instantly.

- First visible wave: usually 2–4 game ticks after the first block
- Weighted branch pacing: 1–3 game ticks
- Branch handoff: one game tick
- Global ceiling: eight additional blocks in one game tick
- Operation limit: 512 additional blocks

Actual visual duration depends on the shape of the connected network. Wide deposits can process several branches at once; narrow chains travel one frontier at a time.

## Falling blocks

Gravel, sand, concrete powder, suspicious sand, and suspicious gravel can change position while support blocks disappear. The add-on:

1. records relevant columns;
2. resolves a task against the live block position;
3. checks newly settled exact-type neighbors;
4. briefly retries while falling blocks settle;
5. preserves the same durability, drop, sound, and pacing rules.

Blocks that fall into a different column, transform into another block type, move outside the tracked area, or remain unsettled past the retry limit may no longer be part of the original operation.

## Performance guidance

- Avoid enabling broad building groups on a world until they have been tested.
- Back up important worlds before clearing large connected terrain.
- The 512-block limit is per operation, not a promise that every block in a larger structure will be removed.
- Several players can start separate operations in multiplayer; server owners should choose enabled settings conservatively.
- Releasing crouch is the fastest way to stop your own active operation.
