# PlayMakerExtensions.FsmInject(*T*) Method (T:PlayMakerFSM, String, *T*, Int32, Boolean)
 

Insert custom Action to the Playmaker

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

## Syntax

**C#**<br />
``` C#
public static bool FsmInject<T>(
	this PlayMakerFSM fsm,
	string stateName,
	T action,
	int index = -1,
	bool replace = false
)
where T : FsmStateAction

```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/PlayMakerExtensions.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>fsm</dt><dd>Type: PlayMakerFSM<br />Target Playmaker</dd><dt>stateName</dt><dd>Type: System.String<br />Target state name</dd><dt>action</dt><dd>Type: *T*<br />Custom FsmStateAction</dd><dt>index (Optional)</dt><dd>Type: System.Int32<br />The index where to insert the action</dd><dt>replace (Optional)</dt><dd>Type: System.Boolean<br />If true, replaces the action at specified index, otherwise inserts it.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:MSCLoader.PlayMakerExtensions.FsmInject``1(PlayMakerFSM,System.String,``0,System.Int32,System.Boolean)"\]</dd></dl>

#### Return Value
Type: Boolean<br />Whether the injection was successful

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type PlayMakerFSM. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods">Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_MSCLoader_PlayMakerExtensions">PlayMakerExtensions Class</a><br /><a href="Overload_MSCLoader_PlayMakerExtensions_FsmInject">FsmInject Overload</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />