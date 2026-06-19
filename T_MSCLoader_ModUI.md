# ModUI Class


UI elements like creating Message Boxes



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.4.2.410

**C#**
``` C#
public class ModUI
```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoader/ModUI.cs" title="View the source code">

View Source</a>

<table><tr><td><strong>Inheritance</strong></td><td>Object  →  ModUI</td></tr>
</table>



## Properties
<table>
<tr>
<td><a href="P_MSCLoader_ModUI_isPopupSettingActive">isPopupSettingActive</a></td>
<td>Check if Popup Setting Window is active (cannot create new one when active)</td></tr>
<tr>
<td><a href="P_MSCLoader_ModUI_isProgressBarActive">isProgressBarActive</a></td>
<td>Check if Progress Bar is active (cannot create new one when active)</td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="M_MSCLoader_ModUI_CloseProgressBar">CloseProgressBar</a></td>
<td>Close Progress Bar after you are done</td></tr>
<tr>
<td><a href="M_MSCLoader_ModUI_CreateCanvas">CreateCanvas</a></td>
<td>Create Canvas for your UI.</td></tr>
<tr>
<td><a href="M_MSCLoader_ModUI_CreateMessageBoxBtn">CreateMessageBoxBtn(String, Action, Boolean)</a></td>
<td>Create Message Box Button for ShowCustomMessage(...);</td></tr>
<tr>
<td><a href="M_MSCLoader_ModUI_CreateMessageBoxBtn_1">CreateMessageBoxBtn(String, Action, Color32, Color32, Boolean)</a></td>
<td>Create Message Box Button for ShowCustomMessage(...);</td></tr>
<tr>
<td><a href="M_MSCLoader_ModUI_CreatePopupSetting">CreatePopupSetting</a></td>
<td>Create Popup Setting Window</td></tr>
<tr>
<td><a href="M_MSCLoader_ModUI_CreateProgressBar">CreateProgressBar</a></td>
<td>Create Custom Progress Bar</td></tr>
<tr>
<td><a href="M_MSCLoader_ModUI_ParsePopupResponse__1">ParsePopupResponse(T)</a></td>
<td>Parse popup response by deserializing it.</td></tr>
<tr>
<td><a href="M_MSCLoader_ModUI_ShowCustomMessage">ShowCustomMessage(String, String, MsgBoxBtn[])</a></td>
<td>Show Custom message, you can create MessageBox with custom buttons using CreateMessageBoxBtn() first</td></tr>
<tr>
<td><a href="M_MSCLoader_ModUI_ShowCustomMessage_1">ShowCustomMessage(String, String, MsgBoxBtn[], MsgBoxBtn[])</a></td>
<td>Show Custom message, you can create MessageBox with custom buttons using CreateMessageBoxBtn() first</td></tr>
<tr>
<td><a href="M_MSCLoader_ModUI_ShowMessage">ShowMessage(String)</a></td>
<td>Show Message Box with simple message</td></tr>
<tr>
<td><a href="M_MSCLoader_ModUI_ShowMessage_1">ShowMessage(String, String)</a></td>
<td>Show Message Box with simple message</td></tr>
<tr>
<td><a href="M_MSCLoader_ModUI_ShowYesNoMessage">ShowYesNoMessage(String, Action)</a></td>
<td>Show simple question message, and do something when user click yes.</td></tr>
<tr>
<td><a href="M_MSCLoader_ModUI_ShowYesNoMessage_1">ShowYesNoMessage(String, String, Action)</a></td>
<td>Show simple question message, and do something when user click yes.</td></tr>
<tr>
<td><a href="M_MSCLoader_ModUI_UpdateProgressBar">UpdateProgressBar</a></td>
<td>Update Progress Bar values</td></tr>
<tr>
<td><a href="M_MSCLoader_ModUI_UpdateProgressBarSetup">UpdateProgressBarSetup</a></td>
<td>Update Progress Bar Setup info without creating new progress bar (title and max value)</td></tr>
</table>

## See Also


#### Reference
<a href="N_MSCLoader">MSCLoader Namespace</a>  
