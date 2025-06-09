# AddSlider(String, String, Single, Single, Single, Int32, Action, Boolean) Method


Add Slider to popup menu (float value returns on confirm)



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.3.3.356

**C#**
``` C#
public <a href="T_MSCLoader_SettingsSlider">SettingsSlider</a> AddSlider(
	string settingID,
	string name,
	float minValue,
	float maxValue,
	float value = 0f,
	int decimalPoints = 2,
	Action onValueChanged = null,
	bool visibleByDefault = true
)
```



#### Parameters
<dl><dt>  String</dt><dd>Unique settings ID for your mod</dd><dt>  String</dt><dd>Name of the setting</dd><dt>  Single</dt><dd>minimum float value</dd><dt>  Single</dt><dd>maximum float value</dd><dt>  Single  (Optional)</dt><dd>Default Value for this setting</dd><dt>  Int32  (Optional)</dt><dd>Round value to number of decimal points</dd><dt>  Action  (Optional)</dt><dd>Do something when value is changed</dd><dt>  Boolean  (Optional)</dt><dd>Should this setting be visible by default</dd></dl>

#### Return Value
<a href="T_MSCLoader_SettingsSlider">SettingsSlider</a>  
SettingsSlider

## See Also


#### Reference
<a href="T_MSCLoader_PopupSetting">PopupSetting Class</a>  
<a href="Overload_MSCLoader_PopupSetting_AddSlider">AddSlider Overload</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
