# PlayMakerExtensions.GetVariable(*T*) Method 
 

Get a variable of specified type and name.

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.0.239

## Syntax

**C#**<br />
``` C#
public static T GetVariable<T>(
	this PlayMakerFSM pm,
	<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">string</a> ID
)
where T : new()

```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/PlayMakerExtensions.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>pm</dt><dd>Type: PlayMakerFSM<br />PlayMakerFSM</dd><dt>ID</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">System.String</a><br />Name of the variable to find.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of variable to get.</dd></dl>

#### Return Value
Type: *T*<br />PlayMaker variable

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type PlayMakerFSM. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods">Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_MSCLoader_PlayMakerExtensions">PlayMakerExtensions Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />