Debugging with an API referenced by your mod is simple, you’ll be able to  get more detailed error messages in the mscModLoader Console with detailed error line locations. 

I'm going to work through the process i found works with the api, 'ModAPI' Do:
* If you haven’t already, make sure you enable debugging for mscModLoader and set up Visual Studios for debugging My Summer Car. 
Check out [piotrulos wiki page for debugging mods](https://github.com/piotrulos/MSCModLoader/wiki/Debugging-your-mods-in-Visual-Studio)
* First, build/compile your api in debug mode.
* From your project’s bin/debug folder, copy the api, '*.dll' and the api’s debug '*.pdb’ files to your msc mods folder
![Picture of highlighted dll + pdb file in mod directory](https://i.imgur.com/c1wkjlH.png)
* Run "Debug.bat"
    * The program should have created a new unity debug file '*.mdb'
        * Delete the api’s program debug '*.pdb' file from your mods folder.
            * From your mods folder MOVE the api, '*.dll' and the api’s unity debug file '*.mdb' to "Mods/References":
![dd](https://i.imgur.com/3E8alwN.png)
* You should be able to debug your mod with Visual Studios and debug the api by setting break points, break conditions, view values, etc.