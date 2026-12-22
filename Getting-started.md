<sub>[中文](入門) · English</sub>

What to know before your first walk onto the fog shore: installing, the two editions, what to do when you wake, playing with friends, and the controls.

## Installing

The easiest way is the [Mistinn Launcher](https://github.com/keeiv/mistinn-launcher/releases). It downloads the game, Java, Fabric, Mistinn: Exile and a full set of performance mods, tunes the settings to your computer, and swaps in a newer release of the mod before each launch.

Sign in with a Microsoft account, or play with an offline account. A computer needs one Microsoft sign-in before it can add a new offline account.

To install it yourself you need Minecraft Java Edition 26.3, [Fabric Loader](https://fabricmc.net/use/) 0.20.1 or newer, [Fabric API](https://modrinth.com/mod/fabric-api) and Java 25:

1. Install Fabric Loader and make a 26.3 profile.
2. Put `mistinn-<version>.jar` and Fabric API in your `mods` folder.
3. Enter a survival world.

> [!NOTE]
> Only Minecraft 26.3 is supported. Creative mode keeps the vanilla inventory; the grid inventory is active in survival and adventure.

## Gilded and Frostsilver

> **Frostsilver (NeoForge) is no longer supported as of 22 December 2026.** 1.2.9 is its last version, and only Gilded is updated from here on. See [the announcement](https://hydrogen.shizune.life/news/frostsilver-retired.en); a Frostsilver world can be turned into a Gilded one with the [world converter](https://hydrogen.shizune.life/convert).

Mistinn comes as a pair of editions, like two versions of one game: the Fabric build is **Mistinn: Exile - Gilded**, the [NeoForge build](https://github.com/keeiv/mistinn-exile-neoforge) is **Mistinn: Exile - Frostsilver**. Both hold the same blocks, items and creatures, the same story and play; they differ only in what can be come by where.

- **Edition gear**: a Gilded hunter can forge the bell's and the anchor's gear (the Sunken Bell Greatsword, the Anchor Blade, the Bell Lure, the Shock Arrow), a Frostsilver hunter the tide's, the mist's and the frost's (the Tide-Bell Maul, the Mistwalker Spear, the Salt Fang, the Frost Arrow). This follows your own edition, not the world's; what is made works in anyone's hands, so hunters of the two trade what the other cannot make.
- **The land**: a world remembers the edition it was made in, and what is raised on it follows that edition. A Frostsilver world holds frostsilver bells in place of golden ones, twice the fog-bell stations out at sea, and half the lighthouses.
- **What the mist gives up**: what rises out of the shore's fog follows your own edition. Round a Frostsilver hunter there are more Mist Shades and fewer Lamp Thralls; Gilded stays as it was. Every kind still comes in both.
- **Each edition's own shore creature**: round a Gilded hunter, **Gilt Moths** come out of the fog drawn to carried light; round a Frostsilver hunter, **Rime Hermits** lie dug in under old bells. Moths leave **Gilt Dust** and hermits leave **Rime Bell Shards**; anyone can use either, but only the other edition's hunters can get them, so they are worth trading. Playing alone, a supply drop from the anchor station now and then holds one that a hunter of the other edition left there in trade. The two creatures are in the [Bestiary](Bestiary#the-fog-shore), and the arrows the two materials make are under [Weapons](Weapons#special-arrows).
- **Playing together**: the two connect to each other on the same version number, so a Gilded newer than 1.2.9 no longer plays with Frostsilver. Joining a world of the other edition says which it is first. The connection is the mod's own Mistinn Network Protocol: Fabric and NeoForge only carry the bytes, and who may come in and how the state is kept in step is the mod's decision; when the two sides' protocol, mod version or content do not match, the join screen says exactly what differs.
- **Saves**: a world does not open in the other edition as it is; turn it over with the [world converter](https://hydrogen.shizune.life/convert). The Mistinn Launcher has not offered Frostsilver since 0.4.3.

## The title screen

An original misty shore with a dead lighthouse: drifting fog, glinting water and a last ember in the lamp room.

The title menu's **World Map** is one cut through the world, scrolled top to bottom: the End, Rust Anchor Station on its sea and the water under it, the misty coast, the Nether. It opens on the station and sinks with the drop pod through the water to the coast while the way the story walks draws itself, stop by stop; a stop opens its chapter's story card and what the chapter asks. Far inland of the misty coast lies the Terra highland, which opens the Path of Longing's story cards once they have been seen. Chapters this computer has not reached yet stay in the fog, unless you choose to see everything.

The content level, the acoustics and the other options are in Mistinn Settings on the title screen; see [Settings](Settings).

## When you wake

<img src="https://raw.githubusercontent.com/wiki/keeiv/mistinn-exile/images/drop_station.png" alt="A drop station" width="400">

Rust Anchor Station drops its hunters into the forbidden zone from beyond the edge. Where you wake is a hunter drop station, long since wrecked or built by someone in the station's likeness; see [Places](Places#hunter-drop-stations).

- **The Hunter's Guide**: placed in your hotbar the first time you join; `B` opens it too. Fifty-seven pages on the world, the mission, the rules and what you hunt, with the stats, the skill tree, the recipes, supply, the bestiary and the achievements.
- **Salt**: the shore's currency. A hostile creature gives salt equal to its maximum health; others give a fifth (at least 1), and an elite that again for each of its affixes. Salt found in structures is worth 10 each when used. The salt you carry turns to residue when you die; see [Combat](Combat#death-and-the-end-of-the-mission).
- **Golden bells**: ring one and it is where you come back, and your body is restored; see [Combat](Combat#golden-bells).

## The map and the way home

The minimap is built in at the top right, north up, showing your heading, your bell and where you fell, pinned to the edge when off the map. `N` changes its zoom.

`M` opens the full map. The land you have seen is remembered on your computer for each world (kept in the config folder), with you, your homesteads, the tillers' settlements you have seen, the parts of Terra you have walked, open sky rifts and their scars, a standing bounty and a supply barrel marked; the wheel zooms about the pointer and a drag moves it.

Click a homestead on the map to go:

- From one homestead to another you arrive at once and free.
- From the wild you stand still for 8 seconds and spend a homeward chip; moving or being hurt breaks it.
- Not while down, helping someone up or dragging them, or within 10 seconds of being hurt; two minutes before the next journey.

How homesteads come about is under [Tillers and homesteads](Tillers-and-homesteads).

## Shaders

With Iris installed, the mod's blocks, boats and handheld lights are matched to the nearest vanilla ones in whatever shader pack you use: mist pine leaves, jade grass, jade ferns and mist reeds sway in the wind, the crystal glints, mist pine and vein stone take on the feel of wood and stone, the facilities of metal, no water shows inside a mist pine boat, and a facility lamp or crystal held in the hand casts light of a near colour.

In Ultra mode, on a graphics card with 6 GB or more, the Mistinn Launcher installs Iris with Complementary Reimagined.

- **Complementary** (Reimagined and Unbound): lattice crystal, crystal clusters and lit facilities (the hub, relay pylons, refinery, the workshop's light strips and so on) give off a soft glow, the crystal vein ore glows as ores do, and facilities gone dark stay plain metal.
- **[Meridian](https://github.com/keeiv/meridian-shaders)**: added by hand if you want it. It names most of the mod's blocks itself (leaves and grasses, crystals, lamps and lit facilities, salt and rust); what it does not name is matched as above.

All of this happens in memory as the pack loads; no file of the shader pack is changed, and anything the pack names itself keeps the pack's own settings.

## Playing with friends

### Opening a room and joining

1. The host enters a Story or Free exploration world, presses Esc, and chooses **World & Multiplayer → Open Room**.
2. An invite code starting with `MIST-` appears; **Copy Invite** puts it on the clipboard to send to friends.
3. Friends paste it into **Join a Friend** in the Mistinn Launcher and go straight into the room, or use **Multiplayer → Join with Invite** in game.

The host can close the room from the same screen, and the world stays on their computer.

- **No router setup**: the room is opened to the internet through the public relay of [e4mc](https://modrinth.com/mod/e4mc) (MIT licence), which the Mistinn Launcher installs. The relay is run by e4mc's author, and the game's connection passes through it.
- **Offline accounts can join**: only people with the invite get in. Each time the room opens it gets a new invite, and old ones stop working once it closes. A guest whose name is already in the room is turned away.
- **Same version**: everyone needs the same Mistinn version; the join screen says so when they differ.
- **Six at most**: a world takes six hunters at most; a seventh is turned away at the door with a message saying so.
- **Skins**: the launcher account's skin is shown to everyone in the room, and a signed-in Microsoft account's cape with it.

When the relay cannot be reached, the screen switches to a direct connection: enter an address your friends can reach (a public IP, hostname or virtual LAN address). For a public IPv4 connection, forward the TCP port (default `25565`) to the host computer and allow it through the firewall. See [Minecraft Java multiplayer help](https://help.minecraft.net/hc/en-us/articles/32899741198989).

### Playing together

- **One story for the team**: in story mode the objective is the team's. When any hunter completes one (the salt, a place reached, the radio mended, the delivery, a keeper down, the bell rung…), everyone moves on together and gets the same lines and cards: those near see the whole scene, those far off get the lines, and the full-screen card waits until they are out of a fight. A hunter who joins late or was away catches up the moment they arrive. Everyone keeps their own copy of the tags under the cairns.
- **Growing together**: major skills (the ones a rust god salt unlocks, such as the slide) belong to the whole team: when one hunter learns one, everyone has it, those who join later included. Minor skills and salt are still each hunter's own. Major skills already learned in an old world are handed to the others the next time they arrive.
- **No friendly fire**: the first time a world is loaded, friendly fire is turned off (old worlds too); the host can turn it back on with `/gamerule pvp true`.
- **Knowing who is who**: every hunter's name has a colour of its own (name tag, chat, player list), and the minimap marks the others in the same colour, pinned to its edge when they are far.
- **The team panel**: under the minimap, every other hunter. A square in their colour comes before their name, a health bar under it (blinking below a third), and to the right an arrow toward them, turned with your view, and how far. A teammate who is down shows in blinking red with the seconds they have before they bleed out; one in another world (the Nether, say) says so.
- **Marks for the team**: press `G` to mark what is under the crosshair, up to 160 blocks off. On a creature the mark rides on it and reads Enemy; on a thing on the ground, Item. The whole team sees it in your colour with how far it is and who made it, blinking on the minimap too, for twelve seconds; when it is out of view a small pointer round the crosshair shows which way. Three each at most.
- **Marker beacons**: a torch, an iron ingot and a stick in a column make two. Plant one to mark a place: everyone's minimap draws it, and looking its way shows its name and distance over it (within a thousand blocks). Name it at an anvil; it takes its planter's colour, and a dye right-clicked onto it changes the colour. A world keeps 64; past that the oldest goes.

Story worlds remember whether the keeper has fallen and the salt block has been turned in. Friends who join later can continue their own objectives when they reach those steps.

### Downed and rescued

While a teammate is still standing, a killing blow puts you down instead. Doubled over the wound you drop to your knees, then go over onto your back, a hand pressed to it, breathing hard, looking about for help and now and then raising an arm.

- While down you cannot move, fight or use anything, and creatures and keepers leave you be.
- Without help you bleed out in a minute, and every hit you take on the ground costs ten seconds of it (at most once a second).
- A teammate beside you **holds `F`** to bring you back where you lie: down on both knees at your side, both hands pressing on the wound, while you turn your head to them.
- Or **presses `H`** to drag you along (`H` again lets go): the one dragging bends into the pull with the left hand reached back, the one dragged lies head toward them holding on, heels trailing.
- Either takes ten seconds, and every part comes back to at least a quarter of its ceiling.
- Alone, with everyone down, at a finisher's last blow, in the void or with `/kill` you still die outright.
- Log out while down and you are still down when you come back.

The keys can be changed under Mistinn in the controls.

## Old worlds

- When an update changes how an old world plays, those who played it before read a line per change in the chat the next time they arrive, once; the last line says to press `T` and scroll up to read them all.
- Existing Bell Salve stacks turn into the same amount of raw gold when the save is loaded.

## Languages

Taiwanese Traditional Chinese, British English and Japanese, each written and polished line by line; American English, Simplified Chinese and Hong Kong Traditional Chinese are derived from them and checked over.

## Controls

### In the world

| Input | Action |
| --- | --- |
| Left Alt | Roll or dive, depending on leg injuries and painkillers |
| `Z` | Guard with a weapon in hand; a blow just as it comes up is parried |
| Hold use with a weapon | Charge; let go for a heavy blow |
| Crouch while running | Slide (once learned) |
| Hold `R` | Quick-use wheel: food, medicine and repair kits in the pockets and rig, used where they lie; move the mouse to pick, let go to use, or bring it back to the middle and let go to put it away; keep walking |
| `G` | Mark what is under the crosshair (a place, a creature or a thing) for the whole team |
| Hold `F` (by a downed teammate) | Bring them back where they lie, ten seconds |
| `H` (by a downed teammate) | Drag them along while bringing them back, ten seconds; `H` again lets go |
| `M` | Open the map (the land seen, homesteads, Terra, rifts, bounties and supply drops; click a homestead to travel) |
| `N` | Minimap zoom (1, 2 or 4 blocks per pixel) |
| `K` | Mission journal |
| Use the Hunter's Guide, or `B` | Open the guide: pages, stats, skills and recipes |
| `J` | Toggle the first-person swing view |
| `V` | Change your voice (a man's, a girl's, none) |
| Use a golden bell | Ring it to set your respawn point and be restored |
| Right-click a gravestone | Take back the salt and things in the residue |
| Right-click a lamp stand | Light it |
| Use a drop station radio | Mend it with 4 redstone; in the story, hand in the Rust God's salt block |

### The inventory

`E` opens the inventory (gear, chest rig, backpack and body). How the grid works is under [Grid inventory](Grid-inventory).

| Input | Action |
| --- | --- |
| Click a cell | Pick up or put down |
| Drag | Move between cells, or between the grid and the hotbar or a chest |
| `R` while carrying | Rotate |
| Right-click | Take half; while carrying, put one down |
| Click a different item while carrying | Swap the two |
| Double-click | Gather the same item from the grid and the hotbar into one stack (not the safe box) |
| The Sort button (by the backpack's and rig's titles) | Stacks of a kind merged, the largest laid first; if it all would not fit again, nothing moves |
| `Q` over an item | Throw one; `Ctrl`+`Q` the whole stack |
| Number keys, `F` over a cell | Swap with that hotbar slot or the offhand |
| Shift-click | Grid item: into the open chest, armour onto the body, else to the hotbar; chest item: the hotbar first, then the grid; hotbar item: into the grid, a backpack or rig put on |
| Right-click the helmet slot | Turn it to the upper face slot, then the lower face slot, then back to the helmet |
