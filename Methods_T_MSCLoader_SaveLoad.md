# SaveLoad Methods
 

The <a href="T_MSCLoader_SaveLoad">SaveLoad</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_DeleteValue">DeleteValue</a></td><td>
Delete value from Mods.txt (if exists)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_DeserializeClass__1">DeserializeClass(T)</a></td><td>
Deserialize custom class from Unified save system</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_DeserializeSaveFile__1">DeserializeSaveFile(T)</a></td><td>
Deserialize custom save class to custom file (see example)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_LoadGameObject">LoadGameObject</a></td><td> **Obsolete. **
Load position and rotation of single gameobject from file Call this AFTER you load your gameobject</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_ReadValue__1">ReadValue(T)</a></td><td>
Read saved value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_ReadValueAs2DArray__1">ReadValueAs2DArray(T)</a></td><td>
Read saved value as 2D Array</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_ReadValueAsArray__1">ReadValueAsArray(T)</a></td><td>
Read saved value as Array</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_ReadValueAsDictionary__2">ReadValueAsDictionary(TKey, TValue)</a></td><td>
Read saved value as Dictionary</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_ReadValueAsHashSet__1">ReadValueAsHashSet(T)</a></td><td>
Read saved value as HashSet</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_ReadValueAsList__1">ReadValueAsList(T)</a></td><td>
Read saved value as List</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_ReadValueAsQueue__1">ReadValueAsQueue(T)</a></td><td>
Read saved value as Queue</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_ReadValueAsStack__1">ReadValueAsStack(T)</a></td><td>
Read saved value as Stack</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_SaveGameObject">SaveGameObject</a></td><td> **Obsolete. **
Save position and rotation of single gameobject to file (DO NOT loop this for multiple gameobjects) Call this in <a href="M_MSCLoader_Mod_OnSave">OnSave()</a> function</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_SerializeClass__1">SerializeClass(T)</a></td><td>
Serialize custom class under custom ID in Unified save system</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_SerializeSaveFile__1">SerializeSaveFile(T)</a></td><td>
Serialize custom save class to custom file (see example) Call Only in <a href="M_MSCLoader_Mod_OnSave">OnSave()</a></td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_ValueExists">ValueExists</a></td><td>
Check if saved value exists in save file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_WriteValue__1">WriteValue(T)(Mod, String, HashSet(T))</a></td><td>
Write HashSet to save file</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_WriteValue__1_1">WriteValue(T)(Mod, String, List(T))</a></td><td>
Write List to save file</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_WriteValue__1_2">WriteValue(T)(Mod, String, Queue(T))</a></td><td>
Write Queue to save file</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_WriteValue__1_3">WriteValue(T)(Mod, String, Stack(T))</a></td><td>
Write Stack to save file</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_WriteValue__1_4">WriteValue(T)(Mod, String, T)</a></td><td>
Write value to save file</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_WriteValue__1_5">WriteValue(T)(Mod, String, T[,])</a></td><td>
Write 2D array to save file</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_WriteValue__1_6">WriteValue(T)(Mod, String, T[])</a></td><td>
Write array to save file</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_MSCLoader_SaveLoad_WriteValue__2">WriteValue(TKey, TValue)(Mod, String, Dictionary(TKey, TValue))</a></td><td>
Write Dictionary to save file</td></tr></table>&nbsp;
<a href="#saveload-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_MSCLoader_SaveLoad">SaveLoad Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />