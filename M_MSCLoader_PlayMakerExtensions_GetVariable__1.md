# GetVariable&lt;T&gt; Method


Get a variable of specified type and name.



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.4.0.388

**C#**
``` C#
public static T GetVariable<T>(
	this PlayMakerFSM pm,
	string ID
)
where T : class, new()

```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoader/PlayMakerExtensions.cs" title="View the source code">

View Source</a>



#### Parameters
<dl><dt>  PlayMakerFSM</dt><dd>PlayMakerFSM from which to get the variable.</dd><dt>  String</dt><dd>Name of the variable to find.</dd></dl>

#### Type Parameters
<dl><dt /><dd>Type of FSM Variable to get.</dd></dl>

#### Return Value
T  
The specified variable if it is found, otherwise null.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type PlayMakerFSM. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">

Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">

Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_MSCLoader_PlayMakerExtensions">PlayMakerExtensions Class</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
