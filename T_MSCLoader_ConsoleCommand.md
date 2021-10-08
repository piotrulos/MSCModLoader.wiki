# ConsoleCommand Class
 

Base class for console commands


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_self">System.Object</a><br />&nbsp;&nbsp;MSCLoader.ConsoleCommand<br />
**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.0.239

## Syntax

**C#**<br />
``` C#
public abstract class ConsoleCommand
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/ConsoleCommand.cs" title="View the source code">View Source</a><br />
The ConsoleCommand type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MSCLoader_ConsoleCommand_Alias">Alias</a></td><td>
Alternate command name that does the same thing. Cannot contain spaces!</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MSCLoader_ConsoleCommand_Help">Help</a></td><td>
The help message that will be displayed for the command when the user types "help"</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MSCLoader_ConsoleCommand_Name">Name</a></td><td>
The name of the ConsoleCommand (What the user will have to type in console to trigger the command). Cannot contain spaces!</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MSCLoader_ConsoleCommand_ShowInHelp">ShowInHelp</a></td><td>
Show this command in help screen. (Default true).</td></tr></table>&nbsp;
<a href="#consolecommand-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_ConsoleCommand_Add">Add</a></td><td>
Adds a console command.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_ConsoleCommand_Run">Run</a></td><td>
The function that will get called when the command is ran.</td></tr></table>&nbsp;
<a href="#consolecommand-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MSCLoader">MSCLoader Namespace</a><br />