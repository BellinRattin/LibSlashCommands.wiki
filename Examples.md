***
**NewSimpleSlashCommand or NewSimple**  
for when you need the slash command to do one easy task


ONE COMMANDS  
`/testaddon` print in chat "Slash command created with LibSlashCommands"

```
local LSC = LibStub("LibSlashCommands")
LSC:NewSimpeSlashCommand("/testaddon", function() print("Slash command created with LibSlashCommands") end)
```


TWO COMMANDS  THAT DO DIFFERENT THINGS  
`/testaddonstart  and /testaddonstop ` start and stop a clocking "tick" every second

```
local LSC = LibStub("LibSlashCommands")

local ticker
local funcion handlerStart()
  ticker = C_Timer.NewTicker(1, print("tick"))
end

LSC:NewSimpeSlashCommand("/testaddonstart", handlerStart, "ADDONNAME_START")
LSC:NewSimpeSlashCommand("/testaddonstop", function() ticker:Cancel() end, "ADDONNAME_STOP")
```

***

**NewSlashCommand or New**  
More structured command, for when you need the slash command to do complex things with multiple arguments  
  
`/testaddon (or /ta)` will print "Slash command created with LibSlashCommands"  
`/testaddon start X (or /ta start X)` will start a clocking tick every X seconds  
`/testaddon stop (or /ta stop)` will stop the clock  
`/testaddon X Y (or /ta X Y)` will start a clocking tick every X seconds for Y times  
```
local LSC = LibStub("LibSlashCommands")

local ticker
local description = {
    identifier = "TeSTAddoN",
    aliases = {"testaddon","ta"},
    arguments = {
        start = function(others) ticker = C_Timer.NewTicker(others[1], function() print("ping") end)  end,
        stop = function(others) ticker:Cancel() end,
    },
    noArgument = function(others) C_Timer.NewTicker(others[1], function() print("ping") end, others[2]) end,
    handler = function() print("Slash command created with LibSlashCommands") end,
}
LSC:NewSlashCommand(description)
```