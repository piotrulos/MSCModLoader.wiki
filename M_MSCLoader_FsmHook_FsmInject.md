# FsmHook.FsmInject Method 
 

Hook to playmaker state

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.0.239

## Syntax

**C#**<br />
``` C#
public static void FsmInject(
	GameObject gameObject,
	<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">string</a> stateName,
	<a href="https://docs.microsoft.com/dotnet/api/system.action" target="_self">Action</a> hook
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/FsmHook.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>gameObject</dt><dd>Type: GameObject<br />GameObject where to hook</dd><dt>stateName</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">System.String</a><br />Name of the state</dd><dt>hook</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.action" target="_self">System.Action</a><br />Your function to hook</dd></dl>

## See Also


#### Reference
<a href="T_MSCLoader_FsmHook">FsmHook Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />