# Mod Class


The base mod class, all mods should have this class.



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.4.2.410

**C#**
``` C#
public abstract class Mod
```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoader/Mod.cs" title="View the source code">

View Source</a>

<table><tr><td><strong>Inheritance</strong></td><td>Object  →  Mod</td></tr>
<tr><td><strong>Derived</strong></td><td><a href="T_MSCLoader_ModConsole">MSCLoader.ModConsole</a></td></tr>
</table>



## Properties
<table>
<tr>
<td><a href="P_MSCLoader_Mod_Author">Author</a></td>
<td>Author of the mod (Enter your nickname in this variable)</td></tr>
<tr>
<td><a href="P_MSCLoader_Mod_Description">Description</a></td>
<td>Short Description of your mod</td></tr>
<tr>
<td><a href="P_MSCLoader_Mod_Icon">Icon</a></td>
<td>Mod Icon from Resources or Embedded Resources.</td></tr>
<tr>
<td><a href="P_MSCLoader_Mod_ID">ID</a></td>
<td>The ID for your mod (This should be unique).</td></tr>
<tr>
<td><a href="P_MSCLoader_Mod_isDisabled">isDisabled</a></td>
<td>true if mod is disabled</td></tr>
<tr>
<td><a href="P_MSCLoader_Mod_Name">Name</a></td>
<td>The name of mod that will be displayed in settings. (if not set, will be same as ID)</td></tr>
<tr>
<td><a href="P_MSCLoader_Mod_SupportedGames">SupportedGames</a></td>
<td>List of games supported by this mod</td></tr>
<tr>
<td><a href="P_MSCLoader_Mod_Version">Version</a></td>
<td>The current version of the mod. (prefered standard version format: 2, 3 or 4 digits)</td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="M_MSCLoader_Mod_ModSetup">ModSetup</a></td>
<td>Setup your mod. IMPORTANT! Only SetupFunction() is allowed here Please disclose AI generated code in Description and AssemblyInfo inside AssemblyTrademark field</td></tr>
<tr>
<td><a href="M_MSCLoader_Mod_SetupFunction">SetupFunction(Mod.Setup, Action)</a></td>
<td>Setup selected function for your mod</td></tr>
<tr>
<td><a href="M_MSCLoader_Mod_SetupFunction_1">SetupFunction(Mod.Setup, Action, String)</a></td>
<td>Setup selected function for your mod</td></tr>
</table>

## See Also


#### Reference
<a href="N_MSCLoader">MSCLoader Namespace</a>  
