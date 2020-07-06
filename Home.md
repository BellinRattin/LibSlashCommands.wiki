## What is LibSlashCommands
LibSlashCommands is a small library for World of Warcraft.  
The aim for this library is to simplify (or even trivialize) the creation of slash commands.   
The library audience target is AddOn developers.  

***

### Quick Start
Bootstrap `LibStub` and `LibSlashCommands-1.0` in your addon TOC file:
```
Libs\LibStub\LibStub.lua
Libs\LibSlashCommands-1.0\LibSlashCommands-1.0.xml
```
Then in your lua file:

```
local LSC = LibStub("LibSlashCommands-1.0")
```