# Keybind Class


Add easily rebindable keybinds.



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.4.0.388

**C#**
``` C#
public class Keybind
```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoader/Keybind.cs" title="View the source code">

View Source</a>

<table><tr><td><strong>Inheritance</strong></td><td>Object  →  Keybind</td></tr>
</table>



## Constructors
<table>
<tr>
<td><a href="M_MSCLoader_Keybind__ctor">Keybind(String, String, KeyCode)</a></td>
<td>Constructor for Keybind without modifier<br /><strong>Obsolete</strong> </td></tr>
<tr>
<td><a href="M_MSCLoader_Keybind__ctor_1">Keybind(String, String, KeyCode, KeyCode)</a></td>
<td>Constructor for Keybind<br /><strong>Obsolete</strong> </td></tr>
</table>

## Properties
<table>
<tr>
<td><a href="P_MSCLoader_Keybind_ID">ID</a></td>
<td>The ID of the keybind (Should only be used once in your mod).<br /><strong>Obsolete</strong> </td></tr>
<tr>
<td><a href="P_MSCLoader_Keybind_Key">Key</a></td>
<td>The KeyCode the user will have to press.<br /><strong>Obsolete</strong> </td></tr>
<tr>
<td><a href="P_MSCLoader_Keybind_Mod">Mod</a></td>
<td>The Mod this Keybind belongs to (This is set when using Keybind.Add).<br /><strong>Obsolete</strong> </td></tr>
<tr>
<td><a href="P_MSCLoader_Keybind_Modifier">Modifier</a></td>
<td>The modifier KeyCode the user will have to press with the Key.<br /><strong>Obsolete</strong> </td></tr>
<tr>
<td><a href="P_MSCLoader_Keybind_Name">Name</a></td>
<td>The name that will be displayed in settings<br /><strong>Obsolete</strong> </td></tr>
<tr>
<td><a href="P_MSCLoader_Keybind_Vals">Vals</a></td>
<td>Helpful additional variables.<br /><strong>Obsolete</strong> </td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="M_MSCLoader_Keybind_Add_2">Add(String, String, KeyCode)</a></td>
<td>Add a keybind.</td></tr>
<tr>
<td><a href="M_MSCLoader_Keybind_Add">Add(Mod, String, String, KeyCode)</a></td>
<td>Add a keybind.<br /><strong>Obsolete</strong> </td></tr>
<tr>
<td><a href="M_MSCLoader_Keybind_Add_3">Add(String, String, KeyCode, KeyCode)</a></td>
<td>Add a keybind with modifier.</td></tr>
<tr>
<td><a href="M_MSCLoader_Keybind_Add_1">Add(Mod, String, String, KeyCode, KeyCode)</a></td>
<td>Add a keybind.<br /><strong>Obsolete</strong> </td></tr>
<tr>
<td><a href="M_MSCLoader_Keybind_AddHeader">AddHeader(Mod, String)</a></td>
<td>Add Header, blue title bar that can be used to separate settings.<br /><strong>Obsolete</strong> </td></tr>
<tr>
<td><a href="M_MSCLoader_Keybind_AddHeader_3">AddHeader(String, Boolean)</a></td>
<td>Add Header, that can be used to group keybinds.</td></tr>
<tr>
<td><a href="M_MSCLoader_Keybind_AddHeader_1">AddHeader(Mod, String, Color)</a></td>
<td>Add Header, blue title bar that can be used to separate settings.<br /><strong>Obsolete</strong> </td></tr>
<tr>
<td><a href="M_MSCLoader_Keybind_AddHeader_2">AddHeader(Mod, String, Color, Color)</a></td>
<td>Add Header, blue title bar that can be used to separate settings.<br /><strong>Obsolete</strong> </td></tr>
<tr>
<td><a href="M_MSCLoader_Keybind_AddHeader_4">AddHeader(String, Color, Color, Boolean)</a></td>
<td>Add Header, that can be used to group keybinds..</td></tr>
<tr>
<td><a href="M_MSCLoader_Keybind_Get">Get</a></td>
<td>Undocumented crap don't use<br /><strong>Obsolete</strong> </td></tr>
<tr>
<td><a href="M_MSCLoader_Keybind_GetKeybind">GetKeybind</a></td>
<td>Check if keybind is being hold down. (Same behaviour as GetKey)<br /><strong>Obsolete</strong> </td></tr>
<tr>
<td><a href="M_MSCLoader_Keybind_GetKeybindDown">GetKeybindDown</a></td>
<td>Check if the keybind was just pressed once. (Same behaviour as GetKeyDown)<br /><strong>Obsolete</strong> </td></tr>
<tr>
<td><a href="M_MSCLoader_Keybind_GetKeybindUp">GetKeybindUp</a></td>
<td>Check if the keybind was just released. (Same behaviour as GetKeyUp)<br /><strong>Obsolete</strong> </td></tr>
<tr>
<td><a href="M_MSCLoader_Keybind_IsDown">IsDown</a></td>
<td>[DEPRECATED] Checks if the Keybind was just pressed.<br /><strong>Obsolete</strong> </td></tr>
<tr>
<td><a href="M_MSCLoader_Keybind_IsPressed">IsPressed</a></td>
<td>[DEPRECATED] Checks if the Keybind is being held down.<br /><strong>Obsolete</strong> </td></tr>
</table>

## See Also


#### Reference
<a href="N_MSCLoader">MSCLoader Namespace</a>  
