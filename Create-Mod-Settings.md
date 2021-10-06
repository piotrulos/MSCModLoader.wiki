# Mod Settings
There are new settings variables `SettingsSliderInt`, `SettingsSlider`,`SettingsTextBox`, `SettingsCheckBox`, `SettingsCheckBoxGroup`.
(AddButton, AddHeader, AddText, doesn't require variable)

## SettingsSlider and SettingsSliderInt
Used to add slider to mod settings
* `SettingsSliderInt` - Accepts integer values, can also show values as text from string[] array.
```csharp
AddSlider(Mod mod, string settingID, string name, int minValue, int maxValue, int value = 0, Action onValueChanged = null, string[] textValues = null)
```
* `SettingsSlider` - Accepts float values.    
```csharp
AddSlider(Mod mod, string settingID, string name, float minValue, float maxValue, float value = 0f, Action onValueChanged = null, int decimalPoints = 2)
```
### UsageExamples 