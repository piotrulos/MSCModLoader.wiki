# ShowCustomMessage(String, String, MsgBoxBtn[], MsgBoxBtn[]) Method


Show Custom message, you can create MessageBox with custom buttons using CreateMessageBoxBtn() first



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

**C#**
``` C#
public static void ShowCustomMessage(
	string message,
	string title,
	<a href="T_MSCLoader_MsgBoxBtn">MsgBoxBtn</a>[] buttons,
	<a href="T_MSCLoader_MsgBoxBtn">MsgBoxBtn</a>[] buttons2
)
```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoaderMSCLoader/ModUI.cs" title="View the source code">

View Source</a>



#### Parameters
<dl><dt>  String</dt><dd>&gt;Message content</dd><dt>  String</dt><dd>Title of message</dd><dt>  <a href="T_MSCLoader_MsgBoxBtn">MsgBoxBtn</a>[]</dt><dd>Buttons created using CreateMessageBoxBtn()</dd><dt>  <a href="T_MSCLoader_MsgBoxBtn">MsgBoxBtn</a>[]</dt><dd>A place to add "second row" of buttons.</dd></dl>

## See Also


#### Reference
<a href="T_MSCLoader_ModUI">ModUI Class</a>  
<a href="Overload_MSCLoader_ModUI_ShowCustomMessage">ShowCustomMessage Overload</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
