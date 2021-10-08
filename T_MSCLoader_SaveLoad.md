# SaveLoad Class
 

Save and Load Class for gameobject and custom class


## Inheritance Hierarchy
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_self">System.Object</a><br />&nbsp;&nbsp;MSCLoader.SaveLoad<br />
**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.0.239

## Syntax

**C#**<br />
``` C#
public class SaveLoad
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/SaveLoad.cs" title="View the source code">View Source</a><br />
The SaveLoad type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_DeserializeSaveFile__1">DeserializeSaveFile(T)</a></td><td>
Deserialize custom save class (see example)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_LoadGameObject">LoadGameObject</a></td><td>
Load position and rotation of single gameobject from file Call this AFTER you load your gameobject</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_SaveGameObject">SaveGameObject</a></td><td>
Save position and rotation of single gameobject to file (DO NOT loop this for multiple gameobjects) Call this in <a href="M_MSCLoader_Mod_OnSave">OnSave()</a> function</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_SerializeSaveFile__1">SerializeSaveFile(T)</a></td><td>
Serialize custom save class (see example) Call Only in <a href="M_MSCLoader_Mod_OnSave">OnSave()</a></td></tr></table>&nbsp;
<a href="#saveload-class">Back to Top</a>

## See Also


#### Reference
<a href="N_MSCLoader">MSCLoader Namespace</a><br />