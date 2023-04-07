# ModUI.CreateMessageBoxBtn Method (String, Action, Color32, Color32, Boolean)
 

Create Message Box Button for ShowCustomMessage(...);

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.11.286

## Syntax

**C#**<br />
``` C#
public static <a href="T_MSCLoader_MsgBoxBtn">MsgBoxBtn</a> CreateMessageBoxBtn(
	string ButtonText,
	Action ifClicked,
	Color32 BackgroundColor,
	Color32 TextColor,
	bool noClosing = false
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/ModUI.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>ButtonText</dt><dd>Type: System.String<br />Text on the Button</dd><dt>ifClicked</dt><dd>Type: System.Action<br />Action if button was clicked (leave null for just closing meesage box)</dd><dt>BackgroundColor</dt><dd>Type: Color32<br />Button background color</dd><dt>TextColor</dt><dd>Type: Color32<br />Text color</dd><dt>noClosing (Optional)</dt><dd>Type: System.Boolean<br />Don't close MessageBox when action is triggered</dd></dl>

#### Return Value
Type: <a href="T_MSCLoader_MsgBoxBtn">MsgBoxBtn</a><br />MsgBoxBtn

## See Also


#### Reference
<a href="T_MSCLoader_ModUI">ModUI Class</a><br /><a href="Overload_MSCLoader_ModUI_CreateMessageBoxBtn">CreateMessageBoxBtn Overload</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />