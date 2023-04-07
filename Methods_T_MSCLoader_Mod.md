# Mod Methods
 

The <a href="T_MSCLoader_Mod">Mod</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_Mod_FixedUpdate">FixedUpdate</a></td><td>
Called once every fixed frame (standard unity FixedUpdate()).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_Mod_ModSettings">ModSettings</a></td><td>
All settings should be created here.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_Mod_ModSettingsLoaded">ModSettingsLoaded</a></td><td>
Called after saved settings habe been loaded from file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_Mod_ModSetup">ModSetup</a></td><td>
Setup your mod.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_MSCLoader_Mod_OnGUI">OnGUI</a></td><td>
Standard unity OnGUI().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_Mod_OnLoad">OnLoad</a></td><td>
Called once, after GAME scene is fully loaded.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_Mod_OnMenuLoad">OnMenuLoad</a></td><td>
Called once in main menu (only when LoadInMenu is true).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_Mod_OnModDisabled">OnModDisabled</a></td><td>
Called once when mod has been disabled in settings</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_Mod_OnModEnabled">OnModEnabled</a></td><td>
Called once when mod has been enabled in settings</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_Mod_OnNewGame">OnNewGame</a></td><td>
Called once after starting "New Game" You can reset/delete your saves here</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_Mod_OnSave">OnSave</a></td><td>
Called once, when save and quit.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_Mod_PreLoad">PreLoad</a></td><td>
Called once as soon as GAME scene is loaded.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_Mod_SecondPassOnLoad">SecondPassOnLoad</a></td><td>
Called once, after ALL mods has finished OnLoad() and when SecondPass is set to true (Executed still before first pass of Update(), but NOT exectued if OnLoad() failed with error)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_Mod_SetupFunction">SetupFunction</a></td><td>
Setup selected function for your mod</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_MSCLoader_Mod_Update">Update</a></td><td>
Called once every frame (standard unity Update()).</td></tr></table>&nbsp;
<a href="#mod-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_MSCLoader_Mod">Mod Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />