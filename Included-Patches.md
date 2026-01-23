Welcome to the G4Patcher wiki!

We have moved the patch documentation here because it was getting a bit too large for the readme, enjoy!

# 1. Patch Documentation:

All of these have been tested on USA versions of either rom. If you use a different rom, make sure to make a safety copy before attempting to patch.

All credits for research or tutorial writeups are in the respective assembly files.

## 1.1 EV+IV Checker (HG/SS/PLAT) 

*by Kalaay*

When applied, pressing R in the summary screen will cycle through IVs, EVs and base stats.

## 1.2 Unlock FPS Setting (PLAT)

*reverse engineered by Kalaay, original implementation my Mikelan98/AdAstra*

Replaces the "Button Mode" setting with a setting to unlock your fps never/only in battle/always. Reverse engineered from Mikelan98/AdAstra's implementation for Following Platinum. Please credit them when you use this in your hack. 

Requires you to change entries 7, 19, 20 and 21 in text archive 220 to "UNLOCK FPS", "OFF", "BATTLE" and "ALWAYS"

## 1.3 QoL Items (HGSS)

*by Kalaay*

ATTENTION: this patch requires you to have an uncompressed overlay (0015)!

Repoints the `sItemFieldUseFuncs` table and adds a CI implementation for the following Items: Toggleable Repels, Portable PC, MedKit. Guide on how the code works and what you have to do to make use of it can be found [here](https://gist.github.com/KalaayPT/5e9d2309f690c810076a8e98e7368d02)

## 1.4 ButtonScript (HG/SS/PLAT)

*by Kalaay*

ATTENTION: this patch requires you to have an uncompressed overlay (0001 for HG/SS, 0005 for Plat)!

When applied, a given button (default: Start) will execute a script when pressed in the overworld. This is usually used to implement a portable PC, but can be used with other scripts as well.

You can change the button and the script in the patch before applying.

In HG/SS, the script is set to CommonScript 2072 (Script 73 in Script file 3), in Platinum it is set to CommonScript 2058 (Script 59 in Script file 211). 

Neither of these scripts exist in the base game, so you will have to create them yourself. This is intentional, so that you can write a PC script that suppresses animations when called through the button. Example for HG:
```rust
Script 73:
	MecScript 
	LockAll 
	SetVar 0x8004 255 // this will be the variable you have to check to conditionally suppress animations
	PlayFanfare 1547
	TextPlayerName 0
	Message 33
	OpenTouchScreen 
Jump Function#16
```

In particular, all the functions with the lines `FreeDoor 90` or `WaitDoor 90` will freeze your game trying to do an animation on a tile that isn't present. All calls to similar functions (15,121,122 in vanilla HG/SS) can be replaced with conditional jumps, like here:
```rust
Function 97:
	CloseMessage 
	PlayFanfare 1549 
        // add a CompareVarValue 0x8004 255 here
	Call Function#122 // change this to a CallIf LESS
	CloseTouchScreen 
	ReleaseAll 
End
```
For function 121, keep in mind that it contains a fade in and is also called quite often, so its easier to instead make a new function and call that from inside 121 conditionally:
```rust
Function 121:
	FadeScreen 6 1 0 0
	WaitFadeScreen 
        CompareVarValue 0x8004 255
	CallIf LESS Function#158
Return 

Function 158:
	FreeDoor 90
Return 
```

## 1.5 Dynamic Encounters and Weather (HG/SS/PLAT)

*by Yako*

This patch overwrites an unused scripting command allowing for dynamic encounters and weather.

- In **Platinum** the overwritten command is `DummySetWeather` (command `CMD_0x09C`).
- In **HG/SS** the overwritten command is `DummyTrainerBattle` (command `CMD_0x0DF`).
- The command uses variables defined at the top of the patch file. By default:
```
  | Variable            | Default Value | Purpose                                                                 |
  |---------------------|---------------|-------------------------------------------------------------------------|
  | `ScriptVar_Param1`  | `0x4015`      | Mode: `0` = encounters, `>=1` = weather                                 |
  | `ScriptVar_Param2`  | `0x4016`      | Encounter bank or weather type                                          |
  | `ScriptVar_Param3`  | `0x4017`      | Weather animation: `0` = skip, `1` = play (unused for encounters)       |
```

Important: In HG/SS you will need to edit the patch file to set the encounter bank.

## 1.6 Apply a Status Condition to a Pokemon in the Party from the Overworld (HG/SS/PLAT)

*by Yako*

This patch repurposes an unused scripting command to allow setting status conditions on Pokémon in the party from the overworld.

- **Platinum**: The unused command is `DummyUnderground` or `CMD_335`. This command is actually used once in the game, so it will need to be removed from the script it is used in. 
- **HeartGold/SoulSilver**: The unused command is `CMD_228 [2B]`. The two-byte parameter is required for DSPRE but unused.

The command uses the following variables:
- `0x8004`: Stores the party slot.
- `0x8005`: Stores the status condition.

The command will:
- Apply the specified status condition to the Pokémon in the given party slot.
- **Not** apply status to Pokémon already affected by a status condition.
- **Not** avoid burning Fire-types or poisoning Poison-types. Additional scripting is required to prevent these cases if needed.

| Status Condition            | Value     |  Decimal  |
|-----------------------------|-----------|-----------|
| NONE                        |  0        |         0 |
| SLEEP_COUNTER_0             | (1 << 0)  |         1 |
| SLEEP_COUNTER_1             | (1 << 1)  |         2 |
| SLEEP_COUNTER_2             | (1 << 2)  |         4 |
| POISON                      | (1 << 3)  |         8 |
| BURN                        | (1 << 4)  |        16 |
| FREEZE                      | (1 << 5)  |        32 |
| PARALYSIS                   | (1 << 6)  |        64 |
| TOXIC                       | (1 << 7)  |       128 |
| TOXIC_COUNTER_0             | (1 << 8)  |       256 |
| TOXIC_COUNTER_1             | (1 << 9)  |       512 |
| TOXIC_COUNTER_2             | (1 << 10) |      1024 |
| TOXIC_COUNTER_3             | (1 << 11) |      2048 |

## 1.7 Preventing the player from using items in trainer battles (PLAT)

*by Yako*

This patch will prevent the player from using any items from the bag in a trainer battle.
The message shown will be the same as when you try to use items in a link battle.

## 1.8 AI Item use fix (PLAT)

*by Yako*

Have you ever noticed that the AI uses items in battle in a weird way? This is actually because the AI routine that is supposed to determine what item a trainer should use is bugged.
Under certain (common) conditions, the AI will use up all of its items at once. This patch fixes that bug.

## 1.9 Force wild encounters to be shiny (PLAT)

*by Yako*

When a certain flag is set (Flag 2570 by default), this patch will force all wild encounters to be shiny, regardless of the player's ID or SID.
You can change the flag in the patch file before applying.

## 1.10 Level Caps (HGSS/PLAT)

*by Memory5ty7/Kalaay*

A certain variable (default: 0x4026 in PLAT, 0x4156 in HGSS) dictates if Pokémon can gain EXP. If the Pokémon's level is higher than the cap it won't gain any EXP anymore. (The Daycare is an exception to this).

Note for HGSS: when trying to apply a rare candy at level cap, the level doesnt increase but the candy gets used anyways. Make sure to consider that.

## 1.11 Rare Candy Chaining (HG/SS/PLAT)

*by Yako, Kalaay, Mixone*

Keeps the party menu open after using a Rare Candy, allowing you to use multiple Rare Candies in a row without having to select the item from the bag again.
For technical reasons, we have to return to the bag after a Pokémon evolves.

## 1.12 Edge Pokemon XP Command (HG/SS/PLAT)

*by Kalaay*

Replaces an unused script command (229 in HGSS, 462 in PLAT) to set all of the party pokemon's XP to be 1 away from the next level.

## 1.13 Forgettable HMs (HG/SS/PLAT)

*research by AdAstra*

ATTENTION: this patch requires you to have an uncompressed overlay (0008 for HG/SS, 0013 for Plat)!

Allows you to overwrite HMs at any point. Make sure to not let players softlock themselves where applicable.

## 1.14 Infinite TMs (HG/SS/PLAT)

*HexEdit by Drayano, research by Mikelan98, NextWorld, BagBoy*

ATTENTION: this patch requires you to have an uncompressed overlay (0084 for HG/SS, 0015 for Plat)!

Removes item counts for TMs and makes them infinite.

## 1.15 Instant Party Healing (HG/SS/PLAT)

*research by Yako*

Removes the health bar animation when using healing items in the party menu.

## 1.16 Dry Skin AI Fix (PLAT)

*research by Memory5ty7*

ATTENTION: this patch requires you to have an uncompressed overlay (0015)!

Fixes an AI bug in Platinum, where the AI would not see water-type immunity from the Dry Skin ability, making many mons spam water moves into Dry Skin mons.

## 1.17 Instant PokeRadar Recharge (PLAT)

*research by BagBoy and Mikelan98*

self explanatory. 

## 1.18 Vs. Seeker QoL (PLAT)

*research by BagBoy*

ATTENTION: this patch requires you to have an uncompressed overlay (0005)!

Makes the charging instant and makes the chance to find trainers 100%.

## 1.19 Toggle Repel (HGSS)

*by Kalaay*

Adds the ability to toggle repels by changing a Flag (default: 0x416F), while keeping normal repels intact when the toggle repel is not in use

## 1.20 Fly Always

*by Kalaay*

If player is legally able to use fly (has HM02, has cobble badge, is on a map where fly is allowed), all Pokémon have fly in their context menu and fly can be freely used. 

If the selected Pokémon knows fly, everything works like normal.

If the selected Pokémon doesnt know fly, shows Staravia sprite+cry instead.

## 1.21 Remove Surf and Waterfall checks

part of the "you dont need to teach HMs" setup, removes hardcoded checks to be able to use waterfall/surf without having the moves taught. needs to be used in conjunction with the related script and text edits ("player used x!").

(more to come)

