> [!IMPORTANT] 
> Below debug method works on version **1.3.4 build 360** and **Doorstop 4.4.0** (or newer)    
> Old version is here > [[Debugging your mods in Visual Studio (old)]]

# Prepare for debugging
To start you need to have installed **MSCLoader** first, installed visual studio with unity debugger (if you install using tutorial on this wiki, you mostly have this, check if you have `Debug > Attach unity debugger` option in VS menu)   
* Make sure you are on **Doorstop 4.4.0** if not fully update MSCLoader using MSCLInstaller. (Below method will just crash game on older version of doorstop)    
You can check version at the bottom of MSCLoader settings     
  <img width="419" height="140" alt="doorstop ver" src="https://github.com/user-attachments/assets/652ee456-aa3e-4aa7-9454-9487ea8b6e1b" />
* Open **MSCLInstaller** and on selection screen click "**Show Advanced Options**". Click "Copy debug files" to copy debug symbols converter script to Mods folder. (if you have old debug files it will say first to disable old debug)        
  <img width="263" height="107" alt="debug" src="https://github.com/user-attachments/assets/79aac402-97e1-444e-8ea2-01030d308847" />     
* To enable debugging just launch game with this launch parameters `--doorstop-mono-debug-enabled true --doorstop-mono-debug-address 127.0.0.1:56000` or click here to launch it from browser or create shortcut with this steam url     
`steam://run/516750//--doorstop-mono-debug-enabled true --doorstop-mono-debug-address 127.0.0.1:56000`   
(or for MWC)    
`steam://run/4164420//--doorstop-mono-debug-enabled true --doorstop-mono-debug-address 127.0.0.1:56000`    
  <img width="376" height="63" alt="en" src="https://github.com/user-attachments/assets/397c2c53-dbdf-416e-ac07-aa8aab960c0a" />    

> [!IMPORTANT] 
> Keeping debugging enabled with `--doorstop-mono-debug-enabled true` impacts game performance (sometimes up to 20fps) keep it enabled only when you need it (best way is to use shortcut with steam url to enable only when needed)

# Debugging with breakpoints
* Set your project to `Debug` (remember to use `Release` when you ready to publish your mod)  
![Debug](https://user-images.githubusercontent.com/4009096/76169484-fbff3e00-6178-11ea-8305-7788b61b06b5.png)
* Compile your mod, and copy YourMod.dll and YourMod.pdb to mods folder.
* Run included `debug.bat` folder in your mods folder.
* You can automate this process by using "post-build event command line" in visual studio
  *  Go to `Project > YourMod Properties...` (last option) then go to `Build Events` and in second window paste this:
```batch
if "$(ConfigurationName)" == "Debug" (
copy "$(TargetPath)" "D:\Steam\steamapps\common\My Summer Car\Mods" /y
copy "$(TargetDir)$(TargetName).pdb" "D:\Steam\steamapps\common\My Summer Car\Mods" /y
cd "D:\Steam\steamapps\common\My Summer Car\Mods"
call "D:\Steam\steamapps\common\My Summer Car\Mods\debug.bat"
) ELSE (
copy "$(TargetPath)" "D:\Steam\steamapps\common\My Summer Car\Mods" /y
)

```
(Of course replace `D:\Steam\steamapps\common\My Summer Car\Mods` with your Mods path.)
* You can automate this process further by using "Start browser with URL"
    * Go to "Project > YourMod Properties..." (last option) then go to "Debug" under "Start Action" (at the top) go to      "Start browser with URL" and paste this:
```
steam://run/516750//--doorstop-mono-debug-enabled true --doorstop-mono-debug-address 127.0.0.1:56000
```
(or for MWC)    
`steam://run/4164420//--doorstop-mono-debug-enabled true --doorstop-mono-debug-address 127.0.0.1:56000`    

* This will run the game after building and coping files to Mods directory.
* Now set some breakpoints run MSC and in VS go to `Debug > Attach Unity Debugger`
* In new window click `Input IP` and type IP `127.0.0.1:56000` (auto-filled IP should also work) and press OK  
![IP](https://user-images.githubusercontent.com/4009096/76169439-6cf22600-6178-11ea-99a2-ee1102434ded.png)
* Now play the game until you hit your breakpoint  
![breakpoint](https://user-images.githubusercontent.com/4009096/76169475-d4a87100-6178-11ea-827b-2e9bae4bd608.png)
* Now you can view variables and other values in real-time. To unfreeze game click continue in visual studio until you left all your breakpoints.

> [!IMPORTANT] 
> Some newer versions of VS2022 have a bug when value variables are not displayed, it's bug with visual studio, either downgrade (I think to version lower than 17.10) or wait for microsoft to fix it.