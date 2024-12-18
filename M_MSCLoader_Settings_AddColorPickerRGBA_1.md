# AddColorPickerRGBA(String, String, Color32, Action, Boolean) Method


Add Color Picker with RGBA sliders



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

**C#**
``` C#
public static <a href="T_MSCLoader_SettingsColorPicker">SettingsColorPicker</a> AddColorPickerRGBA(
	string settingID,
	string name,
	Color32 defaultColor,
	Action OnColorChanged = null,
	bool visibleByDefault = true
)
```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoaderMSCLoader/Settings.cs" title="View the source code">

View Source</a>



#### Parameters
<dl><dt>  String</dt><dd>unique settings ID</dd><dt>  String</dt><dd>Title of color picker</dd><dt>  Color32</dt><dd>Default selected color</dd><dt>  Action  (Optional)</dt><dd>Action on color changed</dd><dt>  Boolean  (Optional)</dt><dd>Visible by default (default=true)</dd></dl>

#### Return Value
<a href="T_MSCLoader_SettingsColorPicker">SettingsColorPicker</a>  
SettingsColorPicker

## See Also


#### Reference
<a href="T_MSCLoader_Settings">Settings Class</a>  
<a href="Overload_MSCLoader_Settings_AddColorPickerRGBA">AddColorPickerRGBA Overload</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
