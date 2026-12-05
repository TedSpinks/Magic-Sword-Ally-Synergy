# Changelog

## 1.1.1
Bug fix. Saved runs work as they are.
- **Thief's Log map:** the gold "you are here" box could disappear on a looping floor (floors 9, 19, 22 and 33) when you were near the end of the floor, because the screen there wraps round to the start. The box now always shows, on whichever end of the map holds more of your screen.

## 1.1.0
Balance and text update. Saved runs from earlier versions work as they are.
- **The King's Crown gets Revive.** Once per floor, a hit that would end your run leaves you with 4 life blocks (64 points) instead, with a REVIVED! pop-up. It still reduces the damage from every hit a little.
- **The Amazon loses Second Wind.** She keeps Shared Valor.
- **New numbers reference:** `docs/GAME_DATA.md` collects life, damage, healing, perk and floor-by-floor tables, and the README links to it.
- **Separate Easy / Normal / Hard records.** The Hall of Heroes has one table per difficulty, and so does the Thief's Log. A run's score goes into the table of its difficulty, and the in-game TOP score follows the difficulty too. The attract loop and the CODEX show the table for the current game level, with the difficulty printed at the bottom (in the CODEX it alternates with the L/R hint every 4 seconds). Your existing scores and log become the Normal ones; Easy and Hard start with the default table and an empty log.
- **RESET CODEX has two steps:** first Hall of Heroes, Thief's Log or Both, then Easy, Normal, Hard or All.
- **OPTION MODE:** the text below the title moves up one row, so EXIT is no longer so close to the bottom of the screen.
- **Names can contain a dash.** In the name entry on the slot screen and the Hall of Heroes, UP/DOWN now cycle through blank, A-Z and a dash. An unused position is shown as an underscore (it is still stored as a blank).
- **Key counter fixed.** The original game never lets a key counter drop below 1 and will not open a door when it reads 1, so the HUD number was always one too high (a new game's "2" was really one usable key). The HUD now shows the usable keys: a new game starts at 1, and a red 0 means no key to spend. Doors and saves are unchanged.
- **Thief's Log map:** the gold box that shows where you are now follows the door icons when they are pushed sideways by crowding, so it sits on the icon of the door you are standing at.
- **The Crystal Ball also shows the hidden warp doors.** While it is the active item, the same star the Thief sees blinks where each hidden door is (floors 1, 7, 14, 17, 34 and 39), on top of finding hidden chests.
- **Ninja:** evade and critical chances now share one curve, 5% at L1 up to 20% at L8 (before: evade 5-24%, critical 5-19%).
- **Text:** new Amazon description (it now says her crossbow fires rapidly but weakly); Big Man's description says he heals faster as he levels; new King's Crown and Gauntlet item lines (REDUCES DAMAGE AND REVIVES YOU ONCE A FLOOR. / BOOSTS MELEE.); the floor 22 message now explains the Crown; the Crystal Ball finds HIDDEN CHESTS AND DOORS; the Scroll says ENEMIES DROP MORE GOLD; the floor 18 message now names the Scroll (THE SCROLL MAKES ENEMIES DROP MORE GOLD.).

## 1.0.2
**Recommended update for everyone on 1.0.0 or 1.0.1.** Fixes a freeze when pressing START during the gameplay demo (the attract loop, after the character screens). Nothing else changes. Saved runs from earlier versions work as they are.

## 1.0.1
**Recommended update for everyone on 1.0.0.** Fixes a possible freeze when choosing RESUME on the slot screen, most likely right after powering on. It depends on what the console's memory holds at power-on, so it appeared on accurate emulators (bsnes) and probably can on real hardware, but not on Snes9x. Nothing else changes.

## 1.0.0
First public release of Magic Sword: Ally Synergy. See the [README](README.md) for everything it changes compared with the original game.
