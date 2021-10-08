# PlayMakerExtensions.FsmInject Method 
 

FSM Inject as extension (same as old FsmHook.FsmInject)

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.0.239

## Syntax

**C#**<br />
``` C#
public static void FsmInject(
	this GameObject gameObject,
	<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">string</a> stateName,
	<a href="https://docs.microsoft.com/dotnet/api/system.action" target="_self">Action</a> hook
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/PlayMakerExtensions.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>gameObject</dt><dd>Type: GameObject<br />GameObject where to hook</dd><dt>stateName</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">System.String</a><br />Name of the state</dd><dt>hook</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.action" target="_self">System.Action</a><br />Your function to hook</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type GameObject. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods">Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_MSCLoader_PlayMakerExtensions">PlayMakerExtensions Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />