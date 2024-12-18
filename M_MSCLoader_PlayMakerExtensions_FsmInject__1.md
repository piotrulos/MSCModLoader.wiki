# FsmInject&lt;T&gt;(T:PlayMakerFSM, String, T, Int32, Boolean) Method


Insert custom Action to the Playmaker



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

**C#**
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



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoaderMSCLoader/PlayMakerExtensions.cs" title="View the source code">

View Source</a>



#### Parameters
<dl><dt>  PlayMakerFSM</dt><dd>Target Playmaker</dd><dt>  String</dt><dd>Target state name</dd><dt>  T</dt><dd>Custom FsmStateAction</dd><dt>  Int32  (Optional)</dt><dd>The index where to insert the action</dd><dt>  Boolean  (Optional)</dt><dd>If true, replaces the action at specified index, otherwise inserts it.</dd></dl>

#### Type Parameters
<dl><dt /><dd>\[Missing &lt;typeparam name="T"/&gt; documentation for "M:MSCLoader.PlayMakerExtensions.FsmInject``1(PlayMakerFSM,System.String,``0,System.Int32,System.Boolean)"\]</dd></dl>

#### Return Value
Boolean  
Whether the injection was successful

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type PlayMakerFSM. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">

Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">

Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_MSCLoader_PlayMakerExtensions">PlayMakerExtensions Class</a>  
<a href="Overload_MSCLoader_PlayMakerExtensions_FsmInject">FsmInject Overload</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
