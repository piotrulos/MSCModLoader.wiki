Here is a guide how to install **experimental** native linux support for My Summer Car and MSCLoader.      

First you need to download MSCLoader_linux_experimental.zip, this zip file contains 2 zip files inside `MSC_Linux.zip` and `MSCLoader linux.zip`      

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
![Zrzut ekranu z 2022-08-16 13-16-18](https://user-images.githubusercontent.com/4009096/225414689-8dd9a3be-0535-4e79-9bd5-97cace246b01.png)

**If it doesn't work** - make sure to chmod all executables
* `~/.steam/root/compatibilitytools.d/msc/msc.sh`
* `~/.steam/root/compatibilitytools.d/msc_mscl/msc.sh`
* `~/.local/share/Steam/steamapps/common/My Summer Car/mysummercar.x86_64`
