# FsmInject(GameObject, String, Action) Method
<blockquote><strong>Please use the other FsmInject extension</strong></blockquote>




FSM Inject as extension (same as old FsmHook.FsmInject)



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.4.0.388

**C#**
``` C#
[ObsoleteAttribute("Please use the other FsmInject extension", true)]
public static void FsmInject(
	this GameObject gameObject,
	string stateName,
	Action hook
)
```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoader/PlayMakerExtensions.cs" title="View the source code">

View Source</a>



#### Parameters
<dl><dt>  GameObject</dt><dd>GameObject where to hook</dd><dt>  String</dt><dd>Name of the state</dd><dt>  Action</dt><dd>Your function to hook</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type GameObject. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">

Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">

Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_MSCLoader_PlayMakerExtensions">PlayMakerExtensions Class</a>  
<a href="Overload_MSCLoader_PlayMakerExtensions_FsmInject">FsmInject Overload</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
