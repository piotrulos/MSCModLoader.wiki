# ModLoader Class
 

This is main Mod Loader class.


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_self">System.Object</a><br />&nbsp;&nbsp;Object<br />&nbsp;&nbsp;&nbsp;&nbsp;Component<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Behaviour<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MonoBehaviour<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MSCLoader.ModLoader<br />
**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.0.239

## Syntax

**C#**<br />
``` C#
public class ModLoader : MonoBehaviour
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/ModLoader.cs" title="View the source code">View Source</a><br />
The ModLoader type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_MSCLoader_ModLoader_CurrentScene">CurrentScene</a></td><td>
Current scene</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_MSCLoader_ModLoader_LoadedMods">LoadedMods</a></td><td>
A list of all loaded mods.</td></tr></table>&nbsp;
<a href="#modloader-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_ModLoader_CheckIfExperimental">CheckIfExperimental</a></td><td>
Check if steam release is from experimental branch</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_ModLoader_CheckSteam">CheckSteam</a></td><td>
Check if steam is present</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_ModLoader_GetCurrentScene">GetCurrentScene</a></td><td>
Get Current Game Scene</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_ModLoader_GetMod">GetMod</a></td><td>
Get Mod class of modID</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_ModLoader_GetModAssetsFolder">GetModAssetsFolder</a></td><td>
Mod assets folder, use this if you want load custom content.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_ModLoader_GetModConfigFolder">GetModConfigFolder</a></td><td> **Obsolete. **
[Obsolete] Change to GetModSettingsFolder()</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_ModLoader_GetModSettingsFolder">GetModSettingsFolder(Mod)</a></td><td>
Mod settings folder, use this if you want save something.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_ModLoader_GetModSettingsFolder_1">GetModSettingsFolder(Mod, Boolean)</a></td><td> **Obsolete. **
[compatibility only]</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_ModLoader_IsModPresent">IsModPresent</a></td><td>
Check if other ModID is present and enabled</td></tr></table>&nbsp;
<a href="#modloader-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MSCLoader_ModLoader_devMode">devMode</a></td><td>
Is DevMode active</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MSCLoader_ModLoader_experimental">experimental</a></td><td>
Is this version of ModLoader experimental (this is NOT game experimental branch)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_MSCLoader_ModLoader_MSCLoader_Ver">MSCLoader_Ver</a></td><td>
The current version of the ModLoader.</td></tr></table>&nbsp;
<a href="#modloader-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MSCLoader">MSCLoader Namespace</a><br />