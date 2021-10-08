# Settings Class
 

Add simple settings for mods.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_self">System.Object</a><br />&nbsp;&nbsp;MSCLoader.Settings<br />
**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.0.239

## Syntax

**C#**<br />
``` C#
public class Settings
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/Settings.cs" title="View the source code">View Source</a><br />
The Settings type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_Settings__ctor">Settings(String, String, Action)</a></td><td>
Constructor for Settings</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_Settings__ctor_1">Settings(String, String, Object)</a></td><td>
Constructor for Settings</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_Settings__ctor_2">Settings(String, String, Object, Action)</a></td><td>
Constructor for Settings</td></tr></table>&nbsp;
<a href="#settings-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MSCLoader_Settings_Name">Name</a></td><td>
Visible name for your setting.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MSCLoader_Settings_Value">Value</a></td><td>
Default Value for setting.</td></tr></table>&nbsp;
<a href="#settings-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddButton">AddButton(Mod, Settings, String)</a></td><td>
Add button that can execute function.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddButton_3">AddButton(Mod, String, String, Action)</a></td><td>
Add button that can execute function.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddButton_1">AddButton(Mod, Settings, Color, Color, Color, String)</a></td><td>
Add button that can execute function.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddButton_4">AddButton(Mod, String, String, Action, Color, Color)</a></td><td>
Add button that can execute function.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddButton_2">AddButton(Mod, Settings, Color, Color, Color, Color, String)</a></td><td>
Add button that can execute function.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddCheckBox">AddCheckBox(Mod, Settings)</a></td><td>
Add checkbox to settings menu (only bool Value accepted) Can execute action when its value is changed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddCheckBox_1">AddCheckBox(Mod, Settings, String)</a></td><td>
Add checkbox to settings menu with group, only one checkbox can be set to true in this group</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddCheckBox_2">AddCheckBox(Mod, String, String, Boolean, Action)</a></td><td>
Add checkbox to settings menu Can execute action when its value is changed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddCheckBoxGroup">AddCheckBoxGroup</a></td><td>
Add checkbox group (radio buttons) to settings menu Can execute action when its value is changed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddHeader">AddHeader(Mod, String)</a></td><td>
Add Header, blue title bar that can be used to separate settings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddHeader_1">AddHeader(Mod, String, Color)</a></td><td>
Add Header, blue title bar that can be used to separate settings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddHeader_2">AddHeader(Mod, String, Color, Color)</a></td><td>
Add Header, blue title bar that can be used to separate settings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddResetButton">AddResetButton</a></td><td>
Add custom reset to default button</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddSlider">AddSlider(Mod, Settings, Int32, Int32)</a></td><td>
Add Slider, slider can execute action when its value is changed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddSlider_2">AddSlider(Mod, Settings, Single, Single)</a></td><td>
Add Slider, slider can execute action when its value is changed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddSlider_1">AddSlider(Mod, Settings, Int32, Int32, String[])</a></td><td>
Add Slider, slider can execute action when its value is changed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddSlider_3">AddSlider(Mod, Settings, Single, Single, Int32)</a></td><td>
Add Slider, slider can execute action when its value is changed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddSlider_4">AddSlider(Mod, String, String, Int32, Int32, Int32, Action, String[])</a></td><td>
Add Integer Slider to settings menu</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddSlider_5">AddSlider(Mod, String, String, Single, Single, Single, Action, Int32)</a></td><td>
Add Slider to settings menu</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddText">AddText</a></td><td>
Add just a text</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddTextBox">AddTextBox(Mod, Settings, String)</a></td><td>
Add TextBox where user can type any text</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddTextBox_1">AddTextBox(Mod, Settings, String, Color)</a></td><td>
Add TextBox where user can type any text</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddTextBox_2">AddTextBox(Mod, Settings, String, Color, ContentType)</a></td><td>
Add TextBox where user can type any text</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddTextBox_3">AddTextBox(Mod, String, String, String, String)</a></td><td>
Add TextBox where user can type any text</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddTextBox_4">AddTextBox(Mod, String, String, String, String, ContentType)</a></td><td>
Add TextBox where user can type any text</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_Get">Get</a></td><td>
Return all settings for mod.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_GetDefault">GetDefault</a></td><td>
Return all default settings for mod.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_Settings_GetValue">GetValue</a></td><td>
Get value of setting.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_HideResetAllButton">HideResetAllButton</a></td><td>
Hides "reset all settings to default" button.</td></tr></table>&nbsp;
<a href="#settings-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_MSCLoader_Settings_DoAction">DoAction</a></td><td>
Action to execute for specifed setting.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_MSCLoader_Settings_ID">ID</a></td><td>
The ID of the settings (Should only be used once in your mod).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_MSCLoader_Settings_Mod">Mod</a></td><td>
The Mod this Setting belongs to (This is set when using Add whatever).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_MSCLoader_Settings_SettingType">SettingType</a></td><td>
Type of setting.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_MSCLoader_Settings_Vals">Vals</a></td><td>
Helpful additional variables.</td></tr></table>&nbsp;
<a href="#settings-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MSCLoader">MSCLoader Namespace</a><br />