# ModConsole.Log Method (IList, Boolean)
 

Logs a list (and optionally its elements) to the ModConsole and output_log.txt

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.0.239

## Syntax

**C#**<br />
``` C#
public static void Log(
	<a href="https://docs.microsoft.com/dotnet/api/system.collections.ilist" target="_self">IList</a> list,
	<a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_self">bool</a> printAllElements = true
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/ModConsole.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>list</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.ilist" target="_self">System.Collections.IList</a><br />List to print.</dd><dt>printAllElements (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_self">System.Boolean</a><br />(Optional) Should it log all elements of the list/array or should it only log the list/array itself. (default: true)</dd></dl>

## See Also


#### Reference
<a href="T_MSCLoader_ModConsole">ModConsole Class</a><br /><a href="Overload_MSCLoader_ModConsole_Log">Log Overload</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />