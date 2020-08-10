***
**NewSimpleSlashCommand or NewSimple**  
for when you need the slash command to do one easy task


ONE COMMANDS  
`/testaddon`

```
local LSC = LibStub("LibSlashCommands")
LSC:NewSimpeSlashCommand("/testaddon", function() --do stuff here-- end)
```


TWO COMMANDS  THAT DO DIFFERENT THINGS  
`/testaddonstart  and /testaddonstop `

```
local LSC = LibStub("LibSlashCommands")

local funcion handlerStart()
	-- do_stuff_here
end

LSC:NewSimpeSlashCommand("/testaddonstart", handlerStart, "ADDONNAME_START")
LSC:NewSimpeSlashCommand("/testaddonstop", function() --do_stuff_here end, "ADDONNAME_STOP")
```

***

**NewSlashCommand or New**  
More structured command, for when you need the slash command to do complex things with multiple arguments
```
local LSC = LibStub("LibSlashCommands")

local description = {
    identifier = "TEstAddon",
    aliases = "testaddon",
    arguments = {
        one = function(others) --do_stuff_here end,
        two = function(others) --do_stuff_here end,
    },
    noArgument = function(others) --do_stuff_here end,
    wrongArgument = function(others) --do_stuff_here end,
    handler = function(others) --do_stuff_here end,
}
LSC:NewSlashCommand(description)
```