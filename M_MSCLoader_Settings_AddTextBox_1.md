# Settings.AddTextBox Method (String, String, String, String, InputField.ContentType, Boolean)
 

Add TextBox where user can type any text

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

## Syntax

**C#**<br />
``` C#
public static <a href="T_MSCLoader_SettingsTextBox">SettingsTextBox</a> AddTextBox(
	string settingID,
	string name,
	string value,
	string placeholderText,
	ContentType contentType,
	bool visibleByDefault = true
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/Settings.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>settingID</dt><dd>Type: System.String<br />Your unique settings ID</dd><dt>name</dt><dd>Type: System.String<br />Name of text box</dd><dt>value</dt><dd>Type: System.String<br />Default TextBox value</dd><dt>placeholderText</dt><dd>Type: System.String<br />Placeholder text (like "Enter text...")</dd><dt>contentType</dt><dd>Type: ContentType<br />InputField content type</dd><dt>visibleByDefault (Optional)</dt><dd>Type: System.Boolean<br />Visible by default (default=true)</dd></dl>

#### Return Value
Type: <a href="T_MSCLoader_SettingsTextBox">SettingsTextBox</a><br />SettingsTextBox

## See Also


#### Reference
<a href="T_MSCLoader_Settings">Settings Class</a><br /><a href="Overload_MSCLoader_Settings_AddTextBox">AddTextBox Overload</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />