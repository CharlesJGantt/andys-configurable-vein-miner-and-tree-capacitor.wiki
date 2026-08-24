# Supported Blocks and Tools

All groups are disabled by default. The player must hold the listed tool and crouch before the first block breaks.

## Category groups

| Setting | Included targets | Tool |
|---|---|---|
| Ores | Vanilla ores and recognized compatible custom ores | Pickaxe |
| Tree Logs | Logs, wood, stems, hyphae, bamboo blocks, and recognized custom tree blocks | Axe |
| Leaves | Leaves, Nether wart/warped wart foliage, shroomlights, and recognized custom leaves | Shears |

## Shovel groups

| Setting | Included blocks |
|---|---|
| Mud | Mud and recognized Core Craft mud |
| Clay | Clay |
| Coarse Dirt | Coarse dirt |
| Gravel | Gravel |
| Sand | Sand and red sand |
| Concrete Powder | All 16 colors |
| Soul Sand | Soul sand |
| Soul Soil | Soul soil |
| Dirt | Dirt |
| Grass Blocks | Grass blocks |
| Podzol | Podzol |
| Mycelium | Mycelium |
| Rooted Dirt | Rooted dirt |
| Snow + Powder Snow | Snow blocks, snow layers, powder snow |
| Dirt Paths | Current and legacy dirt/grass path identifiers |
| Farmland | Farmland |
| Suspicious Sand + Gravel | Suspicious sand and suspicious gravel |

### Archaeology warning

Suspicious blocks are deliberately separate from ordinary Sand and Gravel. Vein mining does not brush them. Hidden archaeology contents can be lost, and Silk Touch does not preserve an unbrushed suspicious block's hidden item. Leave this setting off near archaeology sites until valuable blocks have been brushed normally.

## Pickaxe groups

| Setting | Included blocks |
|---|---|
| Concrete | All 16 solid colors |
| Diorite | Diorite and polished diorite |
| Andesite | Andesite and polished andesite |
| Granite | Granite and polished granite |
| Tuff | Tuff, polished tuff, tuff bricks, chiseled tuff, chiseled tuff bricks |
| Basalt | Basalt and smooth basalt |
| Terracotta | Plain, colored, and glazed terracotta |
| Glowstone | Glowstone |
| Netherrack | Netherrack |
| Sulfur | Recognized vanilla-namespace sulfur blocks and variants |
| Dripstone Blocks | Dripstone blocks |
| Cinnabar | Recognized vanilla-namespace cinnabar blocks and variants |
| Corals | Living/dead coral blocks, corals, fans, and wall fans |
| Stone + Smooth Stone | Stone and smooth stone |
| Cobblestone | Cobblestone and mossy cobblestone |
| Deepslate | Deepslate, cobbled deepslate, polished deepslate |
| Calcite | Calcite |
| Blackstone | Blackstone, gilded blackstone, polished/chiseled/cracked/brick variants |
| End Stone | End stone |
| Sandstone | Normal and red sandstone, smooth, cut, and chiseled variants |
| Ice | Ice, packed ice, blue ice, frosted ice |
| Obsidian | Obsidian and crying obsidian |
| Magma Blocks | Magma blocks |
| Stone Bricks | Normal, mossy, cracked, and chiseled stone bricks |
| Deepslate Bricks + Tiles | Normal/cracked bricks and tiles, chiseled deepslate |
| Packed Mud + Mud Bricks | Packed mud and mud bricks |
| Bricks | Brick blocks |
| Nether Bricks | Normal, red, cracked, and chiseled Nether bricks |
| End Stone Bricks | End stone bricks |
| Resin Blocks + Bricks | Resin block, resin clump, resin bricks, chiseled resin bricks |
| Prismarine | Prismarine, prismarine bricks, dark prismarine |
| Quartz Blocks | Quartz blocks, smooth quartz, chiseled quartz, quartz bricks, quartz pillars |
| Purpur | Purpur blocks and pillars |
| Glass | Normal and stained glass |
| Glass Panes | Normal and stained glass panes |
| Copper Blocks | Copper, cut copper, and chiseled copper in normal/exposed/weathered/oxidized and waxed states |
| Amethyst Blocks | Amethyst blocks and budding amethyst |
| Bone Blocks | Bone blocks |
| Raw Metal Blocks | Raw iron, raw copper, raw gold blocks |
| Mineral Storage Blocks | Coal, iron, gold, lapis, redstone, diamond, emerald, netherite blocks |

## Hoe groups

| Setting | Included blocks |
|---|---|
| Sculk | Sculk blocks, veins, sensors, catalysts, and shriekers |
| Moss | Ground moss blocks and carpets |
| Sponges | Dry and wet sponges |
| Hay Bales | Hay bales |
| Dried Kelp Blocks | Dried kelp blocks |
| Nether Roots + Sprouts | Crimson roots, warped roots, Nether sprouts |

## Shears groups

| Setting | Included blocks |
|---|---|
| Leaves | Exact-type leaves and supported tree foliage |
| Moss | Hanging moss |
| Wool | All wool colors |
| Vines | Vines, weeping vines, twisting vines, and cave vines |
| Glow Lichen | Glow lichen |
| Cobwebs | Web/cobweb blocks |

All In One Tool items can fill pickaxe, axe, shovel, and hoe roles, but do not fill the shears role.

## Same setting does not mean mixed-block spread

The add-on connects exact runtime block identifiers for individual materials. Enabling a group makes every listed identifier eligible; it does not cause one listed identifier to cross into another. Copper oxidation identifiers, prismarine variants, stone bricks, and ice types therefore remain separate. Some legacy Bedrock variants, including blocks whose colors are stored only as block states, can connect across those states because their runtime identifier is the same.
