# PlayMakerExtensions.GetAction(*T*) Method 
 

Gets a FsmStateAction from the FsmState

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.0.239

## Syntax

**C#**<br />
``` C#
public static T GetAction<T>(
	this FsmState fs,
	<a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_self">int</a> index
)
where T : class, new()

```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/PlayMakerExtensions.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>fs</dt><dd>Type: FsmState<br />FsmState</dd><dt>index</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_self">System.Int32</a><br />index in state array</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:MSCLoader.PlayMakerExtensions.GetAction``1(HutongGames.PlayMaker.FsmState,System.Int32)"\]</dd></dl>

#### Return Value
Type: *T*<br />\[Missing <returns> documentation for "M:MSCLoader.PlayMakerExtensions.GetAction``1(HutongGames.PlayMaker.FsmState,System.Int32)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type FsmState. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods">Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_MSCLoader_PlayMakerExtensions">PlayMakerExtensions Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />