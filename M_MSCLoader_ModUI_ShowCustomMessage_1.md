# ModUI.ShowCustomMessage Method (String, String, MsgBoxBtn[], MsgBoxBtn[])
 

Show Custom message, you can create MessageBox with custom buttons using CreateMessageBoxBtn() first

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.11.286

## Syntax

**C#**<br />
``` C#
public static void ShowCustomMessage(
	string message,
	string title,
	<a href="T_MSCLoader_MsgBoxBtn">MsgBoxBtn</a>[] buttons,
	<a href="T_MSCLoader_MsgBoxBtn">MsgBoxBtn</a>[] buttons2
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/ModUI.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: System.String<br />>Message content</dd><dt>title</dt><dd>Type: System.String<br />Title of message</dd><dt>buttons</dt><dd>Type: <a href="T_MSCLoader_MsgBoxBtn">MSCLoader.MsgBoxBtn</a>[]<br />Buttons created using CreateMessageBoxBtn()</dd><dt>buttons2</dt><dd>Type: <a href="T_MSCLoader_MsgBoxBtn">MSCLoader.MsgBoxBtn</a>[]<br />A place to add "second row" of buttons.</dd></dl>

## See Also


#### Reference
<a href="T_MSCLoader_ModUI">ModUI Class</a><br /><a href="Overload_MSCLoader_ModUI_ShowCustomMessage">ShowCustomMessage Overload</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />