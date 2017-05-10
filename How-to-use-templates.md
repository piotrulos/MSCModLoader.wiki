# How to use templates
If you installed templates correctly under `File > New > Project` you should see that
![MSCLoader Mod](http://i.imgur.com/4B02trg.png)
Let's go and create this I named my Mod **TestMod**.

![testmod](http://i.imgur.com/IX9qBgp.png)

* Go ahead and click `TestMod.cs` (or whatever you named it) on the right.

![TestMod2](http://i.imgur.com/dY9htQy.png)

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

![SUPA DUPA](http://i.imgur.com/xy4ZEuv.png)

**NOTE:** When building mod, always make sure you are on **Release** and to prevent included .dlls to copy to output folder, select **copy local** to **false** on them
![info](http://i.imgur.com/aVX6h5M.png)
