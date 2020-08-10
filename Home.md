## What is LibSlashCommands
LibSlashCommands is a small library for World of Warcraft.  
The aim for this library is to simplify (or even trivialize) the creation of slash commands.   
The library audience target is AddOn developers.  

***

### Quick Start
Bootstrap `LibStub` and `LibSlashCommands` in your addon TOC file:
```
Libs\LibStub\LibStub.lua
Libs\LibSlashCommands\LibSlashCommands.xml
```
Then in your lua file:

```
local LSC = LibStub("LibSlashCommands")

-- write a definition for the command
local definition = {
    identifier = --something_here,
    aliases = --something_here,
    arguments = {--something_here},
    wrongArgument = --something_here,
    noArgument = --something_here,
    handler = --something_here,
}
--and create a new slash command
LSC:NewSlashCommand(definition)

