# Mod Class


The base mod class, all mods should have this class.



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

**C#**
``` C#
public abstract class Mod
```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoaderMSCLoader/Mod.cs" title="View the source code">

View Source</a>

<table><tr><td><strong>Inheritance</strong></td><td>Object  →  Mod</td></tr>
<tr><td><strong>Derived</strong></td><td><a href="T_MSCLoader_ModConsole">MSCLoader.ModConsole</a></td></tr>
</table>



## Constructors
<table>
<tr>
<td><a href="M_MSCLoader_Mod__ctor">Mod</a></td>
<td>pro BS</td></tr>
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
<td><a href="P_MSCLoader_Mod_LoadInMenu">LoadInMenu</a></td>
<td>Load this mod in Main Menu.</td></tr>
<tr>
<td><a href="P_MSCLoader_Mod_Name">Name</a></td>
<td>The name of mod that will be displayed in settings. (if not set, will be same as ID)</td></tr>
<tr>
<td><a href="P_MSCLoader_Mod_Version">Version</a></td>
<td>The current version of the mod. (prefered standard version format: 2, 3 or 4 digits)</td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="M_MSCLoader_Mod_FixedUpdate">FixedUpdate</a></td>
<td>Called once every fixed frame (standard unity FixedUpdate()).</td></tr>
<tr>
<td><a href="M_MSCLoader_Mod_ModSettings">ModSettings</a></td>
<td>All settings should be created here.</td></tr>
<tr>
<td><a href="M_MSCLoader_Mod_ModSettingsLoaded">ModSettingsLoaded</a></td>
<td>Called after saved settings have been loaded from file.</td></tr>
<tr>
<td><a href="M_MSCLoader_Mod_ModSetup">ModSetup</a></td>
<td>Setup your mod.</td></tr>
<tr>
<td><a href="M_MSCLoader_Mod_OnGUI">OnGUI</a></td>
<td>Standard unity OnGUI().</td></tr>
<tr>
<td><a href="M_MSCLoader_Mod_OnLoad">OnLoad</a></td>
<td>Called once, after GAME scene is fully loaded.</td></tr>
<tr>
<td><a href="M_MSCLoader_Mod_OnMenuLoad">OnMenuLoad</a></td>
<td>Called once in main menu (only when LoadInMenu is true).</td></tr>
<tr>
<td><a href="M_MSCLoader_Mod_OnModDisabled">OnModDisabled</a></td>
<td>Called once when mod has been disabled in settings</td></tr>
<tr>
<td><a href="M_MSCLoader_Mod_OnModEnabled">OnModEnabled</a></td>
<td>Called once when mod has been enabled in settings</td></tr>
<tr>
<td><a href="M_MSCLoader_Mod_OnNewGame">OnNewGame</a></td>
<td>Called once after starting "New Game" You can reset/delete your saves here</td></tr>
<tr>
<td><a href="M_MSCLoader_Mod_OnSave">OnSave</a></td>
<td>Called once, when save and quit.</td></tr>
<tr>
<td><a href="M_MSCLoader_Mod_PreLoad">PreLoad</a></td>
<td>Called once as soon as GAME scene is loaded.</td></tr>
<tr>
<td><a href="M_MSCLoader_Mod_SecondPassOnLoad">SecondPassOnLoad</a></td>
<td>Called once, after ALL mods has finished OnLoad() and when SecondPass is set to true (Executed still before first pass of Update(), but NOT exectued if OnLoad() failed with error)</td></tr>
<tr>
<td><a href="M_MSCLoader_Mod_SetupFunction">SetupFunction</a></td>
<td>Setup selected function for your mod</td></tr>
<tr>
<td><a href="M_MSCLoader_Mod_Update">Update</a></td>
<td>Called once every frame (standard unity Update()).</td></tr>
</table>

## See Also


#### Reference
<a href="N_MSCLoader">MSCLoader Namespace</a>  
