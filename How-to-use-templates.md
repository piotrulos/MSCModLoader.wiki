# How to use templates
If you installed templates correctly in new project dialog you should see that, when searching for msc:      

![image](https://user-images.githubusercontent.com/4009096/58191787-98765380-7cbf-11e9-9aff-2f5b30d322a1.png)   

Click **next**...    

![obraz](https://user-images.githubusercontent.com/4009096/115608093-17c69480-a2e6-11eb-82df-35864bfd88e4.png)

I used default name **MyMod1**. Click **Create**

* Go ahead and click `TestMod.cs` (or whatever you named it) on the right.

* There are errors but don't worry, this is ok.
* I think you already used **MSCPatcher** and installed **MSCLoader** on My Summer Car?
* If yes go ahead, on the right menu (Solution Explorer), **Right Click** on references and click **Add Reference...**
* In the new window click **Browse...** on the bottom


* Go to `\Steam\steamapps\common\My Summer Car\mysummercar_Data\Managed` and select two needed .dlls

**These are:** `MSCLoader.dll` and `UnityEngine.dll`

You may also add: `UnityEngine.UI.dll` and `PlayMaker.dll` if you will be using them.

* Reason for point directly to MSC folder is: you will always have up to date version of .dlls 
* Click **Add** and then ok on Reference manager and BAM you are good to go.

**NOTE:** When building mod, always make sure you are on **Release** 