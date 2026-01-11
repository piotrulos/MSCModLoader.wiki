# Visual Studio 2022/2026 unity tools
>[!Important]
>Read this text

Seems like VS2022/2026 unity tools no longer comes with "unity 3.5" target pack. You can still use .net framework 3.5 target pack. But if you want maximum compatibility you need to install manually old version of unity tools [https://marketplace.visualstudio.com/items?itemName=SebastienLebreton.VisualStudio2015ToolsforUnity]( https://marketplace.visualstudio.com/items?itemName=SebastienLebreton.VisualStudio2015ToolsforUnity)    

If above link doesn't work here is copy on [archive.org](https://archive.org/download/vstu2015/vstu2015.msi)

# Install Visual Studio for MSCLoader
Here is how to install basic components for Visual Studio if you only want create mods for My Summer Car

1. Download Visual Studio community [here](https://www.visualstudio.com/thank-you-downloading-visual-studio/?sku=Community) it's free. (check also the above note for VS2022)
1. Open installer and wait for window when you can select components
1. Under **Mobile & Gaming** select **Game development with Unity**, You don't need full Unity editor uncheck that option on the right (screenshoot below)
![install 1](http://i.imgur.com/J8k5Kgb.png)
1. You also need **.NET desktop development** and **uncheck** all optional modules, since we don't want them. (screenshoot below)
![install 2](http://i.imgur.com/aSIx9J3.png)
1. Since unity uses 3.5 version of .Net framework, we also need that
1. Go to **Individual Components** and select **.Net Framework 3.5 development tools** (screenshoot below)   
![install 3](http://i.imgur.com/Kdk0SCw.png)
1. Now hit install and wait.   
**NOTE:** You may also need to enable .net framework 2.0 and 3.5 in windows "turn windows features on or off" screen      
![hq720](https://github.com/user-attachments/assets/deacd99f-50a2-4f3a-87b2-f8d845815775)          

1. After you installed you are good to go [next](https://github.com/piotrulos/MSCModLoader/wiki/Install-template-for-Visual-Studio).
![installed](http://i.imgur.com/FCJBZPX.png)