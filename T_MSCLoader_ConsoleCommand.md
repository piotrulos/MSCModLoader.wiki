# ConsoleCommand Class


Base class for console commands



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

**C#**
``` C#
public abstract class ConsoleCommand
```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoaderMSCLoader/ConsoleCommand.cs" title="View the source code">

View Source</a>

<table><tr><td><strong>Inheritance</strong></td><td>Object  →  ConsoleCommand</td></tr>
</table>



## Properties
<table>
<tr>
<td><a href="P_MSCLoader_ConsoleCommand_Alias">Alias</a></td>
<td>Alternate command name that does the same thing. Cannot contain spaces!</td></tr>
<tr>
<td><a href="P_MSCLoader_ConsoleCommand_Help">Help</a></td>
<td>The help message that will be displayed for the command when the user types "help"</td></tr>
<tr>
<td><a href="P_MSCLoader_ConsoleCommand_Name">Name</a></td>
<td>The name of the ConsoleCommand (What the user will have to type in console to trigger the command). Cannot contain spaces!</td></tr>
<tr>
<td><a href="P_MSCLoader_ConsoleCommand_ShowInHelp">ShowInHelp</a></td>
<td>Show this command in help screen. (Default true).</td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="M_MSCLoader_ConsoleCommand_Add">Add</a></td>
<td>Adds a console command.</td></tr>
<tr>
<td><a href="M_MSCLoader_ConsoleCommand_Run">Run</a></td>
<td>The function that will get called when the command is ran.</td></tr>
</table>

## See Also


#### Reference
<a href="N_MSCLoader">MSCLoader Namespace</a>  
