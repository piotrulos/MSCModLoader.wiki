# FsmHook.FsmInject Method 
 

**Note: This API is now obsolete.**

Hook to playmaker state

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Please use the other FsmInject override.", true)]
public static void FsmInject(
	GameObject gameObject,
	string stateName,
	Action hook
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/FsmHook.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>gameObject</dt><dd>Type: GameObject<br />GameObject where to hook</dd><dt>stateName</dt><dd>Type: System.String<br />Name of the state</dd><dt>hook</dt><dd>Type: System.Action<br />Your function to hook</dd></dl>

## See Also


#### Reference
<a href="T_MSCLoader_FsmHook">FsmHook Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />