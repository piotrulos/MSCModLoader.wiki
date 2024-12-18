# CreateMessageBoxBtn(String, Action, Color32, Color32, Boolean) Method


Create Message Box Button for ShowCustomMessage(...);



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

**C#**
``` C#
public static <a href="T_MSCLoader_MsgBoxBtn">MsgBoxBtn</a> CreateMessageBoxBtn(
	string ButtonText,
	Action ifClicked,
	Color32 BackgroundColor,
	Color32 TextColor,
	bool noClosing = false
)
```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoaderMSCLoader/ModUI.cs" title="View the source code">

View Source</a>



#### Parameters
<dl><dt>  String</dt><dd>Text on the Button</dd><dt>  Action</dt><dd>Action if button was clicked (leave null for just closing message box)</dd><dt>  Color32</dt><dd>Button background color</dd><dt>  Color32</dt><dd>Text color</dd><dt>  Boolean  (Optional)</dt><dd>Don't close MessageBox when action is triggered</dd></dl>

#### Return Value
<a href="T_MSCLoader_MsgBoxBtn">MsgBoxBtn</a>  
MsgBoxBtn

## See Also


#### Reference
<a href="T_MSCLoader_ModUI">ModUI Class</a>  
<a href="Overload_MSCLoader_ModUI_CreateMessageBoxBtn">CreateMessageBoxBtn Overload</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
