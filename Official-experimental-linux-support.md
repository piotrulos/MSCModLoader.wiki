> [!IMPORTANT] 
> Some people report that this was broken by steam update or some linux changes
> Everything depends on distro or environment you use if it will work or not


Here is a guide how to install **experimental** native linux support for My Summer Car and MSCLoader.      

**KEEP IN MIND THIS IS EXPERIMENTAL**

First you need to download `MSCLoader_linux_experimental.zip` from [Releases](https://github.com/piotrulos/MSCModLoader/releases), this zip file contains 2 zip files inside `MSC_Linux.zip` and `MSCLoader linux.zip`    

Discussion/questions/issues should be discussed in [#164](https://github.com/piotrulos/MSCModLoader/discussions/164)    

# Convert My Summer Car to native linux with steam support
* Close steam (fully)
* Open `MSC_Linux.zip` file
* Drag and drop `compatibilitytools.d` from this zip file into `~/.steam/root/` directory
* Drag and drop everything from `My Summer Car` folder to where your game is installed (most cases `~/.local/share/Steam/steamapps/common/My Summer Car/`)
* Now launch steam
* In steam right click `My Summer Car` go to `properties > compatibility > Select force compatibility` and from list select `My Summer Car (Native)`    
If done correctly it should look like this:   
![Steam compat](https://user-images.githubusercontent.com/4009096/225414414-51e2c84f-870f-4074-a533-d08edd52be84.png)  
* Disable steam cloud for MSC (since steam cloud is configured for windows path AppData path)     

You can now try to launch MSC normally from steam to test if it works, if you see screen like below that means everything works.    
![msc](https://user-images.githubusercontent.com/4009096/225414689-8dd9a3be-0535-4e79-9bd5-97cace246b01.png)

**If it doesn't work** - make sure to chmod all executables
* `~/.steam/root/compatibilitytools.d/msc/msc.sh`
* `~/.steam/root/compatibilitytools.d/msc_mscl/msc.sh`
* `~/.local/share/Steam/steamapps/common/My Summer Car/mysummercar.x86_64`

# Install MSCLoader for native linux build
* **Make sure everything from previous step works before doing this!**
* Open `MSCLoader linux.zip`
* Drag and Drop everything from `My Summer Car` folder into folder to where your game is installed (most cases `~/.local/share/Steam/steamapps/common/My Summer Car/`)
* Chmod `run.sh` to be executable
* Change compatibility mode on steam to `My Summer Car + MSCLoader (Native)`         
![Steam](https://user-images.githubusercontent.com/4009096/225416873-d0c2e0a4-6c4d-489f-90f3-e26267034aa0.png)   
* Now when launching MSC on steam it should launch with MSCLoader.

![scr1](https://user-images.githubusercontent.com/4009096/225417210-0dc6c6ee-39a6-49f6-b7b6-a839abee8da6.png)

# Mod compatibility
Majority of Mods should work without issue, only issues may be with mods that trying to access Windows native APIs.



