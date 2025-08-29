This guide was original written by Werlon, thank you!

PvZ Fusion Linux Guide
To play PvZ Fusion on Linux, you'll need to follow some extra steps. Don’t worry—read this guide carefully, and you’ll have it running in no time.

If you only want the Chinese version, stop after Step 2.5.
If you want the English version, follow all the steps.

Prerequisites
Make sure you’ve installed the following before starting:

The latest PvZ Fusion version 
Steam
*Proton Experimental (via Steam)
While other versions may work, 
PvZ Fusion v2.1.4 Patch 2** has only been tested with Proton Experimental.
Protontricks (required only for the English version)
Install Protontricks via your application store or package manager. If these options don’t work, build it from source: [Protontricks GitHub](https://github.com/Matoking/protontricks).

Installation Instructions
Extract the game files
Extract only the “Game Files” folder from the game zip into your desired directory.
Optionally, rename the folder. For this guide, we’ll use the ~/Games/ directory and rename the folder to “PvZ Fusion”.
Final directory example: ~/Games/PvZ Fusion/.
The folder should contain PlantsVsZombiesRH.exe, version.dll, and other game files.

---

Add the game to Steam as a non-Steam game
Launch Steam and go to your Library.
In the bottom-left corner, click Add a Game → Add a Non-Steam Game.
In the window that appears:
Click Browse..., navigate to the folder where you extracted the game, and select PlantsVsZombiesRH.exe.
Click Add Selected Programs.

---

2.5. Enable Proton Compatibility Layer
In Steam, locate the game in your Library.
Click the gear icon (or right-click the game) → Properties....
Under Compatibility, check Force the use of a specific Steam Play compatibility tool and select Proton Experimental.

For the Chinese version, you’re done! The game should now launch and be playable.

For the English version, continue to the next steps.

--- 
Use the native version library in the Proton prefix
#### Prerequisite:
Run the game at least once in Chinese to verify it launches correctly.

---

Method 1 (Recommended):
Open Protontricks.
Select PlantsVsZombiesRH.exe (or the name you used in Steam), and click OK. Ignore any warnings.
In the next window:
Select Default Wine prefix and click OK.
Choose Run winecfg and click OK.
In the winecfg window:
Ensure Windows Version is set to Windows 10. If not, change it and click Apply.
Go to the Libraries tab, find version in the dropdown, and click Add.
Click Apply again but leave Protontricks open.

---

Method 2 (Alternative):
In Steam, open the game’s Properties.
Under Launch Options, add the following line: "WINEDLLOVERRIDES="version=n,b" %command%"

Install dotnetdesktop6 in the Proton prefix
Open Protontricks again.
Select the game and the Default Wine prefix.
Choose Install a Windows DLL or component and click OK.
In the new window:
Scroll down, select dotnetdesktop6, and click OK.
Complete the installation process (it will run twice).

Once done, Protontricks will reopen, indicating the process is complete.

---

Launch the game
The game should now launch with the English translation!
A MelonLoader terminal will appear while launching. To hide it, add the following to the game’s Launch Options in Steam: "--melonloader.hideconsole"
 

Alternative Installation Guide
If none of the guides above doesn't work, try this:
Prerequisites
[The latest PvZ Fusion version](https://discord.com/channels/1320410104587227147/1320508725517226036) extracted in a directory, the guide uses $HOME/Games/PvZ Fusion/
Have the wine package installed.
Have the winetricks package installed. (optional)

---

Get the required dependencies.
Method 1 (Recommended):
Open winetricks.
Choose Select the default wineprefix and click OK
To install DotNet6:
Select Install a Windows DLL or component and click OK.
In the options given, select dotnetdesktop6 and click OK.
To apply the "version" library:
Select Run winecfg and click OK.
Ensure Windows Version is set to Windows 10. If not, change it and click Apply.
Go to the Libraries tab, find version in the dropdown, and click Add.
Click Apply
You can close winetricks by clicking Cancel two times.

---

Method 2 (Alternative):
To install DotNet6
Enter the _Redist folder and run the WindowsDesktop-Runtime executable with wine.
Example command with a terminal within the _Redist folder: wine WindowsDesktop-Runtime-6.0.18-WIN-x64.exe
To get the "version" DLL working.
Run winecfg in your terminal.
Ensure Windows Version is set to Windows 10. If not, change it and click Apply.
Go to the Libraries tab, find version in the dropdown, and click Add.
Click Apply
Click OK
Alternatively apply WINEDLLOVERRIDES="version=n,b" before your wine command

---

Launch the game
Open a terminal in the game's Game Files folder.
Type: wine PlantsVsZombiesRH.exe and press enter. The game should now be running.
You can give the --melonloader.hideconsole option to remove the cmd appearing wine PlantsVsZombiesRH.exe --melonloader.hideconsole


Make a shortcut (Optional)
Create an sh file in the PvZ Fusion/ directory such as LaunchFusion.sh
Edit it and type:
#!/usr/bin/env bash
wine "Game Files/PlantsVsZombiesRH.exe" --melonloader.hideconsole

Open the game by running the script.

Credits to Dimardan for this part of the guide.