# PopupSetting.AddSlider Method (String, String, Single, Single, Single, Int32)
 

Add Slider to popup menu (float value returns on confirm)

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

## Syntax

**C#**<br />
``` C#
public void AddSlider(
	string settingID,
	string name,
	float minValue,
	float maxValue,
	float value = 0f,
	int decimalPoints = 2
)
```


#### Parameters
&nbsp;<dl><dt>settingID</dt><dd>Type: System.String<br />Unique settings ID for your mod</dd><dt>name</dt><dd>Type: System.String<br />Name of the setting</dd><dt>minValue</dt><dd>Type: System.Single<br />minimum float value</dd><dt>maxValue</dt><dd>Type: System.Single<br />maximum float value</dd><dt>value (Optional)</dt><dd>Type: System.Single<br />Default Value for this setting</dd><dt>decimalPoints (Optional)</dt><dd>Type: System.Int32<br />Round value to number of decimal points</dd></dl>

## See Also


#### Reference
<a href="T_MSCLoader_PopupSetting">PopupSetting Class</a><br /><a href="Overload_MSCLoader_PopupSetting_AddSlider">AddSlider Overload</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />