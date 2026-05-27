 # Damage Log (Xeno)

Personal fork of [cs96and/FoundryVTT-damage-log](https://codeberg.org/cs96and/FoundryVTT-damage-log) for Xeno's campaign. On top of upstream, this fork adds damage-type detection from chat rolls (dnd5e v3+, midi-qol, generic) and homebrew Endurance / Soulstrike item mechanics with undo/redo.

Damage Log is a FoundryVTT module that monitors for changes to characters' health, and displays those changes in a separate chatlog tab.  Changes can be easily be undone, or re-applied using the chat card's right-click menu.

![](images/damage-log.gif)

## Features
* Creates a separate "Damage Log" chat tab.  Whenever an actor takes damage or receives healing, a message containing the HP changes is added to the tab.
* The extra tab can be disabled, in which case the messages go to the normal chatlog.
* Damage can easily be reverted or re-applied using the message's right click menu.
* By default, only the GM can see the damage log.  The GM can optionally let players see the damage log for actors they are permissioned for (the minimum permission level is configurable, and defaults to "owner").
* The GM can also let players see limited damage info for all actors (i.e. the amount of damage taken, but not the old and new HP values).
* Works with [Ready Set Roll](https://foundryvtt.com/packages/ready-set-roll-5e/), [Midi QoL](https://foundryvtt.com/packages/midi-qol/), and probably works with other dice rolling modules too.

## System Compatibility
Damage Log is currently compatible with the following systems.
* 3DeT Victory (`tresdetv`)
* Achtung! Cthulhu 2d20 (`ac2d20`)
* Age of Sigmar: Soulbound (`age-of-sigmar-soulbound`)
* Call of Cthulhu 7th edition (`CoC7`)
* Cy_Borg (`cy-borg`)
* Daggerheart (`daggerheart`)
* Dragonbane / Drakar & Demoner (`dragonbane`)
* Dungeons & Dragons v3.5 (`D35E`)
* Dungeons & Dragons 5th Edition (`dnd5e`)
* Fallout: The Rollplaying Game (`fallout`)
* Fantastic Depths (`fantastic-depths`)
* GURPS 4th Edition Game Aid (Unofficial) (`gurps`)
* Level Up: Advanced 5th Edition (`a5e`)
* Mothership (`mosh`)
* Nimble v2 (`nimble`)
* Pathfinder 1st Edition (`pf1`)
* Pathfinder 2nd Edition (`pf2e`)
* Pirate Borg (`pirateborg`)
* Savage Worlds Adventure Edition (`swade`)
* Shadow Of The Demon Lord (`demonlord`)
* Shadowdark (`shadowdark`)
* Simple Worldbuilding (`worldbuilding`)
* Star Wars 5e (`sw5e`)
* Starfinder 2e (`sf2e`)
* Story Shaper (`shaper`)
* Tales Of The Valiant / Black Flag Roleplaying (`black-flag`)
* Toolkit13 (13th Age Compatible) (`archmage`)
* Tormenta 20 (`tormenta20`)
* Vagabond (`vagabond`)

## Module Incompatibilities
* Damage Log used to be compatible with the [Tabbed Chatlog](https://github.com/cswendrowski/FoundryVTT-Tabbed-Chatlog) and [Customizable Chat Tabs](https://foundryvtt.com/packages/chat-tabs) modules.  As these modules are no longer compatible with the latest version of Foundry, compatibility with them has been removed.
* Damage Log is not compatible with [Simple Chat Tabs](https://github.com/mclemente/fvtt-simple-chat-tabs)

## Installation
Damage Log can be installed using the Foundry module installer.  Alternatively, you can install it using the following manifest URL...<br>
https://codeberg.org/cs96and/FoundryVTT-damage-log/releases/download/latest/module.json

## Support Me
If you find this module useful and would like to offer your support, why not buy me a coffee (or a beer)?

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/C0C057N35)
