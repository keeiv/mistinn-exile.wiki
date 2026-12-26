<sub>[中文](武器) · English</sub>

Seven weapon families in five materials, four named weapons and five special ones, and the flintlock, the pistol and the special arrows.

Each weapon has vanilla-style art and a held model, its own swing and hit sounds, and its own first- and third-person swing. How to swing and charge a heavy blow is under [Combat](Combat#swings).

## The seven branches

Seven branches (blade, greatsword, spear, dagger, hammer, scythe, longsword) in five materials (wood, stone, iron, diamond, netherite), so there is something to fight with from day one. The branch sets the swing, the footprint and the feel:

<img src="https://raw.githubusercontent.com/wiki/keeiv/mistinn-exile/images/weapon_families.png" alt="An iron weapon of each of the first six branches: top row left to right blade, greatsword, spear; bottom row dagger, hammer, scythe" width="400">

| Branch | Swing | Attacks per second | Reach | Footprint | Recipe (`X` material, `#` stick, `.` empty) |
| --- | --- | --- | --- | --- | --- |
| Blade | Diagonal slash, upper right to lower left | 1.6 | 3 | 1×3 | `..X` / `.X.` / `#..` |
| Greatsword | Raised over the shoulder, then brought down | 0.7 | 3.5 | 1×4 | `.XX` / `.XX` / `#..` |
| Spear | Draw back, then thrust | 1.1 | 4 | 1×4 | `..X` / `.#X` / `#..` |
| Dagger | Two crossing cuts in one swing | 2.6 | 2.6 | 1×2 | `X` / `#` |
| Hammer | Wound up at the side, then swept across; extra knockback | 0.8 | 3 | 2×3 | `XXX` / `X#X` / `.#.` |
| Scythe | Two-handed, reaped up from lower left to upper right | 1.0 | 3.8 | 2×4 | `XXX` / `..#` / `.#.` |
| Longsword | Three cuts on left-click; spirit moves on right-click, see [Longswords](Combat#longswords) | 1.4 | 3.5 | 1×4 | `..X` / `.XP` / `#P.` (`P` any planks, for the hilt); it comes bare, [make a scabbard for it](Combat#longswords) |

The material sets damage, durability and tier:

| Material | Tier | Durability | Blade | Greatsword | Spear | Dagger | Hammer | Scythe | Longsword |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Wood | N | 59 | 4 | 7 | 4.5 | 2.5 | 6 | 5.5 | 4 |
| Stone | N | 131 | 5 | 8 | 5.5 | 3.5 | 7 | 6.5 | 5 |
| Iron | I | 250 | 6 | 9 | 6.5 | 4.5 | 8 | 7.5 | 6 |
| Diamond | IV | 1561 | 7 | 11 | 8 | 5.25 | 9.5 | 9 | 7 |
| Netherite | V | 2031 | 8 | 13 | 9.5 | 6 | 11 | 10.5 | 8 |

Materials match vanilla tools (any planks, cobblestone-like stones, iron ingots, diamonds); netherite weapons are upgraded from diamond ones at a smithing table.

## Named weapons

The Anchor Blade, the Sunken Bell Greatsword, the Mistwalker Spear and the Salt Fang, one to a branch. Any hunter can forge them.

<img src="https://raw.githubusercontent.com/wiki/keeiv/mistinn-exile/images/anchor_blade.png" alt="The Anchor Blade" width="150"> <img src="https://raw.githubusercontent.com/wiki/keeiv/mistinn-exile/images/bell_greatsword.png" alt="The Drowned Toller Greatsword" width="150"> <img src="https://raw.githubusercontent.com/wiki/keeiv/mistinn-exile/images/mist_spear.png" alt="The Mistwalker Spear" width="150"> <img src="https://raw.githubusercontent.com/wiki/keeiv/mistinn-exile/images/salt_fang.png" alt="The Salt Fang" width="150">

| Weapon | Swing | Damage | Attacks per second | Reach |
| --- | --- | --- | --- | --- |
| Anchor Blade | Diagonal slash, upper right to lower left | 7 | 1.6 | 3 |
| Sunken Bell Greatsword | Raised over the shoulder, then brought down; tolls on hit | 12 | 0.7 | 3.5 |
| Mistwalker Spear | Draw back, then thrust | 8 | 1.1 | 4.5 |
| Salt Fang | Two crossing cuts in one swing | 5 | 2.6 | 2.6 |

Damage is the tooltip value (including the 1 point of a bare hand).

## Sharpness

An item has two bars: green for durability, yellow for sharpness, on red once there is none left.

Every melee weapon that wears has sharpness, under one set of rules for the mod's own, the named ones, and the game's swords, axes, spears, trident and mace. It has nothing to do with durability:

- **The most it can have** goes by durability, but far less steeply: wood 45, stone 70, iron 95, diamond 235, netherite 270.
- **Only a hit takes any**: 1 for a light hit; 2 for a heavy blow, however many it reaches; 1 for each stab of a dagger's flurry; a longsword's moves take as much as they do of its durability. Iron golems, shulkers, crystal drakes and lizards, the Crown Elder and gate sentries take twice that, unless the blade is dressed with a crystal whetstone. Misses and mining take none.
- **Damage** is untouched down to half, then falls away to 40% with none left, for light and heavy blows alike. You are told once as it drops below half, and once when it is gone.
- Skills that save durability, and Rust Anchor's wear, count for sharpness too; Unbreaking and Mending don't.
- **The whetstone** (two cobblestone or the like + flint, 12 uses): use it from the hand or the quick-use wheel, and your pack opens with the worn weapons lit and all else in shadow. Click one, and you sit down cross-legged, lay it over your lap and draw the stone along it three times; 2 seconds later it is fully sharp. It takes solid ground and two hands; a heavy hit, a shove, a roll or a blow of your own breaks it off.
- A blunt weapon used on a grindstone is sharp at once, and mending one at an anvil or a homestead bench sharpens it as well.

## Special weapons

The Gloamkeeper's Hook, the Mist-Lantern Staff, the Tide-Bell Maul, the Bell Clapper and the Rust Rim only answer a hunter who meets their requirements. Short of them, the weapon hits at half strength, swings slowly and gives no heavy blow; its tooltip lists the requirements, green when met and red when not.

| Weapon | Branch | Requires | Special heavy blow | Found |
| --- | --- | --- | --- | --- |
| Gloamkeeper's Hook | Scythe (8 damage) | The Gloamkeeper brought down, strength 3 | After the reap, the farthest foe it caught is hooked to your feet and its attack broken off | Dropped by the Gloamkeeper |
| Mist-Lantern Staff | Spear (6 damage) | Intellect 4 | The lantern bursts ahead: everything within 3.5 blocks is hurt and set alight, for (6 + intellect) × (1 + the charge) | `..L` / `.#.` / `#..` (L soul lantern) |
| Tide-Bell Maul | Hammer (13 damage) | Strength 5, constitution 3 | The bell tolls: everything within 4.5 blocks all around is thrown up | `IBI` / `.#.` / `.#.` (I iron block, B bell) |
| Bell Clapper | Hammer (11 damage) | The Drowned Toller brought down, strength 4 | Rung back: a full blow rings out all round and breaks off every windup within 6 blocks, struck or not | Dropped by the Drowned Toller |
| Rust Rim | Greatsword (12 damage) | The Wheelbound brought down, constitution 4 | Rolling on: a full blow rolls you on some six blocks, running over everything in the path (six tenths of the blow each) and throwing it aside; a wall stops you, dazed for two seconds | Dropped by the Wheelbound |

How the three keepers fight is under [Lamp keepers](Lamp-keepers).

## Flintlock and pistol

Taken from pirates: a captain always carries a pistol, a marksman now and then leaves a musket, and the captain's chest may hold one.

<img src="https://raw.githubusercontent.com/wiki/keeiv/mistinn-exile/images/flintlock.png" alt="The musket" width="200"> <img src="https://raw.githubusercontent.com/wiki/keeiv/mistinn-exile/images/flintlock_pistol.png" alt="The pistol" width="200">

- Hold use to raise and aim, let go to fire one paper cartridge.
- The musket reaches further and hits harder; the pistol comes up quicker.
- Paper, gunpowder and an iron nugget make three paper cartridges; they are taken from the hotbar, the offhand, or the pockets, rig and backpack.

Where the pirates are is under [Places](Places#pirates-of-the-fog-sea).

## Special arrows

<img src="https://raw.githubusercontent.com/wiki/keeiv/mistinn-exile/images/arrows.png" alt="The five special arrows, left to right blast, frost, shock, gilt and chime" width="200" align="right">

For bow or crossbow:

- **Blast arrow** (gunpowder, paper and four arrows make four): bursts where it strikes, hurting and throwing what is near, breaking no block.
- **Frost arrow** (two snowballs and four arrows): leaves its mark badly slowed and shivering for 4 seconds.
- **Shock arrow** (a copper ingot, redstone and four arrows): does 2 more and jolts the hand, so its weapon flies out and must be picked up; great foes like the keepers keep their grip.
- **Gilt arrow** (gilt dust and four arrows): what it strikes shines through the mist for thirty seconds and cannot be lost.
- **Chime arrow** (a rime bell shard, no longer to be found, and four arrows): rings where it lands, and what hunts by ear within 24 blocks and is not yet on you goes there instead: a way to draw things off.
- Power and Punch on the bow count for all five, and a dispenser shoots them with their effects.

<br clear="right">

About one skeleton in seven carries a blast, frost or shock arrow: its arrowhead wisps its colour as it draws (red-brown, ice blue, yellow), it looses slower and wider, and is rocked back a moment after; brought down, it may leave a few.

What an arrow does to a frozen target is under [Items](Items#working-against-each-other).
