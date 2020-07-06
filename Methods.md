## NewSlashCommand or NewSC
Method to create a new Slash Command object.  
All arguments are optional and can be added with the object methods later.

`:NewSlashCommand([identifier,] [alias,] [arguments,] [noArgument,] [wrongArgument])`  
`:NewSC([identifier,] [alias,] [arguments,] [noArgument,] [wrongArgument])`

arguments:
|argument|type|optional|
|---|---|---|
|identifier|string|optional|
|alias|string or table of strings|optional|
|argumets|string or table of couple string-function|optional|
|noArgument|function|optional|
|wrongArgument|function|optional|

return:
* a SlashCommand object

## NewSimpeSlashCommand
Semplified version, for a simple command that do one thing. 

NewSimpeSlashCommand([identifier,] alias, handler)

arguments:
|argument|type|optional|description|
|---|---|---|---|
|identifier|string|optional|unique name|
|alias|string or table of strings| - |the command itself|
|handler|function| - |the function that do things|

return:
* nothing


## :AddIdentifier(identifier)
SlashCommand:AddIdentifier(identifier)

## AddAlias

## AddArgument

## AddNoArgument

## AddWrongArgument

## Done

function SlashCommand:AddAlias(alias)
function SlashCommand:AddArgument(argument, handler)
function SlashCommand:AddNoArgument(handler)
function SlashCommand:AddWrongArgument(handler)

function SlashCommand:Done()





**with library**
```
local LSC = LibStub("LibSlashCommands-1.0")
LSC:NewSimpeSlashCommand({"exa","example"}, function() -- do something end)
LSC:NewSimpeSlashCommand({"oth","other"}, function() --do something else end)
```
**without library**
```
SLASH_EXAMPLE1, SLASH_EXAMPLE2 = '/exa', '/example'
function SlashCmdList.EXAMPLE(msg, editBox)
    -- do something
end

SLASH_OTHER1, SLASH_OTHER2 = '/oth', '/other'
function SlashCmdList.OTHER(msg, editBox)
    -- do something else
end
```