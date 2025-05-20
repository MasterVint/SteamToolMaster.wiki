## Windows
1. Download the latest version of SteamToolMaster from https://github.com/MasterVint/SteamToolMaster/releases <br>
It should be named something like "*windows_stmtool_x_y_z.zip*"

2. Extract this .zip file to a new empty folder* the folder name doesn't matter

Now you should have a functioning version of the program, but you'll need to be in the same directory for the computer to be able to find the program
```
D:\windows_stmtool_1_2_0>stmtool
usage: stmtool [ tradeprice ] [ kitmaker ] [ setkey ] [ editalias ]

D:\somewhere_else>stmtool
'stmtool' is not recognized as an internal or external command,
operable program or batch file.
```
<br><br>To fix this we will need to add the folder where our program is located to the system or user's path variables. In our case we will need to add "D:\windows_stmtool_1_2_0" since that's the location of our program<br>

>On windows go unto "Environment Variables", find "System Variables" and find then Select "PATH" and click "Edit" then "New" and enter your new folder's path and click "OK" on all windows. This will allow windows to find your program from anywhere on your computer.

Open up a new commandline and call stmtool, now independent of commandline directory, it should work as expected<br>
```
>stmtool
usage: stmtool [ tradeprice ] [ kitmaker ] [ setkey ] [ editalias ]
```





*We extract to an empty folder because when you're trying to call steamtoolmaster in your commandline ```>stmtool``` what actually happens is that it looks for all file names in that folder, so lets say you have an file called "supercool.exe" in the same folder,  if you now type "supercool" in commandline, it will trigger and execute that .exe file.

