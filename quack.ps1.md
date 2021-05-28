# Background
This is a Windows Powershell script that helps automate the mod's compilation. Compiling and recompiling the mod usually requires manually opening up Duck Game through Steam. [quack.ps1](https://github.com/chrischang5/Duck-Game-IGHXY-Mod/blob/main/quack.ps1) abstracts this process into a one-click action.

# Functionality
The script checks if the Duck Game process is running and starts it up if the process does not exist. If the process already exists, the process is killed and restarted.

# Command-Line Parameters
Duck Game supports a few command-line parameters that change Steam startup behavior, in Steam known as Launch Options, that can influence the functionality of the game and can help with troubleshooting. They are described [here](https://duckgame.fandom.com/wiki/Command_Line_Parameters).

To speed up development, I used the following command-line parameters

|Launch Option   |Effect   |
|---|---|
|-nointro   | Skips the intro   |
|-nofullscreen	| Launch Duck Game in window mode    |
|-startineditor   | Skips the start screen and directly launches the map editor  |

# Considerations
To run the script, I needed to change my system's settings to enable external Powershell scripts.




