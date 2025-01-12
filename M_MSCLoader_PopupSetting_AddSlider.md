# AddSlider(String, String, Int32, Int32, Int32, String[], Action, Boolean) Method


Add Integer Slider to popup menu (int value returns on confirm)



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.3.1.346

**C#**
``` C#
public <a href="T_MSCLoader_SettingsSliderInt">SettingsSliderInt</a> AddSlider(
	string settingID,
	string name,
	int minValue,
	int maxValue,
	int value = 0,
	string[] textValues = null,
	Action onValueChanged = null,
	bool visibleByDefault = true
)
```



#### Parameters
<dl><dt>  String</dt><dd>Unique settings ID for your mod</dd><dt>  String</dt><dd>Name of the setting</dd><dt>  Int32</dt><dd>minimum int value</dd><dt>  Int32</dt><dd>maximum int value</dd><dt>  Int32  (Optional)</dt><dd>Default Value for this setting</dd><dt>  String[]  (Optional)</dt><dd>Optional text values array (array index = slider value)</dd><dt>  Action  (Optional)</dt><dd>Do something when value is changed</dd><dt>  Boolean  (Optional)</dt><dd>Should this setting be visible by default</dd></dl>

#### Return Value
<a href="T_MSCLoader_SettingsSliderInt">SettingsSliderInt</a>  
SettingsSliderInt

## See Also


#### Reference
<a href="T_MSCLoader_PopupSetting">PopupSetting Class</a>  
<a href="Overload_MSCLoader_PopupSetting_AddSlider">AddSlider Overload</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
