# Mod Settings
There are new settings variables `SettingsSliderInt`, `SettingsSlider`,`SettingsTextBox`, `SettingsCheckBox`, `SettingsCheckBoxGroup`.
(AddButton, AddHeader, AddText, doesn't require variable)

## SettingsSlider and SettingsSliderInt
Used to add slider to mod settings
###  `SettingsSliderInt` - Accepts integer values, can also show values as text from string[] array.
```csharp
AddSlider(Mod mod, string settingID, string name, int minValue, int maxValue, int value = 0, Action onValueChanged = null, string[] textValues = null)
```
**mod** - your mod instance (usually `this`)   
**settingID** - unique setting ID   
**name** - Name of the slider (visible in settings)  
**minValue** - minimum value (slider range)  
**maxValue** - maximum value (slider range)  
**value** - default value of slider (default is 0)  
**onValueChanged** - Do something when value changed (set to `null` if not needed)  
**textValues** - Array of text values (set to `null` if not needed)  
### * `SettingsSlider` - Accepts float values.    
```csharp
AddSlider(Mod mod, string settingID, string name, float minValue, float maxValue, float value = 0f, Action onValueChanged = null, int decimalPoints = 2)
```
similar values to SettingsSliderInt except:   
**decimalPoints** - how many decimal points have float value (default 2) 
  
### UsageExamples 
```csharp
SettingsSlider my_slider;
            
public override void ModSettings()
{
    Settings.AddHeader(this, "This is slider test");
    my_slider = Settings.AddSlider(this, "mySlider", "This is my slider", 0f, 50f, 5f);
}
```
**Result**   
Float slider with range from 0 to 50 with default value as 5f   
![obraz](https://user-images.githubusercontent.com/4009096/136264066-ad3d4237-b4ab-4561-946d-118bc5011754.png)   

```csharp
SettingsSliderInt my_slider;
string[] sliderValues = new string[4] { "Something", "Something2", "Something3", "Something4" };

public override void ModSettings()
{
    Settings.AddHeader(this, "This is slider test");
    my_slider = Settings.AddSlider(this, "myIntSlider", "This is my slider", 0, 3, 0, null, sliderValues);
}
```
**Result**   
Float slider with range from 0 to 3 with default value as 0, and text values from `sliderValues` array    
0 = "Something"   
1 = "Something2"   
2 = "Something3"   
3 = "Something4"  
![obraz](https://user-images.githubusercontent.com/4009096/136265416-5610beae-8c9e-42ac-83b3-2ba27580150c.png)  '
## SettingsTextBox
Use to add editable textbox to settings

```csharp
AddTextBox(Mod mod, string settingID, string name, string value, string placeholderText)
AddTextBox(Mod mod, string settingID, string name, string value, string placeholderText, InputField.ContentType contentType)
```
**Note:** this overloads may require you to add `UnityEngine.UI.dll` reference   
**mod** - your mod instance (usually `this`)    
**settingID** - unique setting ID    
**name** - Name of the textbox (visible in settings)   
**value** - Default text value (type `string.Empty` if no default value needed)   
**placeholderText** - placeholder text shown inside textbox when value is empty (like `"enter text here..."`)  
**contentType** -  Unity `InputField.ContentType`   
### UsageExamples 
```csharp
SettingsTextBox my_textBox;

public override void ModSettings()
{
    Settings.AddHeader(this, "This is TextBox test");
    my_textBox = Settings.AddTextBox(this, "my_textBox", "This is my TextBox", string.Empty, "Enter text here...");
}
```
**Result**  
TextBox without default value with placeholder "Enter text here..."   
![obraz](https://user-images.githubusercontent.com/4009096/136268268-cfc64938-75c6-4398-bb72-d8af535a927b.png)