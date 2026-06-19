# SettingsKeybind Class


Keybind



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.4.2.410

**C#**
``` C#
public class SettingsKeybind : <a href="T_MSCLoader_ModKeybind">ModKeybind</a>
```

<table><tr><td><strong>Inheritance</strong></td><td>Object  →  <a href="T_MSCLoader_ModKeybind">ModKeybind</a>  →  SettingsKeybind</td></tr>
</table>



## Properties
<table>
<tr>
<td><a href="P_MSCLoader_SettingsKeybind_GetKeybindValue">GetKeybindValue</a></td>
<td>Get the current keybind combination as string (if no modifier, only key will be displayed) (do not parse this value for input checking)</td></tr>
<tr>
<td><a href="P_MSCLoader_SettingsKeybind_GetKeyValue">GetKeyValue</a></td>
<td>Get the current set key for keybind as KeyCode (do not use this value for input checking)</td></tr>
<tr>
<td><a href="P_MSCLoader_SettingsKeybind_GetModifierValue">GetModifierValue</a></td>
<td>Get the current set modifier for keybind as KeyCode (if no modifier, KeyCode.None will be returned) (do not use this value for input checking)</td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="M_MSCLoader_SettingsKeybind_GetKeybind">GetKeybind</a></td>
<td>Check if keybind is being hold down. (Same behaviour as unity GetKey)</td></tr>
<tr>
<td><a href="M_MSCLoader_SettingsKeybind_GetKeybindDown">GetKeybindDown</a></td>
<td>Check if the keybind was just pressed once. (Same behaviour as unity GetKeyDown)</td></tr>
<tr>
<td><a href="M_MSCLoader_SettingsKeybind_GetKeybindUp">GetKeybindUp</a></td>
<td>Check if the keybind was just released. (Same behaviour as unity GetKeyUp)</td></tr>
</table>

## See Also


#### Reference
<a href="N_MSCLoader">MSCLoader Namespace</a>  
