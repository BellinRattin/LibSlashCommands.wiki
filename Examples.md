***
**NewSimpleSlashCommand or NewSimple**  
for when you need the slash command to do one easy task


ONE COMMANDS  
`/testaddon`

```
local LSC = LibStub("LibSlashCommands")
LSC:NewSimpeSlashCommand("/testaddon", function() --do stuff here-- end)
```


ONE COMMAND WITH TWO ALIASES  
`/testaddon or /testadd`
```
local LSC = LibStub("LibSlashCommands")

local funcion handler()
	-- do stuff here
end
LSC:NewSimpeSlashCommand({"/testaddon","/testadd"}, handler)
```


TWO COMMANDS (ONE WITH TWO ALIASES) THAT DO DIFFERENT THINGS  
`/testaddonstart (or /tastart) and /testaddonstop `

```
local LSC = LibStub("LibSlashCommands")

local funcion handlerStart()
	-- do stuff here
end
local funcion handlerStop()
	-- do stuff here
end
LSC:NewSimpeSlashCommand({"/testaddonstart","/tastart"}, handlerStart, "ADDONNAME_START")
LSC:NewSimpeSlashCommand("/testaddonstop", handlerStop, "ADDONNAME_STOP")
```

***

**NewSlashCommand**  
More structured command, for when you need the slash command to do complex things with multiple arguments
```
local LSC = LibStub("LibSlashCommands")


local function handler_two(others)
	-- do stuff here
end
local function handler_no(msg, editBox)
	-- do stuff here
end

local description = {
["identifier"] = "TEstAddon",
["aliases"] = "testaddon",
["arguments"] = {
    ["one"] = function(others) --do_stuff_here end,
    ["two"] = handler_two,
    },
["noArgument"] = handler_no,
["wrongArgument"] = function(others) --do_stuff_here end,
}
LSC:NewSlashCommand{description}

identifier	-- [optional] unique identifier of the slash command
aliases		-- [at least one] the command itself (and it's aliases)
arguments       -- [optional] list of arguments and relative handlers
wrongArgument   -- [optional] for when the command is called with an argument that does not exist
noArgument	-- [needed/optional if arguments]for when the command is called without arguments
```