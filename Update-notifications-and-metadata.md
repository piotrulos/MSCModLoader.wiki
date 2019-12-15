Starting in **MSCLoader 1.1** you can add more info for your mods, like: custom icons, descriptions, download links, mod conflicts, required mods, etc.   
This feature doesn't need any code changes, so everyone will benefit this feature as soon as you publish it.   
This feature brings back also update notifications if you release new version of mod.   

## How to create metadata for your mod
Make sure you running MSCLoader 1.1 or later, open console in main menu by pressing `~` key by default, and type this command:   
* `manifest create YourModID` (replace YourModID with correct modID)   
![](https://user-images.githubusercontent.com/4009096/62412316-fcdb5a80-b600-11e9-944c-235e13a64d1a.png)    
Your metadata file is created and ready to upload.
* Go to [This website](http://my-summer-car.ml:4000/) and login via steam 
* After you logged in you can upload file you created in first step  
Go to `Steam\steamapps\common\My Summer Car\Mods\Config\Mod Metadata\` to find your modID to upload
* If your file is successfuly uploaded you can now go to "My Mods" in top menu and you should see something like that   
![](https://user-images.githubusercontent.com/4009096/62412430-a7a04880-b602-11e9-96c9-5d36033711a2.png)   
This means that mod info is uploaded but not yet public.
* You can now click your mod and fill any info you need, all fields are optional so just left field blank if you don't want it.
* After saving changes your mod info will be public.
* Repeat this steps for any new mod you release   
![](https://user-images.githubusercontent.com/4009096/62422913-653a4280-b6ba-11e9-9bf5-3ce7f6463ecd.png)


## How to update metadata for your mod
If you just want to update description, icon, link etc. you can just login back, select your mod and change info you need.   
If you made a new version of your mod, and want to make notification do this steps **after** you release your mod update.   

Open console in main menu by pressing `~` key by default, and type this command:  
* `manifest update YourModID` (replace YourModID with correct modID)   
* Go to [This website](http://my-summer-car.ml:4000/) and login via steam (if you are logged out)
* Upload updated file from `Steam\steamapps\common\My Summer Car\Mods\Config\Mod Metadata\`
* If your file is successfuly uploaded your new version is now public, and everyone with older version will get notification.
