# PopupSetting.AddSlider Method (String, String, Int32, Int32, Int32, String[])
 

Add Integer Slider to popup menu (int value returns on confirm)

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

## Syntax

**C#**<br />
``` C#
public void AddSlider(
	string settingID,
	string name,
	int minValue,
	int maxValue,
	int value = 0,
	string[] textValues = null
)
```


#### Parameters
&nbsp;<dl><dt>settingID</dt><dd>Type: System.String<br />Unique settings ID for your mod</dd><dt>name</dt><dd>Type: System.String<br />Name of the setting</dd><dt>minValue</dt><dd>Type: System.Int32<br />minimum int value</dd><dt>maxValue</dt><dd>Type: System.Int32<br />maximum int value</dd><dt>value (Optional)</dt><dd>Type: System.Int32<br />Default Value for this setting</dd><dt>textValues (Optional)</dt><dd>Type: System.String[]<br />Optional text values array (array index = slider value)</dd></dl>

## See Also


#### Reference
<a href="T_MSCLoader_PopupSetting">PopupSetting Class</a><br /><a href="Overload_MSCLoader_PopupSetting_AddSlider">AddSlider Overload</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />