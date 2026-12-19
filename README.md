All of the hard work was done by [nmikstas](https://www.github.com/nmikstas/dragon-warrior-disassembly) to disassemble the full ROM. See more of their [awesome stuff](https://nmikstas.github.io/portfolio).

# Dragon Warrior Rogue
 
A rogue-like hack of the NES game *Dragon Warrior*, built from a disassembly of the original game and assembled with [Ophis](https://michaelcmartin.github.io/Ophis/). This document lists everything that differs from the base game. Current version: **0.1.12 beta**.

## Contents
 
- [The game in short](#the-game-in-short)
- [Build](#build)
- [Gameplay changes](#gameplay-changes)
  - [Game modes](#game-modes)
  - [The climb](#the-climb)
  - [Random floors](#random-floors)
  - [Inn floors](#inn-floors)
  - [Chests and loot](#chests-and-loot)
  - [Keys and doors](#keys-and-doors)
  - [Floor 30: the Dragonlord](#floor-30-the-dragonlord)
  - [Enemies](#enemies)
  - [Character growth](#character-growth)
  - [Spells and items](#spells-and-items)
  - [Fleeing](#fleeing)
  - [Death](#death)
- [Interface changes](#interface-changes)
- [Title screen and versioning](#title-screen-and-versioning)
- [Temporary debug feature](#temporary-debug-feature)
- [Technical notes](#technical-notes)
- [Version history](#version-history)
- [Known limitations and open items](#known-limitations-and-open-items)
 
## The game in short
 
You start in Tantegel's throne room as usual. The first staircase takes you into a tower of randomly generated floors, 30 high. Every fifth floor (5, 10, 15, 20, 25) is a safe floor with an inn, an equipment merchant and an item merchant. Every other floor has chests, a key, a locked door in front of the stairs, and monsters. Floor 30 is the Dragonlord's room from the original game.
 
There are no stairs up. The only ways back to the throne room are dying, saying yes at the exit of a safe floor, or beating the Dragonlord.
 
## Build
 
```
build.bat
```
 
Link order: `Header`, `Bank00`, `Bank01`, `Bank02`, `RogueBank`, `EmptyBank` x 11, `Bank03`, `chr_rom.bin`. The result is `output_files\DW_rogue.nes`, 294,928 bytes.
 
Source files are in `source_files`. Files that differ from the original disassembly:
 
| File | What changed |
| --- | --- |
| `Header.asm` | PRG size 64 KB to 256 KB; CHR size 16 KB to 32 KB |
| `Dragon_Warrior_Defines.asm` | PRG bank constants for the larger ROM; treasure types `TRSR_EQUIP`, `TRSR_WEAPON` |
| `Bank00.asm` | Map data, map loading, NPC loading, spell costs, title screen data |
| `Bank01.asm` | Windows, menus, status window, cursor wrap, name entry, level table |
| `Bank02.asm` | Text, title screen routine, ROGUE banner |
| `Bank03.asm` | Fixed bank: game loop, stairs, chests, shops, battle, level-up, death, save data |
| `RogueBank.asm` (new) | PRG bank 3: floor generation, loot, shops, growth, Dragonlord floor |
| `EmptyBank.asm` (new) | Filler for the 11 unused banks |
| `chr_rom.bin` | Doubled; new bank 4 holds the title ROGUE letters |
| `build.bat` | Checks for the new ROM size |
 
## Gameplay changes
 
### Game modes
 
After entering a name you choose **Rogue** or **Kaizo**. The old message speed choice is gone, and so is the title menu entry that changed it. Text speed is fixed at Fast.
 
| | Rogue | Kaizo |
| --- | --- | --- |
| Death | Back to the throne room, half the gold lost | Quest erased: all 10 copies of the save slot are wiped and the game returns to the title screen |
| Saving | King saves progress | King can still save (resetting before you die reloads it) |
| King's "return to me" line | Shown | Not shown |
 
Choosing Kaizo asks for confirmation ("Kaizo enforceth permadeath..."). No, or B, returns to the mode window. The mode is stored in the old message speed byte, so older saves count as Rogue.
 
### The climb
 
- The first staircase in the throne room leads to floor 1. There is no up staircase on any floor.
- Stairs work by walking onto them. The STAIRS, DOOR and SEARCH commands were removed.
- A floor counter (`FL`) shows in the status window. The real throne room is floor 0.
- Every fifth floor has an exit where the game asks "Greater dangers await below. Dost thou wish to return to the throne room to save thy progress?" Yes returns you to the throne room and records the checkpoint (the next descent starts at the checkpoint plus one). No goes deeper. B stays on the floor.
- The checkpoint is saved with the king's save (spare save byte 29). Death clears it, so the next climb starts at floor 1.
- The king's opening speech was rewritten for the tower story (the Dragonlord has imprisoned everyone in the tallest tower of his castle, thirty floors high; only his defeat sets you free; innkeepers and merchants were sent to help). The "return to me to record thy progress" line is Rogue only.
- Princess Gwaelin always stands beside the king (her dialog is still the original).
 
### Random floors
 
- Floors are rooms joined by corridors, stairs down only. Generation code is in `RogueBank.asm`; the floor is built in cart RAM at `$7000`.
- Floor size grows by 5 tiles in width and height after each safe floor: 30, 35, 40, 45, 50, 55 for floors 1-4, 6-9, 11-14, 16-19, 21-24 and 26-29.
- Rooms stay 3-6 tiles a side on every floor. Larger floors have more rooms (3x3 up to 6x6 grid).
- Floors 1-4 use the original simple layout. From floor 6 rooms join as a branching tree with a few loops and winding corridors. From floor 11 each room also gets a dead end.
- The map slot used is `$16` (was the rock mountain B1 map).
- Light radius on arrival is 7 (original dark caves are 1). Repel and fairy water work on these floors by the original rule.
 
### Inn floors
 
Floors 5, 10, 15, 20 and 25 use a copy of the throne room map with only three people: an innkeeper where the king sits, an equipment merchant where Princess Gwaelin stands, and an item merchant at the lower left behind a counter. An inn sign and a weapon shop sign flank the first two. There are no monsters or chests.
 
- **Inn price:** floor 5 = 6 gold (Brecconary), 10 = 25 (Garinham), 15 = 20 (Kol), 20 = 55 (Rimuldar), 25 = 100 (Cantlin).
- **Item merchant** (same on every floor): herb 24, fairy water 38, dragon's scale 20, fighter's ring 30.
- **Equipment merchant:** stock is rolled when you arrive; each piece separately. Chance of being in stock by floor 5 / 10 / 15 / 20 / 25:
 
| Tier | Pieces | 5 | 10 | 15 | 20 | 25 |
| --- | --- | --- | --- | --- | --- | --- |
| Low | bamboo pole, club, copper sword, clothes, leather armor, small shield | 75% | 60% | 45% | 30% | 20% |
| Middle | hand axe, broad sword, chain mail, half plate, large shield | 25% | 45% | 55% | 50% | 40% |
| High | flame sword, full plate, magic armor, silver shield | 5% | 10% | 25% | 50% | 75% |
 
  One to nine items are listed, sorted weapons, armor, shields, each by price. Erdrick's gear is never sold.
- Buying fairy water adds a note that it also harms foes in battle.
- Staying at the inn restores the castle music.
 
### Chests and loot
 
- **Throne room (3 chests):** 1-1000 gold; a bamboo pole or copper sword; and one of clothes, leather armor, fighter's ring or dragon's scale. No key, no door.
- **Random floors:** 1-5 chests on floors 1-9, 5-10 on floor 11 and up. Each chest holds 40% gold, 30% equipment, 30% an item. One chest on every floor holds the key (it counts toward the total, and is never behind the door).
- Gold by floor band (1-4 / 5-9 / 10-14 / 15-19 / 20+): 10-137, 40-295, 100-611, 200-711, 489-1000.
- Equipment: the chance of a high-tier piece is 2 / 5 / 15 / 40 / 60% by band. Erdrick's sword and armor can only appear from floor 16 (15 is a safe floor).
- Items: herb 50%, fairy water 25%, dragon's scale 12.5%, fighter's ring 12.5%.
- Weapons and armor are equipped on pickup. Rings and scales go to the inventory.
- **Automatic selling** at half the shop price (no prompt): equipment no better than what you wear, a seventh herb, a second scale or ring, or anything that does not fit. A new ring or scale with a full inventory replaces a fairy water, which is sold. When you replace a worn piece, the old one is sold too. Messages: "It was sold for N GOLD" and "Thy ITEM was sold for N GOLD" (clothes: "were sold").
- **Fighter's ring** gives +2 attack (two do not stack). The dragon's scale still gives +2 defense.
- Fixed a bug found along the way: the ring chest was storing a Cursed Belt (the wrong item code).
 
### Keys and doors
 
Every random floor has one key and one locked door, the only way into the stair room. The stair room is a corner room on the far side from where you arrive. Walking into the door uses the key; without one you hear "Thou hast not a key to use." Keys are cleared on each new floor.
 
### Floor 30: the Dragonlord
 
Floor 30 is the bottom level of Charlock Castle from the original game (map `$06`), with the Dragonlord on his throne at (16,24).
 
- You arrive at (10,28), facing up. The stairs up at (10,29) and the treasury door at (17,12) were replaced with brick in the map data.
- The Dragonlord's talk and both fights are the original ones. Monsters are the original castle group (the strongest group, also used on floors 28-29).
- The treasury has the original six chests (herbs, 500-755 gold, and two more). If you are not already wearing Erdrick's sword, one chest holds it; if you are not already wearing Erdrick's armor, another holds that. Each piece you already wear is replaced by fairy water in its chest. Wings and the cursed belt are no longer available.
- The map's opened-chest memory is cleared on arrival so earlier floors cannot hide these chests.
 
### Enemies
 
Each floor draws from one row of `EnemyGroupsTbl` (20 rows of 5 enemies, numbered from the top):
 
| Floors | Groups |
| --- | --- |
| 1-4 | 1, 2, 3, 3 |
| 6-9 | 4, 5, 20, 6 |
| 11-14 | 7, 8, 15, 9 |
| 16-19 | 10, 11, 16, 12 |
| 21-24 | 12, 13, 13, 17 |
| 26-29 | 18, 18, 19, 19 |
 
- No random fights on safe floors.
- Enemy experience and gold are the original plus 3/4 (x1.75, rounded up).
 
### Character growth
 
- **Experience needed per level:** the original table at 3/4, with no step larger than 1,500. Levels 1-14 are unchanged from the 3/4 table (level 10 = 1,500, level 14 = 5,625). From level 15 each level needs 1,500 more than the one before (level 15 = 7,125, level 20 = 14,625, level 30 = 29,625).
- **Starting strength** is rolled once per run, 5 to 10, and kept across saves. The same bonus or penalty carries through later levels.
- **Level-up gains are random:** strength, agility, max HP and max MP each gain 0-20, weighted toward the low end (average about 5.8), and at least one stat always goes up. Gains are recalculated from a 2-byte seed saved with the game, so loading gives the same stats. Total gains are capped (strength 200, the rest 230).
- Reaching levels 2-7, strength and agility gains are halved (rounded up).
- No max MP is gained until the first spell is learned (level 3). Level 3 gives at least 3 MP, the cost of Heal.
- **Top-up:** at every level that is a multiple of 3, any stat (strength, agility, max HP, max MP) that has fallen behind the original game's value for that level is raised to it.
- Level-up adds the HP and MP gains to your current HP and MP.
 
### Spells and items
 
- Removed: Radiant, Outside, Return (levels 9, 12 and 13 now teach nothing).
- MP costs: Heal 3, Hurt 2, Sleep 3, Stopspell 2, Repel 2, Healmore 8, Hurtmore 5.
- **Fairy water in battle** is thrown at the enemy for 9-16 damage (as in Dragon Warrior Randomizer). It uses up one fairy water, cannot be dodged, and works on sleeping enemies. Outside battle it still acts as repel.
- Repel and fairy water last 127 steps on random floors and show their wear-off message.
 
### Fleeing
 
The odds for the first three tries are unchanged. If three tries in the same fight have failed, the fourth always succeeds.
 
### Death
 
- Rogue: you wake in the throne room and keep half the gold (as in the original). The checkpoint and the climb start over at floor 1. Stats are recalculated from the same seed, so levels persist.
- Kaizo: see [Game modes](#game-modes).
 
## Interface changes
 
- **Command menu:** TALK, STATUS, TAKE / SPELL, ITEM (height 4 blocks).
- **Cursor wrap:** all menus wrap in all four directions (up on the top row goes to the bottom, left on the leftmost column goes to the rightmost, and the reverse). Name entry wraps too.
- Shop window is taller (9 lines) and the item shop names cover fairy water and the fighter's ring.
- The game mode window is 6 blocks tall with one blank row under KAIZO, like the other selection windows.
- After answering No to the Kaizo prompt, the name windows and the adventure log window are redrawn.
- Title menus have no message speed entry.
 
## Title screen and versioning
 
- The three copyright lines (1986 Enix, "Licensed to Nintendo", "TM Trademark to Nintendo") were removed. The last line now reads `(c) JUST_JBRUN <version>`.
- **ROGUE** is drawn in the stone logo band: right-justified, white letters with an orange edge and black outline. It is 14 sprites using tiles in a new CHR bank 4, so the CHR ROM doubled to 32 KB. The starburst effect moved to a different sprite range so ROGUE stays on top.
- The version is `<major>.<minor>.<patch> beta`. The patch number goes up with every source change. `tools/set_version.py "0.1.13 beta"` rewrites the version row in `Bank00.asm` before a build.
- Text is uppercase because the title screen's tile set has no lowercase letters. The underscore and period are tiles `$56` and `$57` of CHR bank 0 (added).
 
## Temporary debug feature
 
**Select descends one floor.** It acts as if you were standing on the down stairs (no inn-floor return prompt, throne room included). It does nothing on floor 30. This is for testing and should be removed before a release.
 
To remove: in `Bank03.asm`, put `JSR GetJoypadStatus` back at `CheckInputs` (`LCA9F`), delete `DebugJoy` and `DebugStairs` (keep the `.advance $C6F0`), and optionally delete the `RogueStairsEntry` label.
 
## Technical notes
 
### ROM layout
 
- MMC1, 16 PRG banks of 16 KB. The fixed bank (`Bank03.asm`, `$C000-$FFFF`) is physical bank 15.
- `RogueBank.asm` is PRG bank 3 (origin `$8000`). Entry points: `$8000` stairs, `$8003` chest, `$8006` growth, `$8009` loot, `$800C` open door, `$800F` forget (erase save).
- Edits to the original banks keep their sizes, because cross-bank addresses are hardcoded. `.advance` pads with zeros (BRK), so use NOPs where execution can fall through.
- Fixed-bank free space is small; larger features live in `RogueBank.asm`. In the fixed bank a block of unused Dragon Quest code at `$C288-$C528` and the old key / fairy water shop and search/door code were reused.
 
### Memory
 
| Address | Use |
| --- | --- |
| `$7000-$7603` | Current floor map (cart RAM) |
| `$6C00-$6DAD` | Maze generation variables and row tables |
| `$6B00-$6B32` | Inn floor NPC table, item list, equipment stock |
| `$6B33-$6B3D`, `$6B3E-$6B46` | Loot and key / door variables |
| `$6AD0` | Run strength roll (saved) |
| `$6AD1` | Checkpoint (saved) |
| `$6AD2-$6AD3` | Growth seed (saved) |
| `$6AD4-$6AD7` | Accumulated stat gains |
| `$6AE0` | Floor number |
| `$6AE2` | Failed run attempts in the current fight |
| `$6505` | Shop item marker and window flag (reused) |
| `MessageSpeed` (`$E5`) | Game mode: 0 = Rogue, `MSG_KAIZO` (4) = Kaizo |
 
### Save data
 
Spare bytes of the existing save record hold the run strength (byte 26), growth seed (27-28) and checkpoint (29). Old saves read as "none" and roll fresh values.
 
### Pitfalls found
 
- `INV_*` defines are description codes; `ITM_*` defines are the values stored in the inventory (`AddInvItem` and `RemoveInvItem` take `ITM_*`).
- Never call `LoadStats` while bank 3 is mapped: it reads bonus tables from bank 0.
- From `DirectionBlocked` use `JSR ResumeGamePlay` then `JMP GameEngineLoop`. A plain `JMP ResumeGamePlay` crashes.
- Dialog routines clobber some zero-page variables. Use cart RAM for markers that must survive a dialog.
- `RemoveWindow(WND_DIALOG)` blanks a rectangle without redrawing windows beneath it.
- Taken-chest memory (`TrsrXPos`) is position-only and holds eight entries; random floors remove chests from the map instead.
 
## Version history
 
| Version | Change |
| --- | --- |
| 0.1.0 | Baseline: everything above except the entries below |
| 0.1.1 | Adventure log window redrawn after declining Kaizo |
| 0.1.2-0.1.4 | Fairy water shop note ("This item may also harm foes in battle.") |
| 0.1.5 | Select descends a floor (temporary debug) |
| 0.1.6 | Floor 30 added: the Dragonlord's floor |
| 0.1.7 | Treasury chests give fairy water instead of wings and a cursed belt |
| 0.1.8 | Stat top-up every third level |
| 0.1.9 | No level needs more than 1,500 exp over the one before |
| 0.1.10 | Running away always works on the fourth try |
| 0.1.11 | Spell costs changed |
| 0.1.12 | Game mode window trimmed |
 
## Known limitations and open items
 
- **After the Dragonlord:** the original ending is still in place. You return to the overworld at Charlock's gate and must walk to Tantegel and talk to the king for the credits. Going up into the throne room treats floor 30 as a safe floor, and its stairs lead back to the Dragonlord floor. The checkpoint and Kaizo save are not cleared on victory.
- Princess Gwaelin's dialog is still the original.
- The king's talk after the intro, the death line ("I will give thee another chance") and the Imperial Scroll text are still the original wording, which does not suit Kaizo.
- Title screen text is uppercase only.
- The "no random fights on floor 30" rule only applies to random floors; floor 30 uses the original castle encounters.
