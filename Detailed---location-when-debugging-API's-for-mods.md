To get more detailed error messages from an api your developing your mod with. I'm going to work through the process i found works with the api, 'ModAPI' Do:
* First copy both the '*.dll' & '*.pdb' files from you debug folder:
![Picture of highlighted dll + pdb file in mod directory](https://i.imgur.com/c1wkjlH.png)
* Run "Debug.bat"
    * "debug.bat" should have created a new file _'*.mdb'_
        * Delete '*.pdb' file from mods folder.
            * Move files, '*.dll' & '*.mdb' to "Mods/References":
![dd](https://i.imgur.com/3E8alwN.png)