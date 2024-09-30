Welcome to the lancer-mini-automations wiki!

Lancer Mini Automations is a collection of automation's I've developed, modified, or collected over the course of our campaign.
Huge thanks to the Lancer community over at PILOT.NET.

# Notes on Requirements  
## Statuses
Some automations rely on existing statuses in your Foundry. All the statuses that this module uses are included in the "lancer-mini-automations-statuses" compendium pack. Feel free to import these statuses, as they are setup with the correct IDs.
I recommend using [Lancer-QoL](https://gitlab.com/csmcfarland/csm-lancer-qol), as that module allows you to make status by using items. With Lancer-QoL, you can directly import the compendium into your items and the statuses will show up in your status menu.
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
Enable to roll a specified die size at the start of each combat round, with the result being printed to a chat message.
Roll Name: The name that will appear as the title of the chat message.
Die Size: The size of the die to roll.
(WIP) Success range: The target number to consider the roll a success.

## Invasion Automations

Currently there are two automations regarding invades. 
1) Any tech attack that is tagged as an invade will inflict 2 heat on the target on a successful attack.
2) Any basic tech attack will trigger a dialog on success. This dialog will prompt the user on if they want to apply the effects of "Fragment Signal" onto the target (2 heat, impaired, slowed). 

In either case, the heat and statuses are then whispered to the GM.

Both these automations, and the whisper, can be turned off in the settings by the GM.


## Specific Systems Automations

Currently there is one system with automation. 

### Hurl Into the Duat  
<b>Note for GMs</b>: This automation requires a status with the id "duat_gate"  

This automation detects successful hits with the tech attack "Hurl Into the Duat". The automation performs the following actions:
1) Each successful hit will progressively increase a status icon for the player's mech, corresponding to each gate (1 -> 2 -> 3 -> 4 -> 1...)
2) Each successful hit will inflict the appropriate duat effect on the target (if applicable), and print a chat message with the effect.
Here are the current automated effects for each gate:  
1st - 2 Heat  
2nd - 2 Heat + Slowed + Impaired  
3rd - 2 Heat + Stunned  
4th - 2 Heat + Changes the target to be owned by the player (allowing them to "control" them). Removing control after turn end is plannned for a future update.  

## Dice Trackers
