## Nomenclature

***

```
/command argument other1 other2
```

***

### Command or Alias
The command itself (i.e. **/command**)
called also alias (and aliases) to indicate different words for the same command

```
/commandA /commandB
if they do the same thing they are are aliases of eachother
if they do different things they are different commands
```

In this library, when used as parameter of a function, is to be understood as one of two possibilities:
* string `"/command"`
* table of strings `{"/commandA","/commandB"}`  

Can be used with or without the leading /. The library will check if presents and add it otherwise.

***

### Argument
The word after the command. (i.e. /command **argument**).  
In this library, when used as parameter of a function, is to be understood as one of two possibilities:
* string `"argument"`
* table of couple argument-handler (string-function) `{{"argument1",handler1},{"argument2",handler2}}`

***

### Other(s)
The word(s) after the argument. (i.e. /command argument **other1 other2**).  
If exist(s) will be passed to the argument handler as first argument in a table
`{"argument1", "argument2"}`

***

### Identifier
An unique name for the slash command, a common convention is ADDONNAME (the name of the addon, all uppercase) if there is only one slash command, or ADDONNAME_COMMANDNAME if you have multiple commands   
In this library there are two cases:
* one slash command. In this case, if not provided, the identifier will be the addon name
* multiple slash commands. In this case the identifers are needed.  
The correct format is a string.

***
