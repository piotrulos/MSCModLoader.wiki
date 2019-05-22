# How to use templates
If you installed templates correctly in new project dialog you should see that, when searching for msc:    
![image](https://user-images.githubusercontent.com/4009096/58191787-98765380-7cbf-11e9-9aff-2f5b30d322a1.png)   

Let's go and create this I named my Mod **TestMod**.

![testmod](http://i.imgur.com/IX9qBgp.png)

* Go ahead and click `TestMod.cs` (or whatever you named it) on the right.

![TestMod2](https://i.imgur.com/l20reio.png)

* There are errors but don't worry, this is ok.
* I think you already used **MSCPatcher** and installed **MSCLoader** on My Summer Car?
* If yes go ahead, on the right menu (Solution Explorer), **Right Click** on references and click **Add Reference...**
* In the new window click **Browse...** on the bottom

![browse](http://i.imgur.com/rMqtyHj.png)

* Go to `\Steam\steamapps\common\My Summer Car\mysummercar_Data\Managed` and select two needed .dlls

**These are:** `MSCLoader.dll` and `UnityEngine.dll`

You may also add: `UnityEngine.UI.dll` and `PlayMaker.dll` if you will be using them.

![ok](http://i.imgur.com/S9fLcI8.png)

* Reason for point directly to MSC folder is: you will always have up to date version of .dlls 
* Click **Add** and then ok on Reference manager and BAM you are good to go.

![SUPA DUPA](https://i.imgur.com/1cDfh1j.png)

**NOTE:** When building mod, always make sure you are on **Release** and to prevent included .dlls to copy to output folder, select **copy local** to **false** on them
![info](https://i.imgur.com/1CbdZWe.png)
