# MSCLoader Namespace

> [!IMPORTANT] 
> My Winter Car version is stripped from all legacy code that was marked as "obsolete" as of MSCLoader version 1.3.6 for better performance. (This change doesn't affect My Summer Car version)

> [!IMPORTANT] 
> In <a href="M_MSCLoader_Mod_ModSetup">ModSetup()</a> only <a href="M_MSCLoader_Mod_SetupFunction">SetupFunction()</a> is allowed, this is designed to only setup Mod class. Do not execute other code inside ModSetup(), follow strictly [[Order of execution in mod class]] otherwise you will break other mods or even loader itself (DO NOT guess how stuff work, read documentation and [ask questions](https://github.com/piotrulos/MSCModLoader/discussions/categories/help-me) if you don't know the answer)

## Classes
> [!WARNING] 
> **DO NOT!** use harmony to patch playmaker actions, since this breaks entire state machine. Please learn and use <a href=T_MSCLoader_PlayMakerExtensions>PlayMakerExtensions</a> instead!   


<table>
<th></th><th>Class</th><th>Description</th><th>Examples</th>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_ConsoleCommand">ConsoleCommand</a></td>
<td>Base class for console commands</td></tr>
<td></td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_ExceptionExtensions">ExceptionExtensions</a></td>
<td>Exception extensions</td></tr>
<td></td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_Keybind">Keybind</a></td>
<td>Add easily rebindable keybinds.</td></tr>
<td></td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_KeybindHeader">KeybindHeader</a></td>
<td>Keybind Header</td></tr>
<td></td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_LoadAssets">LoadAssets</a></td>
<td>Class for Loading custom assets from Assets folder</td></tr>
<td>[[LoadAssets methods]]</td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_Mod">Mod</a></td>
<td>The base mod class, all mods should have this class.</td></tr>
<td>[[Mod class structure]]</td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_ModAudio">ModAudio</a></td>
<td>Audio library (play local ".ogg", ".ogv", ".mp3", ".flac", ".wav", ".aiff" files)</td></tr>
<td></td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_ModAudioStream">ModAudioStream</a></td>
<td>Audio library (Play online "audio/mpeg" streams)</td></tr>
<td></td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_ModConsole">ModConsole</a></td>
<td>MSCLoader console related functions.</td></tr>
<td></td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_ModKeybind">ModKeybind</a></td>
<td>Mod Setting base class</td></tr>
<td></td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_ModLoader">ModLoader</a></td>
<td>This is main Mod Loader class.</td></tr>
<td></td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_ModSetting">ModSetting</a></td>
<td>Mod Setting base class</td></tr>
<td></td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_ModUI">ModUI</a></td>
<td>UI elements like creating Message Boxes</td></tr>
<td></td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_ModUIDrag">ModUIDrag</a></td>
<td>Make Unity.UI element draggable, attachable to UI gameobject</td></tr>
<td></td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_MSCExtensions">MSCExtensions</a></td>
<td>My Summer Car specific extensions</td></tr>
<td></td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_MsgBoxBtn">MsgBoxBtn</a></td>
<td>MsgBoxBtn class</td></tr>
<td></td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_Playlists">Playlists</a></td>
<td>Parse playlists files</td></tr>
<td></td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_PlayMakerExtensions">PlayMakerExtensions</a></td>
<td>PlayMaker extensions for Unity API</td></tr>
<td></td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_PlayMakerProxyExtensions">PlayMakerProxyExtensions</a></td>
<td>Extension methods for PlayMakerArrayListProxy and PlayMakerHashTableProxy</td></tr>
<td></td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_PopupSetting">PopupSetting</a></td>
<td>Popup Setting Window</td></tr>
<td></td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_SaveLoad">SaveLoad</a></td>
<td>Save and Load Class for gameobject and custom class</td></tr>
<td>[[Unified SaveLoad methods]]</td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_Settings">Settings</a></td>
<td>Add simple settings for mods.</td></tr>
<td>[[Create Mod Settings]]</td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_SettingsButton">SettingsButton</a></td>
<td>Settings Button</td></tr>
<td></td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_SettingsCheckBox">SettingsCheckBox</a></td>
<td>Settings checkbox</td></tr>
<td>[Settings Checkbox](Create-Mod-Settings#settingscheckbox)</td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_SettingsCheckBoxGroup">SettingsCheckBoxGroup</a></td>
<td>CheckBox group (aka radio button)</td></tr>
<td></td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_SettingsColorPicker">SettingsColorPicker</a></td>
<td>Settings Color Picker</td></tr>
<td>[Settings ColorPicker](Create-Mod-Settings#settingscolorpicker)</td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_SettingsDropDownList">SettingsDropDownList</a></td>
<td>Settings DropDown List</td></tr>
<td></td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_SettingsGroupLayout">SettingsGroupLayout</a></td>
<td>Settings Horizontal/Vertical Group</td></tr>
<td>[Settings DropDownList](Create-Mod-Settings#settingsdropdownlist) </td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_SettingsHeader">SettingsHeader</a></td>
<td>Settings Header</td></tr>
<td></td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_SettingsKeybind">SettingsKeybind</a></td>
<td>Keybind</td></tr>
<td></td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_SettingsResetButton">SettingsResetButton</a></td>
<td>Settings Reset Button</td></tr>
<td></td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_SettingsSlider">SettingsSlider</a></td>
<td>Settings Slider</td></tr>
<td>[Settings Slider](Create-Mod-Settings#settingsslider-and-settingssliderint)</td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_SettingsSliderInt">SettingsSliderInt</a></td>
<td>Integer version of Settings Slider</td></tr>
<td>[Settings Slider Int](Create-Mod-Settings#settingsslider-and-settingssliderint)</td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_SettingsText">SettingsText</a></td>
<td>Settings Text</td></tr>
<td></td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_SettingsTextArea">SettingsTextArea</a></td>
<td>Settings TextArea</td></tr>
<td></td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_SettingsTextBox">SettingsTextBox</a></td>
<td>Settings TextBox</td></tr>
<td>[Settings TextBox](Create-Mod-Settings#settingstextbox)</td>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Class.png)</td>
<td><a href="T_MSCLoader_UnifiedRaycast">UnifiedRaycast</a></td>
<td>Unified Raycast, use this to get interaction raycast results</td></tr>
<td></td>
</table>

## Enumerations
<table>
<th></th><th>Enumeration</th><th>Description</th>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Enum.png)</td>
<td><a href="T_MSCLoader_CurrentScene">CurrentScene</a></td>
<td>List of possible scenes</td></tr>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Enum.png)</td>
<td><a href="T_MSCLoader_Game">Game</a></td>
<td>List of supported games</td></tr>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Enum.png)</td>
<td><a href="T_MSCLoader_Mod_Setup">Mod.Setup</a></td>
<td>Type of Function to setup</td></tr>
<tr>
<td>![Public class](https://raw.githubusercontent.com/wiki/piotrulos/MSCModLoader/media/Enum.png)</td>
<td><a href="T_MSCLoader_SettingsButton_ButtonIcon">SettingsButton.ButtonIcon</a></td>
<td>Predefined button icons</td></tr>
</table>