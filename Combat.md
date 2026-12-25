<sub>[中文](戰鬥) · English</sub>

Swings, stamina, rolls and guarding; how the six parts of the body take harm; golden bells; and what happens when you fall.

## Swings

Every blow has four beats: the wind-up strains harder towards its end and the arms shake, the strike breaks loose and accelerates, the weapon's weight carries the body past the line, and the recovery hauls it back. Heavy weapons wind up and recover longer. In third person the body twists and steps into it.

- **Sword qi**: every blow leaves a cut of vanilla-style pixel light where it lands, turned to the blow: the blade's diagonal, the greatsword's chop, the spear's line, the dagger's two crossing cuts, the hammer's sweep, the scythe's rising reap. It is mirrored for the left hand.
- **View**: in first person the view turns, dips and tilts with the swing and jolts on a hit (harder for a heavy blow). Press `J` to turn this off; the setting is kept in `config/mistinn-client.properties`.

### Heavy blows

With a weapon in hand, **hold use** to charge (a gauge appears under the crosshair) and **let go** to strike.

- A heavy blow hits everything in its reach, not only what the crosshair is on. Villagers, the militia, the tillers and the station's people are passed over, unless there is no one else and you look straight at one; beasts you or your team keep, and the one you ride, are never struck. The sweep of an ordinary sword swing keeps to the same rule.
- It deals the weapon's damage × (1 + the charge), and 4% more per point of strength.
- At a full charge a bell chimes, and the blow breaks off the attack a creature it hits was winding up.
- Let go under 30% and nothing happens.
- You walk slowly and cannot sprint while charging, and stamina does not come back; letting go costs the swing's stamina × (1 + the charge) and 2 durability.
- Speed makes the charge quicker.
- Knockback on the weapon counts, and your wolves go for what a heavy blow strikes.
- **Tap use** instead and the other hand does its work: a torch or a block is placed, a snowball or an ender pearl thrown. Food and bows, which are held, are used as ever.

| Branch | Full charge | Heavy blow |
| --- | --- | --- |
| Dagger | 0.6 s | Two crossing cuts across 90° in front, 0.6× each |
| Blade | 0.8 s | A diagonal cut across 110° in front |
| Spear | 0.9 s | Straight through a whole line, 2 blocks farther than usual |
| Scythe | 1 s | A reap across 200° in front that drags what it catches toward you |
| Hammer | 1.2 s | A sweep across 180° in front, with heavier knockback |
| Greatsword | 1.3 s | A chop across 50° in front, 1 block farther, and the ground shakes where it lands (half damage) |

A longsword has no heavy blow, guards nothing and takes no shield beside it. It lives on one move leading to the next.

### Longswords

<img src="https://raw.githubusercontent.com/wiki/keeiv/mistinn-exile/images/longsword.png" alt="Four moves of the longsword: above, sheathing and the drawing cut; below, spirit cuts one and three" width="640">

The scabbard hangs at the left hip (the right, if you are left-handed) and turns with it. Cuts that land build **spirit**, and right-click spends it. The gauge under the crosshair shows only while there is spirit or a move under way.

| Keys | When | Move |
| --- | --- | --- |
| Left-click | Any time, up to three | Cuts; each that lands builds spirit |
| Right-click | Any time, up to four | Spirit cuts one, two and three, then the **spirit whirl**; land the whirl and the edge brightens a step |
| `Shift` + left-click (back, left or right) | Among other cuts | A cut on the way out |
| `Z` | Among other cuts | **Foresight**: lean out of a blow and cut back. Slip one at the right moment and the spirit comes back; land the answer and right-click goes straight to the whirl |
| `Z` | Standing | A step back that ends with the blade sheathed |
| `Shift` + right-click | Among other cuts | Sheathe the blade, hand still on it |
| Left-click | Sheathed | A drawing cut |
| Right-click | Sheathed | A **drawing spirit cut**: loosed the instant a blow comes, it slips the blow and answers hard |
| `Shift` + forward + left-click | Among other cuts, with a bright edge | A thrust; land it and you leap off the foe and **fall on it** from above, at the cost of one step |
| `C` | Sheathed, with a bright edge and both skytows home | The same fall, hung from their silk |

- **Scabbards**: a scabbard has its own slot, to the right of the safe box, and right-clicking with one in hand hangs it at your hip too. Without one a longsword can only swing, falter and cut on the way out, and builds no spirit. Longswords you make come bare. Those you find come with a scabbard of their own material. All nine materials have one: `..X` / `.PS` / `P..` (`P` planks, `S` string, `X` the material), netherite and up at the smithing table.
- **Blade and scabbard**: any scabbard takes any longsword, and how far apart their materials are changes damage and wear. Left-click cuts, faltering cuts and the cut on the way out go by the blade alone. A scabbard harder than the blade makes drawing cuts deeper but wears the edge. A softer one makes them weaker and wears itself down until it is gone.

  | Scabbard and blade | Drawing cuts | Other spirit moves | Scabbard wear per draw |
  | --- | --- | --- | --- |
  | Same material | +4% | +2% | 1 |
  | Scabbard one step harder / two or more | +6% / +12% | +3% / +6% | 1, and 1 more on the blade |
  | Scabbard one / two / three steps softer | −8% / −16% / −24% | −4% / −8% / −12% | 2 / 3 / 4 |
  | Wooden blade, diamond scabbard | +12% | +6% | 1, and 1 more on the blade |
  | Diamond blade, wooden scabbard | −24% | −12% | 4 |

  The scabbard also holds the spirit. Left-click cuts build it at ×0.8 in wood, 0.9 in stone, 1 in iron, 1.05 in diamond, 1.1 in netherite and 1.15 in high-carbon or better. A wooden scabbard keeps the edge no brighter than white, a stone one yellow, iron and up red.
- **The edge**: white, yellow, red. Each step makes every cut deeper, 12% at red. Left unused it fades a step at a time, and another longsword starts from nothing.
- **Out of spirit**: right-click still swings, but it is a light cut that leads nowhere.
- **The off hand**: with a torch or the like in it, right-click at a block uses that first, and cuts only if there is nothing for it to do.

## Drawing and stowing

Weapons and tools on the hotbar hang on you, on the back, at the hip or in the small of the back, and a longsword rests in its scabbard. Choose one and the hand goes there for it; it can be swung once it is out and held true, and a click made too early is kept until then. Choosing something else hangs it up first. Daggers are quick, heavy arms slow; a hurt or broken arm takes longer.

## Stamina

Stamina is 100 at most, 3 more per point of constitution. Swings (misses too), sprinting and rolls cost it, and it starts coming back a second after you stop spending; at zero you cannot sprint or swing. A destroyed torso slows stamina recovery; destroyed legs make sprinting cost more.

| Weapon | Stamina per swing |
| --- | --- |
| Dagger | 10 |
| Blade | 11 |
| Spear | 12 |
| Longsword (left-click cuts) | 12 |
| Scythe | 14 |
| Greatsword | 19 |
| Hammer | 20 |
| Anything else | 4 |

## Rolls and dives

- **Roll** (Left Alt): 22 stamina, in the direction you are moving, or a step back if you are not. You cannot be hit for 10 ticks on whole legs, fewer as they are hurt, and the roll gets shorter too.
- **The arms shape the roll**: a whole arm tucks in and pushes off; a destroyed arm hangs and is flung about, and the roll leans to that side; with both arms destroyed you roll over a shoulder.
- **Dive**: without painkillers, two legs destroyed or broken with no splint force a dive, and so does a single leg that has come off with no iron one in its place. It costs 28 stamina and gives no protection from blows. The landing spreads 12 points of damage over the living parts of the upper body.

## Guard and parry

With a weapon in hand, press `Z` to bring it across your body for 0.6 seconds, for 10 stamina, at most once a second.

- **Parry**: a melee blow from in front within the first 0.25 seconds is parried. Nothing is taken, the attacker staggers for a second and a half and is pushed back, 18 stamina comes back and the view jolts.
- Later in the guard only half is stopped.
- Blows from behind, arrows and blasts get through.
- A longsword has no guard: the same key is its foresight and its step back, under [Longswords](#longswords).
- A thrust from a spear can be guarded and parried like any blow.
- Guard with a shield up and the shield goes down for the weapon; keep use held and it comes back up by itself afterwards.
- A boss's blows, such as a keeper's, the Crown Elder's or the rift herald's, are never stopped whole: three tenths still land through a parry. But a parry counts against a keeper as a full heavy blow, so three in a row throw it off balance as well.

Guarding is on page 54 of the guide.

## Body parts

Hearts are replaced by six parts (head, torso, both arms, both legs), 80 health each (up to 120 with constitution); three destroyed parts kill. Each part is protected only by the gear that covers it, and a destroyed one has lasting effects.

| Part | Health | Protected by |
| --- | --- | --- |
| Head (with the face) | 80 | Crown: helmet; upper face (eyes and brow) and lower face (mouth and jaw): what each wears |
| Torso | 80 | Body armour |
| Left and right arm | 80 each | Nothing |
| Left and right leg | 80 each | Leggings and boots |

- **Death**: any three parts destroyed. Damage to a destroyed part spreads, weakened, over the others, so you cannot become unkillable.
- **Where hits land**: by height and direction. High from the front is the face, from behind the crown; the middle is the torso or the arm on that side; low is the leg on that side. Falls land on both legs, starving on the torso, fire and explosions over the whole body. Drowning, and being buried in a wall, take the torso, then the head, then the limbs, one after another, and kill in about twenty seconds. Poison wears the body down to its last breath and never kills.
- **Recovery**: living parts that are no longer losing blood mend slowly while your food is at 6 or more. Potions and golden apples mend the most hurt living parts first. A surgery kit brings back one destroyed part at a time.
- **Destroyed parts**: legs slow you and cut your jump; arms weaken blows, attack speed and mining; the torso makes you hungry faster; the head darkens the edges of your view.
- **HUD**: a hunter seen from behind where the hearts were, so left is left. Each part goes from bone white through ochre to rust as its health falls, and tears, bleeding, broken bones, tourniquets, splints, lost limbs and iron ones all show. The inventory has a larger one, with small pictures for each part's wounds; point at a part for what they are and the time left on them.
- **Others can tell**: a hunter limps on a bad leg and stands off it; a hurt arm lets its weapon hang, or is held in against the ribs when empty; a badly hurt chest is hunched over and breathes hard, and a badly hurt head hangs and wanders. Painkillers hide all of it until they wear off.
- **Where a blow came from**: hit by a creature, an arrow or a blast, a red arc lights round the crosshair on the side it came from and fades within a second and a half; a fall, fire or hunger, which come from nowhere in particular, show nothing.

### Bleeding and broken bones

| Wound | From | What it does | What to do |
| --- | --- | --- | --- |
| Bleeding | Creatures' blows, arrows | The part loses 0.5 a second until it is destroyed, and does not mend by itself | A **tourniquet** stops it. After 90 s the wound clots: crouch and right-click a block with both hands empty to let it off (a surgery kit takes it off at any time). After 3 minutes the part starts to die |
| Broken bone (arms and legs) | Falls, explosions, very heavy blows | The limb works as if destroyed before it is: one broken leg slows you and shortens the roll, and two can only dive; a broken arm weakens blows and mining, and with both broken there is no heavy blow and no guard | A **splint** holds it for 4 minutes, then it is broken again; sleep a whole night with it on and the bone knits; a **surgery kit** sets it at once |

- A **surgery kit** treats one part at a time, in order of priority: destroyed parts, broken bones, tourniquets, then bleeding. A destroyed part comes back with 24 health.
- **Painkillers** keep you from feeling destroyed parts and broken bones for 90 seconds: no slowing, no weakness, no darkened view, stamina recovers as usual, and broken legs roll as if unhurt. The body still pays: while you carry such a wound, every roll, dive or slide spreads 18 damage over the whole of it. A leg that has come off does not grow back, and an iron limb weighs what it weighs.

Every kind of medicine is under [Items](Items#medicine).

## Through your own eyes

In first person you have a body: look down and there is your chest, your legs walking, your hands hanging at your sides with whatever they hold. They come up in front of you only to swing, charge, draw a bow, eat or dig, and sink back afterwards.

- **The hand that holds it**: the work is done by the body's own arms, raised from its shoulders, fist closed on the grip of what it holds; a swing, a heavy blow, a drawn bow, a pick at work or food brought up is those hands moving the thing. No second pair of hands floats in front of the eye, and the body never loses its arms. While the hands work the body steps up under the eye and turns square to where you look, so they reach far enough. Each of the seven weapon branches has its own swing, the hand stays in sight all the way through it, and a left-handed hunter sees it mirrored.
- **The view moves with the body**: it rocks from foot to foot at a walk and harder at a sprint; a landing dips it, harder from higher. Below 35% stamina it heaves with your breath.
- **Running looks like running**: at a sprint the body leans in and the arms pump, in the same stride the view rocks to. A hand with a weapon in it pumps less.
- **Every branch is carried its own way**, standing, running, crouched, swimming, gliding or in the saddle, and drawn from the back or the hip when you change to it.
- **Hands do what they are at**: they take the rungs of a ladder and the oars of a boat, and bring food and drink to the mouth; a pickaxe, an axe and a shovel are each worked their own way; the body moves with a jump, a fall and a landing. Asleep, a weapon lies flat along your side and one hand rests on your chest.
- **Treatment with your own hands**: to inject, tie a tourniquet, splint or operate, the body's own hands come up in front of the eye: one holds the tool and the other forearm is held out for it to work on, so the hand with the needle never works on its own arm. The injector is drawn back and driven into the forearm near the wrist, the tourniquet slipped over the hand, pulled up the forearm and wrenched tight, the splint laid along the forearm, the stitches put in one after another; pills are tipped to the mouth with one hand and the head thrown back. Whatever the other hand held is put away meanwhile and taken up again after; left-handed, the sides swap. Armour and helmet repair are still done looking down at the body, pressed beat by beat.
- **Your own voice**: the first time you enter a world you are asked for a man's voice, a girl's, or none (you can listen first), and it stays with that hunter; `V` changes it at any time. You hear yourself struck, badly wounded, straining behind a heavy blow or a roll, out of breath, landing hard and falling; others nearby hear your cries too.

## Golden bells

<img src="https://raw.githubusercontent.com/wiki/keeiv/mistinn-exile/images/golden_bell.png" alt="A golden bell by its stone shrine" width="400">

Ring one to set your respawn point; the ring also restores you: every part whole (a lost limb stays lost), bleeding stopped and bones set, tourniquets and splints off, fed, the fire out, and every harmful status effect gone.

Each bell cools for an hour of real time for each hunter apart, so teammates need not wait for you. The border world has no such metal, so they cannot be crafted.

**One-time bells** are fragile bells cast from gold ore (ore or raw gold) and an iron chain, and ringing one restores you too. Every hunter can have it remember them once; it calls each one it remembers back once, and breaks after the last of them. A bell that has rung drops nothing when broken.

## Death and the end of the mission

- **Killed by a creature** (keepers too): every other creature vanishes and the view swings out in front of and above the hunter, who drops to one knee, holds themselves up on a shaking hand, then topples onto one side and turns to smoke, leaving a grave.
- **Any other death** (hunger, a fall, drowning, fire): a stagger, then a fall face down, and the same smoke.
- **The end of the mission**: the view darkens to red words saying the mission is terminated, the cause of death and a line from Rust Anchor that fits it. *Return to the mission* respawns you at your golden bell; *Rest* saves and goes back to the title screen. Below them, a heart run through by a short knife slowly stops; after an execution the heart is bitten open, and the word *executed* in the cause is crimson.

### Death and graves

<img src="https://raw.githubusercontent.com/wiki/keeiv/mistinn-exile/images/gravestone.png" alt="A gravestone left where a hunter fell" width="400">

When you fall, all the salt you carry and everything else on you (gear, hotbar, pockets, chest rig and backpack; not the safe box) goes into a gravestone instead of onto the ground; right-click it to take it all back.

Fall again first and most of the old salt fades: half of its salt follows you to the new stone on Easy, a quarter on Normal and none in a Rust Anchor world. The things stay in the old stone; right-click it and they fall at your feet.

The gravestone rises as the body turns to smoke. If something was put down on that spot in the meantime, it rises nearby instead and the minimap mark follows.
