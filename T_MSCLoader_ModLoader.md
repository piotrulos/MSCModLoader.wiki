# ModLoader Class


This is main Mod Loader class.



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.4.0.388

**C#**
``` C#
public class ModLoader : MonoBehaviour
```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoader/ModLoader.cs" title="View the source code">

View Source</a>

<table><tr><td><strong>Inheritance</strong></td><td>Object  →  Object  →  Component  →  Behaviour  →  MonoBehaviour  →  ModLoader</td></tr>
</table>



## Properties
<table>
<tr>
<td><a href="P_MSCLoader_ModLoader_CurrentScene">CurrentScene</a></td>
<td>Current scene</td></tr>
<tr>
<td><a href="P_MSCLoader_ModLoader_LoadedMods">LoadedMods</a></td>
<td>A list of all loaded mods.</td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="M_MSCLoader_ModLoader_CheckIfExperimental">CheckIfExperimental</a></td>
<td>Check if steam release is from experimental branch</td></tr>
<tr>
<td><a href="M_MSCLoader_ModLoader_CheckSteam">CheckSteam</a></td>
<td>Check if steam is present</td></tr>
<tr>
<td><a href="M_MSCLoader_ModLoader_GetCurrentScene">GetCurrentScene</a></td>
<td>Get Current Game Scene<br /><strong>Obsolete</strong> </td></tr>
<tr>
<td><a href="M_MSCLoader_ModLoader_GetMod">GetMod</a></td>
<td>Get Mod class of modID<br /><strong>Obsolete</strong> </td></tr>
<tr>
<td><a href="M_MSCLoader_ModLoader_GetModAssetsFolder">GetModAssetsFolder</a></td>
<td>Mod assets folder, use this if you want load custom content.</td></tr>
<tr>
<td><a href="M_MSCLoader_ModLoader_GetModConfigFolder">GetModConfigFolder</a></td>
<td>[Obsolete] Change to GetModSettingsFolder()<br /><strong>Obsolete</strong> </td></tr>
<tr>
<td><a href="M_MSCLoader_ModLoader_GetModSettingsFolder">GetModSettingsFolder</a></td>
<td>Mod settings folder, use this if you want save something.</td></tr>
<tr>
<td><a href="M_MSCLoader_ModLoader_GetModVersionByID">GetModVersionByID</a></td>
<td>Get version of mod by modID (returns 0.0.0.0 if not found)</td></tr>
<tr>
<td><a href="M_MSCLoader_ModLoader_GetReferenceVersionByID">GetReferenceVersionByID</a></td>
<td>Get version of reference by AssemblyID (returns 0.0.0.0 if not found)</td></tr>
<tr>
<td><a href="M_MSCLoader_ModLoader_IsModPresent">IsModPresent(String)</a></td>
<td>Check if other ModID is present and enabled</td></tr>
<tr>
<td><a href="M_MSCLoader_ModLoader_IsModPresent_1">IsModPresent(String, Boolean)</a></td>
<td>Check if other ModID is present</td></tr>
<tr>
<td><a href="M_MSCLoader_ModLoader_IsReferencePresent">IsReferencePresent</a></td>
<td>Check if Reference of specified AssemblyID is present</td></tr>
</table>

## Fields
<table>
<tr>
<td><a href="F_MSCLoader_ModLoader_experimental">experimental</a></td>
<td>Is this version of ModLoader experimental (this is NOT game experimental branch)</td></tr>
<tr>
<td><a href="F_MSCLoader_ModLoader_MSCLoader_Ver">MSCLoader_Ver</a></td>
<td>The current version of the ModLoader.</td></tr>
</table>

## See Also


#### Reference
<a href="N_MSCLoader">MSCLoader Namespace</a>  
