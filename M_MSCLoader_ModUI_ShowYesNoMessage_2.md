# ModUI.ShowYesNoMessage Method (String, String, Action, UnityAction)
 

Show simple question message, and do something when user click yes.

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.0.239

## Syntax

**C#**<br />
``` C#
public static void ShowYesNoMessage(
	<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">string</a> message,
	<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">string</a> title,
	<a href="https://docs.microsoft.com/dotnet/api/system.action" target="_self">Action</a> ifYes,
	UnityAction ifYesUA = null
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/ModUI.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">System.String</a><br />Message content</dd><dt>title</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">System.String</a><br />Title of message</dd><dt>ifYes</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.action" target="_self">System.Action</a><br />What to do when user click yes</dd><dt>ifYesUA (Optional)</dt><dd>Type: UnityAction<br />What to do when user click yes (UnityAction)</dd></dl>

## See Also


#### Reference
<a href="T_MSCLoader_ModUI">ModUI Class</a><br /><a href="Overload_MSCLoader_ModUI_ShowYesNoMessage">ShowYesNoMessage Overload</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />