# FsmInject(GameObject, String, String, Action, Boolean, Int32, Boolean) Method


Insert custom Action to the Playmaker



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

**C#**
``` C#
public static bool FsmInject(
	this GameObject go,
	string playmakerName,
	string stateName,
	Action hook,
	bool everyFrame = false,
	int index = -1,
	bool replace = false
)
```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoaderMSCLoader/PlayMakerExtensions.cs" title="View the source code">

View Source</a>



#### Parameters
<dl><dt>  GameObject</dt><dd>Owner gameobject</dd><dt>  String</dt><dd>Target Playmaker name</dd><dt>  String</dt><dd>Target state name</dd><dt>  Action</dt><dd>Action callback</dd><dt>  Boolean  (Optional)</dt><dd>Execute this function every frame while the state is active</dd><dt>  Int32  (Optional)</dt><dd>The index where to insert the action</dd><dt>  Boolean  (Optional)</dt><dd>If true, replaces the action at specified index, otherwise inserts it.</dd></dl>

#### Return Value
Boolean  
Whether the injection was successful

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type GameObject. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">

Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">

Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_MSCLoader_PlayMakerExtensions">PlayMakerExtensions Class</a>  
<a href="Overload_MSCLoader_PlayMakerExtensions_FsmInject">FsmInject Overload</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
