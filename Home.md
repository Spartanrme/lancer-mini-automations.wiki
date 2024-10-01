Welcome to the lancer-mini-automations wiki!

Lancer Mini Automations is a collection of automation's I've developed, modified, or collected over the course of our campaign.
Huge thanks to the Lancer community over at PILOT.NET.

# Notes on Requirements  
## Statuses
Some automations rely on existing statuses in your Foundry. All the statuses that this module uses are included in the "lancer-mini-automations-statuses" compendium pack. Feel free to import these statuses, as they are setup with the correct IDs.  
To make this easier, I recommend using [Lancer-QoL](https://gitlab.com/csmcfarland/csm-lancer-qol), as that module allows you to make status by using items. With Lancer-QoL, you can directly import the compendium into your items and the statuses will show up in your status menu.
## Modules
### FXMaster, Sequencer, Token Magic
These are used to provide the animation and effects for certain automations.
### socketlib
This assists with allowing the GM to perform certain actions when requested by player clients.
### Status Icon Counters
This module is used for various dice trackers.

# Features

## Round Start Roll
![image](https://github.com/user-attachments/assets/15beb984-fd05-4f9d-a17b-4f6fdc2d1d61)  
Enable to roll a specified die of any specified size at the start of each combat round, with the result being printed to a chat message.  
Roll Name: The name that will appear as the title of the chat message.  
Die Size: The size of the die to roll.  
(WIP) Success range: The target number to consider the roll a success.  

## Invasion Automations

Currently there are two automations regarding invades. 
1) Any tech attack that is tagged as an invade will inflict 2 heat on the target on a successful attack.  
![image](https://github.com/user-attachments/assets/393e4a75-e3db-4ea6-a0be-fe0c67e41f61)  
2) Any basic tech attack will trigger a dialog on success. This dialog will prompt the user on if they want to apply the effects of "Fragment Signal" onto the target (2 heat, impaired, slowed). 
![image](https://github.com/user-attachments/assets/e2ed9552-ea18-42cd-b231-9d53e649e2f7)  

In either case, the heat and statuses are then whispered to the GM.

Both these automations, and the whisper, can be turned off in the settings by the GM.


## Specific Systems Automations

Currently there is one system with automation. 

### Hurl Into the Duat  
<b>Note for GMs</b>: This automation requires a status with the id "duat_gate"  

This automation detects successful hits with the tech attack "Hurl Into the Duat". The automation performs the following actions:
1) Each successful hit will progressively increase a status icon for the player's mech, corresponding to each gate  
(1 -> 2 -> 3 -> 4 -> 1...)  
2) Each successful hit will inflict the appropriate duat effect on the target (if applicable), and print a chat message with the effect.  
Here are the current automated effects for each gate:  
1st - 2 Heat  
2nd - 2 Heat + Slowed + Impaired  
3rd - 2 Heat + Stunned  
4th - 2 Heat + Changes the target to be owned by the player (allowing them to "control" them). Removing control after turn end is plannned for a future update.  

## Dice Trackers/Macros
![image](https://github.com/user-attachments/assets/1c9e4889-ee05-4f42-b15d-908abbf96f4e)  
These can be found in the "lancer-mini-automations-macros"  
These are a series of macros designed to help keep track of talents and systems that use dice to track progress.

These macros will give you the appropriate status icon (if applicable) if your mech doesn't have it already. For example, running the Blademaster macro will give you a status icon to track your Blademaster dice.

### Bend Probability  
Rolls 2 d20s and outputs the Bend Probability effect to chat.

### Blademaster (Dice)  
Opens up a window that allows you increment the blademaster die (up to 3) & select which blademaster option you'd like to perform, decrements the die when you do, and outputs your selection to chat.

### Loadout (Dice)  
Decrements the loadout die. When you decrement it below 1, outputs the loadout effect to chat and resets it to 6.

### Stormbending (Dice)  
Decrements the torrent die. When you decrement it below 1, outputs the Massive Attack effect to chat and resets it to 6. Automatically rolls for the Massive Attack damage and prints what your mech's save target is.

### Iconoclast 3 (Dice)  
Opens a window that allows you to use Transmuting Spark or Memetic Spark. Using transmuting spark decrements the transcendence die unless in transcendence. Using either option gives you a target template to place (Line 3 for Transcendence, Blast 0 (for single target) for Memetic). Using memetic spark will automatically use transmuting spark afterwards to save you a click. Automatically applies damage and outputs the damage to chat for mechs targeted. Automatically increases the damage of Memetic spark depending how many undestroyed NHPs you have (it scans your mech for systems that have "NHP" in the name). Has an option for if the targets have energy resistance. Once you use either option while the die is at 1, gives your mech the transcendence status which upgrades Memetic Spark's damage.

## Other Macros  
### List NPC Reactions  
![image](https://github.com/user-attachments/assets/27268875-387c-429f-915a-972b765de63a)  
This macro examines each NPC and outputs each unique (no duplicates) reaction that includes the following keywords: "allied|ally|move"  
Holding shift will remove the keywords, returning everything.  
Prints the name of the NPC and the effect of the reaction.
If a player runs the macro, the macro looks to see if the name of the NPC matches a scanned NPC. This feature utilizes the "Scan (Journal)" macro that comes with the Lancer System. That macro makes a journal entry for each scanned NPC which is what this macro uses to tell if a NPC's reaction should be shown to a player.


### Apply Damage
![image](https://github.com/user-attachments/assets/58db8a0d-bf8d-4a79-8315-c75d70ff0996)  
![image](https://github.com/user-attachments/assets/703ac079-3dcd-4f6a-ad33-1c19a6af6d46)  
This macro is a modified version that is found on the Discord, credit goes to them. The functionality is the same, automatically extracting damage from weapon attacks and displaying a prompt for each damage found. The following modifications have been made to this community macro:  
1) If no weapon attack is found, a dialog will still prompt
2) The dialogs will appear in order they appear on the weapon card, and will indicate to the user how many windows are open.
3) A reminder not to deduce armor is included in the dialogs
4) If the macro is used on an NPC, damage-reducing reactions will be listed as helpful reminders.
5) Self-heat will not open a window. This can be changed in the settings.