***
**NewSimpleSlashCommand**  
for when you need the slash command to do one easy task


ONE COMMANDS  
`/testaddon`

```
local LSC = LibStub("LibSlashCommands-1.0")
LSC:NewSimpeSlashCommand(/testaddon", function() --do stuff here-- end)
```


ONE COMMAND WITH TWO ALIASES  
`/testaddon or /testadd`
```
local LSC = LibStub("LibSlashCommands-1.0")

local funcion handler()
	-- do stuff here
end
LSC:NewSimpeSlashCommand({"/testaddon","/testadd"}, handler)
```


TWO COMMANDS (ONE WITH TWO ALIASES) THAT DO DIFFERENT THINGS  
`/testaddonstart (or /tastart) and /testaddonstop `

```
local LSC = LibStub("LibSlashCommands-1.0")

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
local LSC = LibStub("LibSlashCommands-1.0")

local handler_one(msg, editBox)
	-- do stuff here
end
local handler_two(msg, editBox)
	-- do stuff here
end
local handler_no(msg, editBox)
	-- do stuff here
end
local handler_wrong(msg, editBox)
	-- do stuff here
end

local sc = LSC:NewSlashCommand()
sc:AddIdentifier("TestAddon") 		-- unique identifier of the slash command
sc:AddAlias("/testaddon")		-- the command itself
sc:AddArgument("one", handler_one)	-- add an argument to the command (i.e /testaddon one)
sc:AddArgument("two", handler_two)	-- add another argument           (i.e /testaddon two)
sc:AddNoArgument(handler_no)		-- for when the command is called without arguments
sc:AddWrongArgument(handler_wrong)      -- for when the command is called with an argument that does not exist
sc:Done()				-- all done! 
```