# Mod.Setup Enumeration
 

Type of Function to setup

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.11.286

## Syntax

**C#**<br />
``` C#
public enum Setup
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/Mod.cs" title="View the source code">View Source</a><br />

## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:MSCLoader.Mod.Setup.OnNewGame">**OnNewGame**</td><td>0</td><td>OnNewGame - Called once when new game (not continue old save) is started</td></tr><tr><td /><td target="F:MSCLoader.Mod.Setup.OnMenuLoad">**OnMenuLoad**</td><td>1</td><td>OnMenuLoad - Setup function that is executed once in MainMenu</td></tr><tr><td /><td target="F:MSCLoader.Mod.Setup.PreLoad">**PreLoad**</td><td>2</td><td>PreLoad - Phase 1 of mod loading (executed once after GAME scene is loaded)</td></tr><tr><td /><td target="F:MSCLoader.Mod.Setup.OnLoad">**OnLoad**</td><td>3</td><td>OnLoad - Phase 2 of mod loading (executed once GAME scene is fully loaded)</td></tr><tr><td /><td target="F:MSCLoader.Mod.Setup.PostLoad">**PostLoad**</td><td>4</td><td>PostLoad - Phase 3 of mod loading (executed once after all mods finished with Phase 2)</td></tr><tr><td /><td target="F:MSCLoader.Mod.Setup.OnSave">**OnSave**</td><td>5</td><td>OnSave - Executed once after game is being saved.</td></tr><tr><td /><td target="F:MSCLoader.Mod.Setup.OnGUI">**OnGUI**</td><td>6</td><td>OnGUI - Works same way as unity OnGUI</td></tr><tr><td /><td target="F:MSCLoader.Mod.Setup.Update">**Update**</td><td>7</td><td>Update - Works same way as unity Update</td></tr><tr><td /><td target="F:MSCLoader.Mod.Setup.FixedUpdate">**FixedUpdate**</td><td>8</td><td>FixedUpdate - Works same way as unity FixedUpdate</td></tr><tr><td /><td target="F:MSCLoader.Mod.Setup.OnModEnabled">**OnModEnabled**</td><td>9</td><td>OnModEnabled - Called once when mod has been enabled in settings</td></tr><tr><td /><td target="F:MSCLoader.Mod.Setup.OnModDisabled">**OnModDisabled**</td><td>10</td><td>OnModDisabled - Called once when mod has been disabled in settings</td></tr><tr><td /><td target="F:MSCLoader.Mod.Setup.ModSettingsLoaded">**ModSettingsLoaded**</td><td>11</td><td>ModSettingsLoaded - Called after saved settings habe been loaded from file.</td></tr><tr><td /><td target="F:MSCLoader.Mod.Setup.ModSettings">**ModSettings**</td><td>12</td><td>ModSettings - All settings and Keybinds should be created here.</td></tr></table>

## See Also


#### Reference
<a href="N_MSCLoader">MSCLoader Namespace</a><br />