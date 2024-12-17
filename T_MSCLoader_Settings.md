# Settings Class
 

Add simple settings for mods.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;MSCLoader.Settings<br />
**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

## Syntax

**C#**<br />
``` C#
public class Settings
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/Settings.cs" title="View the source code">View Source</a><br />
The Settings type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_Settings__ctor">Settings(String, String, Action)</a></td><td> **Obsolete. **
Constructor for Settings</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_Settings__ctor_1">Settings(String, String, Object)</a></td><td> **Obsolete. **
Constructor for Settings</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_Settings__ctor_2">Settings(String, String, Object, Action)</a></td><td> **Obsolete. **
Constructor for Settings</td></tr></table>&nbsp;
<a href="#settings-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MSCLoader_Settings_Name">Name</a></td><td>
Visible name for your setting.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_MSCLoader_Settings_Value">Value</a></td><td>
Default Value for setting.</td></tr></table>&nbsp;
<a href="#settings-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddButton_1">AddButton(String, Action, Boolean)</a></td><td>
Add button that can execute function.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddButton">AddButton(String, Action, SettingsButton.ButtonIcon, Boolean)</a></td><td>
Add button that can execute function.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddButton_5">AddButton(String, Action, Texture2D, Boolean)</a></td><td>
Add button that can execute function.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddButton_3">AddButton(String, Action, Color, Color, Boolean)</a></td><td>
Add button that can execute function.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddButton_2">AddButton(String, Action, Color, Color, SettingsButton.ButtonIcon, Boolean)</a></td><td>
Add button that can execute function.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddButton_4">AddButton(String, Action, Color, Color, Texture2D, Boolean)</a></td><td>
Add button that can execute function.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddCheckBox">AddCheckBox</a></td><td>
Add checkbox to settings menu Can execute action when its value is changed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddCheckBoxGroup">AddCheckBoxGroup</a></td><td>
Add checkbox group (radio buttons) to settings menu Can execute action when its value is changed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddColorPickerRGB">AddColorPickerRGB(String, String, Action, Boolean)</a></td><td>
Add Color Picker with RGB sliders</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddColorPickerRGB_1">AddColorPickerRGB(String, String, Color32, Action, Boolean)</a></td><td>
Add Color Picker with RGB sliders</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddColorPickerRGBA">AddColorPickerRGBA(String, String, Action, Boolean)</a></td><td>
Add Color Picker with RGBA sliders</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddColorPickerRGBA_1">AddColorPickerRGBA(String, String, Color32, Action, Boolean)</a></td><td>
Add Color Picker with RGBA sliders</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddDropDownList">AddDropDownList</a></td><td>
Add DropDown List</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddHeader">AddHeader(String, Boolean, Boolean)</a></td><td>
Add Header, header groups settings together</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddHeader_1">AddHeader(String, Color, Boolean, Boolean)</a></td><td>
Add Header, header groups settings together</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddHeader_2">AddHeader(String, Color, Color, Boolean, Boolean)</a></td><td>
Add Header, header groups settings together</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddResetButton">AddResetButton</a></td><td>
Add custom reset to default button</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddSaveResetButton">AddSaveResetButton</a></td><td>
Add Reset button to reset your mod's save file (only works when using unified save system)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddSlider">AddSlider(String, String, Int32, Int32, Int32, Action, String[], Boolean)</a></td><td>
Add Integer Slider to settings menu</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddSlider_1">AddSlider(String, String, Single, Single, Single, Action, Int32, Boolean)</a></td><td>
Add Slider to settings menu</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddText">AddText</a></td><td>
Add just a text</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddTextBox">AddTextBox(String, String, String, String, Boolean)</a></td><td>
Add TextBox where user can type any text</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_AddTextBox_1">AddTextBox(String, String, String, String, ContentType, Boolean)</a></td><td>
Add TextBox where user can type any text</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_Settings_GetValue">GetValue</a></td><td> **Obsolete. **
Get value of setting.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_Settings_HideResetAllButton">HideResetAllButton</a></td><td>
Hides "reset all settings to default" button.</td></tr></table>&nbsp;
<a href="#settings-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_MSCLoader_Settings_DoAction">DoAction</a></td><td>
Action to execute for specifed setting.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_MSCLoader_Settings_ID">ID</a></td><td>
The ID of the settings (Should only be used once in your mod).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_MSCLoader_Settings_Mod">Mod</a></td><td>
The Mod this Setting belongs to (This is set when using Add whatever).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_MSCLoader_Settings_Vals">Vals</a></td><td>
Helpful additional variables.</td></tr></table>&nbsp;
<a href="#settings-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MSCLoader">MSCLoader Namespace</a><br />