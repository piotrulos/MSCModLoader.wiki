Asset bundles allow you to import unity prefabs into you mods, this will save you some time for more complex objects, because you can just configure majoirty of components directly in unity without writting unnecesary code.  

This tutorial is only how to create and import asset bundles, if you want some tutorial for unity engine itself, this is not place for you.  
Best way to start with unity is official documentation ([click here for version 5.0](https://docs.unity3d.com/500/Documentation/Manual/index.html))  

# What do you need?
* [Unity 5.0.0f4 (32-bit) or (64-bit)](https://unity3d.com/get-unity/download/archive) (current unity used in game, kinda old but still can download from archive, go to unity 5.x and scroll all way to bottom) or use [Direct Download Link](https://download.unity3d.com/download_unity/5b98b70ebeb9/Windows64EditorInstaller/UnitySetup64-5.0.0f4.exe) or [This one](https://unity.com/releases/editor/whats-new/5.0.0f4#installs)   
**NOTE:** The old unity licensing system is broken, you first need to install unity 5.6.7f1, then launch it directly (from desktop shortcut, not unity hub) and go through the license activation, then create a project and open it. Then you should be able to use 5.0.0f4.       
* Download `MSC_AssetBundle_Template.unitypackage` file from [Releases](https://github.com/piotrulos/MSCModLoader/releases) this template contains needed exporting script and correct layer configuration for MSC/MWC (including collision matrix)  

# Let's start
* Install unity 5.0.0f4 (Other newer versions will NOT work)
* Create new Project
* Double-click `MSC_AssetBundle_Template.unitypackage` and import it to your project
* Create some prefab (with everything you need, complex objects, animations, etc.)  
* Select created prefab, and on bottom left you should have AssetBundle  
![prefab](https://i.imgur.com/wuY2YGN.png)
* Click on first `None` and select `New...`  
![ab](https://i.imgur.com/faJk9XC.png)
* Name it for example `something.unity3d` and press enter  
![ab](https://i.imgur.com/9Akjn0Q.png)
* Add more things (prefabs,textures,sounds) that you need by just selecting "None" and then name of your bundle `something.unity3d`  
![ab](https://i.imgur.com/WPfqeZO.png)
* If you are done, press anywhere right mouse button, or from top menu select `Assets` and click `Build AssetBundles`  
![ab](https://i.imgur.com/wFaCnjT.png) 
* Wait to finish, and go to your project root folder (you can go there by `right click>Show in explorer`)  
![ab](https://i.imgur.com/RDsLMQE.png)
* Go to folder called `AssetBundles` and grab your file `something.unity3d` this is file you only need (ignore other files)  
![ab](https://i.imgur.com/iaujli0.png)  
![ab](https://i.imgur.com/WoJ8bvh.png)
* Copy this file to your mods Assets folder and import it in code  
```cs
AssetBundle ab = LoadAssets.LoadBundle(this,"something.unity3d");
GameObject go = ab.LoadAsset<GameObject>("test.prefab"); 
//REMEMBER to instantiate your object next.
ab.Unload(false); //unload when you take all items you need.
```
[More options of how can you load AssetBundles](LoadAssets-methods#loadassetsloadbundle)