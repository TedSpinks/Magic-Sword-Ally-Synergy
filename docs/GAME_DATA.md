# Numbers reference

**About "points".** The game HUD displays a life count, and each life has 5 blocks. Under the hood, the game counts life in points. One block is 16 points, and 5 blocks (80 points) make one life. Enemy attacks, food and the Crown's effect are all measured in the same points. The game itself never shows points, which is why in-game text doesn't use them. Every number on this page is what you really lose or gain. 

There is also a hidden armor system which appears to have been mostly scrapped—strangely, the only effect it ended up having was to make enemy hits on floor 0 *stronger* (see [About armor](#about-armor)).

## Contents

- [Your life and your ally's life](#your-life-and-your-allys-life)
- [How fast an ally heals](#how-fast-an-ally-heals)
- [The Cleric gives you life back](#the-cleric-gives-you-life-back)
- [Your sword](#your-sword)
- [How hard enemies hit](#how-hard-enemies-hit)
- [Magic items](#magic-items)
- [Keys](#keys)
- [How hard allies hit](#how-hard-allies-hit)
- [The Ninja](#the-ninja)
- [Refilling the magic bar](#refilling-the-magic-bar)
- [Floor by floor](#floor-by-floor)
- [About armor](#about-armor)

## Your life and your ally's life

- Each of your lives is **5 blocks** (80 points), and the number next to the blocks counts your spare lives. An ally's life is **4 blocks** of their own.
- The game drains your life slowly all the time: about **one block every 57 seconds on Easy, 49 on Normal and 41 on Hard** (one full life, 5 blocks, takes about 4 minutes 45 seconds, 4 minutes or 3 minutes 20 seconds). Food and the Cleric's trickle work against it.
- **Big Man** takes every other hit for you, and each hit he takes costs him life.

## How fast an ally heals

Seconds for an ally to heal one block of his own life. The hack changed Big Man (much slower than the original) and the Cleric (faster than the original). These times are the same on every difficulty: the game's code that heals allies doesn't use the difficulty setting.

| Level | L1 | L2 | L3 | L4 | L5 | L6 | L7 | L8 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Wizard | 18.0 | 16.0 | 14.0 | 12.0 | 10.0 | 8.0 | 6.0 | 4.0 |
| Cleric (now) | 16.0 | 14.0 | 12.0 | 10.0 | 8.0 | 6.3 | 5.0 | 3.7 |
| Cleric (original) | 26.7 | 23.3 | 20.0 | 16.7 | 13.3 | 10.0 | 6.7 | 5.0 |
| Ninja | 10.0 | 9.3 | 8.7 | 8.0 | 7.3 | 6.7 | 6.0 | 5.3 |
| Amazon | 8.3 | 7.8 | 7.3 | 6.8 | 6.3 | 5.8 | 5.3 | 4.8 |
| Thief | 8.3 | 7.8 | 7.3 | 6.8 | 6.3 | 5.8 | 5.3 | 4.8 |
| Knight | 6.2 | 5.8 | 5.5 | 5.2 | 4.8 | 4.5 | 4.2 | 3.3 |
| Lizardman | 5.0 | 4.8 | 4.7 | 4.5 | 4.3 | 4.2 | 4.0 | 3.3 |
| Big Man (now) | 11.0 | 10.0 | 9.0 | 8.0 | 7.0 | 6.0 | 5.0 | 4.0 |
| Big Man (original) | 3.3 | 3.2 | 3.0 | 2.8 | 2.7 | 2.5 | 2.3 | 2.2 |

## The Cleric gives you life back

While the Cleric is your ally he slowly gives your life back. At the same time the game keeps draining you (see [Your life and your ally's life](#your-life-and-your-allys-life)), so most of his healing just cancels the drain. The higher his level, the closer he gets to cancelling it completely, and past that point you gain life: from L6 on Easy, from L7 on Normal and from L8 on Hard (on Hard, L7 gains only 1 block every 41 minutes, so it about breaks even).

**What the Cleric does** (the same on every difficulty)

| Level | The Cleric heals one block every | Extra life from food |
|:---:|---:|---:|
| L1 | 128 s | +12.5% |
| L2 | 112 s | +22% |
| L3 | 96 s | +31% |
| L4 | 80 s | +41% |
| L5 | 64 s | +47% |
| L6 | 51 s | +56% |
| L7 | 40 s | +66% |
| L8 | 32 s | +75% |

**What happens to your life, with the drain**

| Level | Easy | Normal | Hard |
|:---:|---|---|---|
| L1 | loses 1 block / 103 s | loses 1 block / 79 s | loses 1 block / 60 s |
| L2 | loses 1 block / 116 s | loses 1 block / 86 s | loses 1 block / 64 s |
| L3 | loses 1 block / 140 s | loses 1 block / 99 s | loses 1 block / 71 s |
| L4 | loses 1 block / 197 s | loses 1 block / 125 s | loses 1 block / 83 s |
| L5 | loses 1 block / 516 s | loses 1 block / 205 s | loses 1 block / 112 s |
| L6 | **gains 1 block / 8.5 min** | loses 1 block / 17 min | loses 1 block / 198 s |
| L7 | **gains 1 block / 134 s** | **gains 1 block / 3.7 min** | **gains 1 block / 41 min** |
| L8 | **gains 1 block / 73 s** | **gains 1 block / 93 s** | **gains 1 block / 150 s** |

## Your sword

Your sword gets better by itself as you climb. Damage is on the game's own scale, the same one used for your allies below, and it depends on the difficulty setting, so there is one table for each. The **Gauntlet** adds **40** to every sword hit, so it is worth far more early on.

When an enemy hit knocks your sword away, your attacks use the damage of the level below until you pick it back up (the "Sword on the ground" column). The next floor always starts with your full sword. On floor 0 your sword can't be knocked away.

**Easy**

| Floors | Sword level | Sword in hand | Sword on the ground |
|---|:---:|:---:|:---:|
| 0 | 0 | 32 | N/A |
| 1 to 4 | 1 | 40 | 32 |
| 5 to 12 | 2 | 44 | 40 |
| 13 to 24 | 3 | 48 | 44 |
| 25 to 36 | 4 | 52 | 48 |
| 37 to 43 | 5 | 56 | 52 |
| 44 to 50 | 6 | 60 | 56 |

**Normal**

| Floors | Sword level | Sword in hand | Sword on the ground |
|---|:---:|:---:|:---:|
| 0 | 0 | 18 | N/A |
| 1 to 4 | 1 | 25 | 18 |
| 5 to 12 | 2 | 32 | 25 |
| 13 to 24 | 3 | 40 | 32 |
| 25 to 36 | 4 | 44 | 40 |
| 37 to 43 | 5 | 48 | 44 |
| 44 to 50 | 6 | 52 | 48 |

**Hard**

| Floors | Sword level | Sword in hand | Sword on the ground |
|---|:---:|:---:|:---:|
| 0 | 0 | 8 | N/A |
| 1 to 4 | 1 | 10 | 8 |
| 5 to 12 | 2 | 18 | 10 |
| 13 to 24 | 3 | 25 | 18 |
| 25 to 36 | 4 | 32 | 25 |
| 37 to 43 | 5 | 40 | 32 |
| 44 to 50 | 6 | 44 | 40 |

## How hard enemies hit

Life you lose per enemy hit, in points (a block is 16 points). Measured on Normal by recording hits in play on 32 floors (131 hits: a rough guide, not every enemy was seen). Enemy damage also depends on the difficulty setting: on Hard some shots and boss attacks hit up to twice as hard, and on Easy the ones we checked hit the same as on Normal.

| Floors | A hit takes (points) | Most common | In blocks |
|---|---|---|---|
| 0 | 8 to 32 | 32 | 1/2 to 2 |
| 1 to 5 | 16 | 16 | 1 |
| 6 to 15 | 4 to 18 | 16, then 4 | 1/4 to 1 1/8 |
| 16 to 30 | 6 to 18 | 17 and 18 | 3/8 to 1 1/8 |
| 31 to 50 | 6 to 24 | 12, then 20 and 24 | 3/8 to 1 1/2 |

Hits on floor 0 take twice as much life as hits on the floors after it. This looks like a leftover of an abandoned armor system; see [About armor](#about-armor).

**The King's Crown** saves you **2 points** on every hit (1/8 of a block, about 2.5% of one life). This is the same across difficulties.

## Magic items

| Item | Original game | Added by this hack |
|---|---|---|
| King's Crown | Saves you 2 life points on every hit | Revives you once per floor: a hit that would end your run leaves you with 4 life blocks (64 points, a bit under one full life) instead, and a REVIVED! message appears. Once it has been used on a floor, or if the Crown is not your active item, the hit ends the run as usual |
| Gauntlet | Adds 40 to every sword hit (see the sword table above) | Nothing |
| Golden Pot | Heals your ally | Nothing |
| Crystal Ball | Finds hidden treasure chests | Also shows the hidden warp doors: a star blinks where the door is (the same star the Thief sees) |
| Pendant | Doubles your score | Nothing |
| Magic Potion | Your magic bar fills twice as fast | Stacks with the Wizard (see [Refilling the magic bar](#refilling-the-magic-bar)) |
| Diamond Ring | Lets the Lizardman join you | Nothing |
| Scroll | Enemies drop more gold (details in `SCROLL_DROPS.md`) | Nothing |

## Keys

A cell door or locked door takes one key of its own type. The HUD in this hack now correctly shows how many you can spend: the original showed one more of each key than you could use, because the game never spends your last key. A new game starts with 1 of each type, and a red 0 means none to spend.

## How hard allies hit

Damage per hit of an ally's shot, on the same scale as your sword. The Cleric is weak against everything except undead, where his damage is multiplied by 16 (the Wizard's is halved against undead).

| Level | L1 | L2 | L3 | L4 | L5 | L6 | L7 | L8 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Amazon | 13 | 17 | 21 | 26 | 31 | 37 | 43 | 50 |
| Big Man | 31 | 37 | 43 | 50 | 57 | 65 | 73 | 81 |
| Wizard | 37 | 43 | 50 | 57 | 65 | 73 | 81 | 89 |
| Knight | 37 | 37 | 31 | 31 | 37 | 43 | 50 | 65 |
| Lizardman | 13 | 17 | 21 | 26 | 31 | 37 | 43 | 50 |
| Ninja | 10 | 10 | 13 | 13 | 17 | 17 | 26 | 26 |
| Thief, small hit | 7 | 10 | 13 | 17 | 21 | 26 | 31 | 37 |
| Thief, big hit | 17 | 21 | 26 | 26 | 26 | 37 | 37 | 50 |
| Cleric | 3 | 5 | 7 | 10 | 13 | 17 | 21 | 26 |

The Knight really does get weaker at L3 and L4 (a quirk of the original game). The Ninja gains damage every second level. Each Thief throw makes both of his hits.

## The Ninja

| Level | Evade chance | Critical chance | Invincibility after a hit |
|:---:|:---:|:---:|:---:|
| L1 | 5% | 5% | 2.5 s |
| L2 | 7% | 7% | 2.7 s |
| L3 | 9% | 9% | 2.9 s |
| L4 | 11% | 11% | 3.1 s |
| L5 | 14% | 14% | 3.4 s |
| L6 | 16% | 16% | 3.6 s |
| L7 | 18% | 18% | 3.8 s |
| L8 | 20% | 20% | 4.0 s |

Without the Ninja you stay invincible for 2.0 seconds after a hit.

## Refilling the magic bar

Seconds for the magic bar to refill after a magic attack. **Base refill** is what you get with any ally except the Wizard and no Magic Potion. The Wizard gets faster as he levels up, the Magic Potion (when it is your active item) roughly halves the time, and the two stack. At L6 and above the Wizard reaches the fastest the bar can refill, so the Potion helps him a little less.

**Seconds to refill the magic bar**

| Level | Base refill | Wizard | Magic Potion | Wizard + Magic Potion |
|:---:|:---:|:---:|:---:|:---:|
| L1 | 1.65 | 1.27 | 0.92 | 0.72 |
| L2 | 1.65 | 1.08 | 0.92 | 0.65 |
| L3 | 1.65 | 0.92 | 0.92 | 0.55 |
| L4 | 1.65 | 0.92 | 0.92 | 0.55 |
| L5 | 1.65 | 0.67 | 0.92 | 0.42 |
| L6 | 1.65 | 0.55 | 0.92 | 0.37 |
| L7 | 1.65 | 0.55 | 0.92 | 0.37 |
| L8 | 1.65 | 0.55 | 0.92 | 0.37 |

## Floor by floor

**Boss** marks the floors where you fight a boss. **Join level** is the level an ally has when you free him on that floor. The Amazon's Shared Valor can raise it, and freeing an ally you already have gives him +2 levels instead. **Cell doors** lists what is behind the doors; on some floors the doors are shuffled each time the floor loads. Skeletons, bats and boulders are traps that hurt extra; fairies are a bonus. A **hidden door** is a warp door you open by striking a spot; it takes you to the floor shown. See `DOOR_CONTENTS.md` and `HIDDEN_DOORS.md` for more.

On the floors marked **shuffle**, the allies and traps behind the cell doors swap places every time the floor loads, including when you resume a saved run. The doors stay where they are; only what is behind them changes, and doors only swap with other doors. The Thief's Log accounts for this: the map of the floor you are on is read after the floor loads, so it always shows the real doors. The maps of other floors show their usual layout, which is good enough for planning, but the doors on a shuffled floor may differ when you get there.

| Floor | Boss | Hidden door to | Join level: Big Man / Ninja / Amazon / Wizard / Thief / Cleric / Lizardman / Knight | Doors shuffle | Cell doors |
|:---:|:---:|:---:|:---:|:---:|---|
| 0 | |  | L2 / L1 / L1 / L1 / L1 / L1 / L1 / L1 | shuffle | Amazon, Big Man |
| 1 | | 4 | L2 / L1 / L1 / L1 / L1 / L1 / L1 / L1 | | Ninja, Thief |
| 2 | |  | L2 / L1 / L1 / L1 / L1 / L1 / L1 / L1 | shuffle | Cleric, Amazon, skeletons (trap), Wizard |
| 3 | |  | L2 / L2 / L2 / L1 / L1 / L1 / L1 / L1 | shuffle | Ninja, Amazon |
| 4 | yes |  | L2 / L2 / L2 / L1 / L1 / L1 / L1 / L1 | |  |
| 5 | |  | L2 / L2 / L2 / L1 / L1 / L1 / L1 / L1 | |  |
| 6 | |  | L2 / L2 / L2 / L1 / L1 / L1 / L1 / L1 | | Big Man, Cleric, bats (trap) |
| 7 | | 11 | L3 / L2 / L2 / L2 / L2 / L2 / L1 / L1 | | skeletons (trap), Wizard, door that never opens, Thief, Ninja |
| 8 | |  | L4 / L4 / L4 / L2 / L2 / L2 / L1 / L1 | | Ninja, Big Man |
| 9 | |  | L4 / L4 / L4 / L2 / L3 / L2 / L1 / L1 | | Knight |
| 10 | |  | L4 / L4 / L4 / L2 / L3 / L2 / L2 / L1 | | skeletons (trap), fairies |
| 11 | |  | L4 / L4 / L4 / L3 / L3 / L2 / L2 / L1 | | Wizard |
| 12 | yes |  | L4 / L4 / L4 / L3 / L3 / L2 / L2 / L1 | |  |
| 13 | |  | L4 / L4 / L4 / L3 / L3 / L2 / L2 / L1 | |  |
| 14 | | 19 | L4 / L4 / L4 / L3 / L3 / L2 / L2 / L1 | |  |
| 15 | |  | L5 / L4 / L4 / L4 / L3 / L3 / L2 / L1 | shuffle | Big Man, Wizard, door that never opens, Cleric |
| 16 | |  | L5 / L4 / L4 / L4 / L3 / L3 / L2 / L1 | |  |
| 17 | | 20 | L5 / L5 / L5 / L4 / L4 / L3 / L3 / L1 | shuffle | Ninja, skeletons (trap), Lizardman, skeletons (trap), door that never opens, Amazon |
| 18 | |  | L5 / L5 / L5 / L4 / L4 / L3 / L3 / L1 | shuffle | door that never opens, fairies, skeletons (trap), Big Man, Cleric, door that never opens |
| 19 | |  | L5 / L5 / L5 / L4 / L4 / L3 / L3 / L1 | |  |
| 20 | |  | L5 / L5 / L5 / L4 / L4 / L3 / L3 / L1 | | skeletons (trap), Thief, Wizard |
| 21 | |  | L6 / L5 / L5 / L5 / L5 / L4 / L4 / L2 | | Knight |
| 22 | |  | L6 / L5 / L5 / L5 / L5 / L4 / L4 / L2 | |  |
| 23 | |  | L7 / L6 / L5 / L6 / L5 / L5 / L4 / L2 | | Cleric, Ninja, Wizard, door that never opens |
| 24 | yes |  | L7 / L6 / L5 / L6 / L5 / L5 / L4 / L2 | |  |
| 25 | |  | L7 / L6 / L5 / L6 / L5 / L5 / L4 / L2 | |  |
| 26 | |  | L7 / L6 / L5 / L6 / L5 / L5 / L4 / L2 | |  |
| 27 | |  | L8 / L6 / L5 / L6 / L5 / L5 / L4 / L3 | shuffle | boulders (trap), Knight |
| 28 | |  | L8 / L6 / L5 / L6 / L5 / L5 / L4 / L3 | | Cleric, Big Man, Lizardman |
| 29 | yes |  | L8 / L6 / L6 / L6 / L5 / L5 / L4 / L3 | |  |
| 30 | |  | L8 / L7 / L7 / L7 / L6 / L6 / L4 / L3 | | Cleric, door that never opens, Wizard, Ninja |
| 31 | |  | L8 / L7 / L7 / L7 / L6 / L6 / L4 / L3 | | bats (trap), Ninja |
| 32 | |  | L8 / L7 / L7 / L7 / L6 / L6 / L5 / L3 | |  |
| 33 | |  | L8 / L8 / L8 / L7 / L6 / L6 / L5 / L3 | | Amazon, boulders (trap), Knight, Ninja |
| 34 | | 36 | L8 / L8 / L8 / L7 / L6 / L6 / L5 / L3 | |  |
| 35 | |  | L8 / L8 / L8 / L8 / L6 / L6 / L5 / L5 | shuffle | Wizard, Lizardman |
| 36 | yes |  | L8 / L8 / L8 / L8 / L7 / L6 / L6 / L5 | |  |
| 37 | |  | L8 / L8 / L8 / L8 / L7 / L6 / L6 / L5 | |  |
| 38 | |  | L8 / L8 / L8 / L8 / L7 / L6 / L6 / L5 | |  |
| 39 | | 42 | L8 / L8 / L8 / L8 / L7 / L6 / L6 / L5 | shuffle | Thief, Ninja |
| 40 | |  | L8 / L8 / L8 / L8 / L7 / L6 / L6 / L5 | |  |
| 41 | |  | L8 / L8 / L8 / L8 / L7 / L6 / L6 / L5 | |  |
| 42 | |  | L8 / L8 / L8 / L8 / L7 / L6 / L6 / L5 | shuffle | bats (trap), boulders (trap), door that never opens, Cleric, bats (trap), Thief, Wizard, Big Man, bats (trap), boulders (trap) |
| 43 | |  | L8 / L8 / L8 / L8 / L7 / L7 / L7 / L5 | |  |
| 44 | |  | L8 / L8 / L8 / L8 / L8 / L7 / L7 / L5 | | boulders (trap) |
| 45 | |  | L8 / L8 / L8 / L8 / L8 / L7 / L7 / L6 | shuffle | Knight, boulders (trap) |
| 46 | |  | L8 / L8 / L8 / L8 / L8 / L7 / L7 / L6 | | Big Man |
| 47 | |  | L8 / L8 / L8 / L8 / L8 / L8 / L8 / L7 | |  |
| 48 | |  | L8 / L8 / L8 / L8 / L8 / L8 / L8 / L8 | shuffle | Wizard, boulders (trap), bats (trap), Knight |
| 49 | yes |  | L8 / L8 / L8 / L8 / L8 / L8 / L8 / L8 | |  |
| 50 | yes |  | L8 / L8 / L8 / L8 / L8 / L8 / L8 / L8 | |  |

## About armor

The game has a hidden armor system. Your armor level goes up as you climb (none on floor 0, then levels 1 to 3), but the game never mentions it, and all three levels do the same thing: they halve every hit you take. Floor 0 has no armor, so a hit there takes twice as much life as the same hit on any later floor. Every number on this page already includes the halving. Nothing in the game shows or uses armor beyond that, so it looks like a feature that was planned and then abandoned.
