# AddTextBox(String, String, String, String, InputField.ContentType, Boolean) Method


Add TextBox where user can type any text (string value returns on confirm)



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.4.2.410

**C#**
``` C#
public <a href="T_MSCLoader_SettingsTextBox">SettingsTextBox</a> AddTextBox(
	string settingID,
	string name,
	string value,
	string placeholderText,
	ContentType contentType,
	bool visibleByDefault = true
)
```



#### Parameters
<dl><dt>  String</dt><dd>Your unique settings ID</dd><dt>  String</dt><dd>Name of text box</dd><dt>  String</dt><dd>Default TextBox value</dd><dt>  String</dt><dd>Placeholder text (like "Enter text...")</dd><dt>  ContentType</dt><dd>InputField content type</dd><dt>  Boolean  (Optional)</dt><dd>Show text box by default (default true)</dd></dl>

#### Return Value
<a href="T_MSCLoader_SettingsTextBox">SettingsTextBox</a>  
SettingsTextBox

## See Also


#### Reference
<a href="T_MSCLoader_PopupSetting">PopupSetting Class</a>  
<a href="Overload_MSCLoader_PopupSetting_AddTextBox">AddTextBox Overload</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
