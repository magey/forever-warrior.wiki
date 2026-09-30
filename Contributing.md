## How to contribute combat logs for attack table analysis

* Find the fastest and lowest-level weapon of the type you intend to use to maximize the number of hits and not kill the mobs too fast. If you don't need a specific weapon type then a a fast low-damage dagger like a Poniard works best
* Only attack with a single weapon - no dual wielding. We want to be able to aggregate many logs together
* Make sure your weapon skill is maxed out on the weapon type you plan to use
* Take careful note of your crit%, hit%, AP, and weapon skill bonuses from gear and/or talents
* Make sure `Advanced Combat Logging` is enabled in the client options
* Activate combat log recording by typing `/combatlog`. This will print out a message like `Combat being logged to Logs\WoWCombatLog.txt`. Note that you can toggle the logging off by typing `/combatlog` again. This is useful if you want to take a break and go do other stuff or do something that you don't want to taint the logged hits
* Go hit some mobs that fit the level you want to test. For a more efficient use of your time it's recommended to not actually kill the mob but reset it every time it's about to die
* Make sure you don't have any temporary buffs that increase crit or hit (+crit% / +agi / +hit% / etc.) and if someone buffs you click them off
* *DO NOT* attack mobs below level 10; they have a modifier that reduces their total avoidance based on their level.
* It's OK to use skills or attacks which cause the mob to be unable to parry/dodge/block, like stuns/incapacitates/etc. we can filter out these time segments using aura applied/removed messages
* It's OK and even encouraged to use special attacks or spells; we can filter all that out and extract just the white hits from the combat log, and even do analysis on the special attacks themselves
* When you're done recording post the log [here](https://github.com/magey/forever-warrior/discussions) along with:
  * Your level
  * In-game character name
  * Weapon type and speed
  * Your base crit and your aura crit. Base crit is your crit chance without talents or gear, and aura crit is crit chance from talents (e.g. Cruelty) and +crit% on gear or consumables. Note that crit from agility doesn't count as aura crit - that gets added to your base crit
  * Hit chance, AP, weapon skill
  * The name of the mob(s) you attacked and their levels

## General notes

* Take talents which increase your avoidance so you can last longer before you have to reset a mob
* If you can get any consumables that increase your HP or avoidance or give you HP/5 also do that (e.g. Troll's Blood Potion)

### Warrior
* This goes without saying but stay in Defensive Stance, use Demoralizing Shout, use Shield Block on cooldown and if possible use a Troll's Blood Potion to maximize your uptime

### Rogue
* Keep Slice & Dice up as it's a big boost to maximize the number of hits

### Paladin
* Use Seal of the Crusader to increase the number of hits
