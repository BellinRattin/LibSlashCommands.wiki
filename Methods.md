## NewSimpeSlashCommand
Semplified version, for a simple command that do one thing. 

`:NewSimpeSlashCommand(alias, handler[,identifier])`

arguments:
|argument|type|optional|description|
|---|---|---|---|
|alias|string or table of strings| - |the command itself|
|handler|function| - |the function that do things|
|identifier|string|optional*|unique name|

\* optional for one command, needed if the addon has two or more commands


## NewSlashCommand
Method to create a new Slash Command object.  
All arguments are optional and can be added with the object methods later.

`:NewSlashCommand([identifier,] [alias,] [arguments,] [noArgument,] [wrongArgument])`  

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

### AddIdentifier
`:AddIdentifier(identifier)`  
Add the identifier to the slash command  
### AddAlias
`:AddAlias(alias)`  
Add (another) alias to the slash command
### AddArgument
`:AddArgument(argument, handler)`  
Add (another) argument and relative handler to the slash command  
### AddNoArgument
`:AddNoArgument(handler)`  
Add an handler for when the slash command is called with no arguments
### AddWrongArgument
`:AddWrongArgument(handler)`  
Add an handler for when the slash command is called with a wrong argument
### Done
`:Done()`  
All is ready, make things work. Nedd to call this again if making changes in a later date

The minimum required before `:Done()` is: 
* one `alias`
* one `argument` or one `noArgument`






