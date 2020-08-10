## Nomenclature
***
```
/command argument other1 other2
```
***
### Identifier
An unique name for the slash command, a common convention is ADDONNAME (the name of the addon, all uppercase) if there is only one slash command, or ADDONNAME_COMMANDNAME if you have multiple commands.   
***
### Command or Alias
The command itself (i.e. **/command**) called also alias (and aliases) to indicate different words for the same command.
```
/commandA /commandB
if they do the same thing they are are aliases of eachother
if they do different things they are different commands
```
***
### Argument
The word after the command. (i.e. /command **argument**).  
***
### Other(s)
The word(s) after the argument. (i.e. /command argument **other1 other2**).  
***
### wrongArgument
Hadler for when the command is called with an argument that does not exist.
***
### noArgument
Hadler for when the command is called without arguments. 
***
### Description
A table containing all the data to create the slash command
```
definition = {
    identifier = , 
    aliases = ,
    arguments = ,
    wronArgument = ,
    noArgument = ,
}
```
```
identifier      [optional*]      (string)  
aliases		[at least one]   (string) or (list of strings). With or without the leading /.  
arguments       [optional]       (table) of key/value (string/function). The argument itself and relative handler. 
wrongArgument   [optional]       (function)  
noArgument	[optional**]     (function)   

*  needed if there are more than one slash commands in the addon
** needed if arguments table is empty

Other(s) will be passed to the handler as first argument in a table  
```