# Settings.AddColorPickerRGBA Method (String, String, Color32, Action, Boolean)
 

Add Color Picker with RGBA sliders

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

## Syntax

**C#**<br />
``` C#
public static <a href="T_MSCLoader_SettingsColorPicker">SettingsColorPicker</a> AddColorPickerRGBA(
	string settingID,
	string name,
	Color32 defaultColor,
	Action OnColorChanged = null,
	bool visibleByDefault = true
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/Settings.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>settingID</dt><dd>Type: System.String<br />unique settings ID</dd><dt>name</dt><dd>Type: System.String<br />Title of color picker</dd><dt>defaultColor</dt><dd>Type: Color32<br />Default selected color</dd><dt>OnColorChanged (Optional)</dt><dd>Type: System.Action<br />Action on color changed</dd><dt>visibleByDefault (Optional)</dt><dd>Type: System.Boolean<br />Visible by default (default=true)</dd></dl>

#### Return Value
Type: <a href="T_MSCLoader_SettingsColorPicker">SettingsColorPicker</a><br />SettingsColorPicker

## See Also


#### Reference
<a href="T_MSCLoader_Settings">Settings Class</a><br /><a href="Overload_MSCLoader_Settings_AddColorPickerRGBA">AddColorPickerRGBA Overload</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />