# AddSlider(String, String, Int32, Int32, Int32, Action, String[], Boolean) Method


Add Integer Slider to settings menu



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

**C#**
``` C#
public static <a href="T_MSCLoader_SettingsSliderInt">SettingsSliderInt</a> AddSlider(
	string settingID,
	string name,
	int minValue,
	int maxValue,
	int value = 0,
	Action onValueChanged = null,
	string[] textValues = null,
	bool visibleByDefault = true
)
```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoaderMSCLoader/Settings.cs" title="View the source code">

View Source</a>



#### Parameters
<dl><dt>  String</dt><dd>Unique settings ID for your mod</dd><dt>  String</dt><dd>Name of the setting</dd><dt>  Int32</dt><dd>minimum int value</dd><dt>  Int32</dt><dd>maximum int value</dd><dt>  Int32  (Optional)</dt><dd>Default Value for this setting</dd><dt>  Action  (Optional)</dt><dd>Function to execute when slider value change</dd><dt>  String[]  (Optional)</dt><dd>Optional text values array (array index = slider value)</dd><dt>  Boolean  (Optional)</dt><dd>Visible by default (default=true)</dd></dl>

#### Return Value
<a href="T_MSCLoader_SettingsSliderInt">SettingsSliderInt</a>  
SettingsSliderInt

## See Also


#### Reference
<a href="T_MSCLoader_Settings">Settings Class</a>  
<a href="Overload_MSCLoader_Settings_AddSlider">AddSlider Overload</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
