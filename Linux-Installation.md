# PvZ Fusion Linux Installation Guide

*Original guide written by Werlon. Alternative method contributed by Dimardan.*

To play **PvZ Fusion** on Linux, you will need a few extra steps. Read this guide carefully and you will have it running in no time.

- If you only want the **Chinese version**, stop after **Step 2.5**.  
- If you want the **English version**, follow all the steps.

---

## Prerequisites

Make sure you have the following installed:

- The latest **PvZ Fusion** version  
- **Steam**  
- **Proton Experimental** (via Steam)  
  - Other versions may work, but *PvZ Fusion v2.1.4 Patch 2* has only been tested with Proton Experimental.  
- **Protontricks** (required only for the English version)  
  - Install Protontricks via your application store or package manager.  
  - If unavailable, build it from source: <https://github.com/Matoking/protontricks>.

---

## Installation Instructions

### 1) Extract the game files
- Extract only the **Game Files** folder from the game zip into your desired directory.  
- Optionally, rename the folder.  
- For this guide, we will use:  
  ```
  ~/Games/PvZ Fusion/
  ```
- The folder should contain:
  - `PlantsVsZombiesRH.exe`
  - `version.dll`
  - other game files

---

### 2) Add the game to Steam
1. Launch **Steam** and go to your **Library**.  
2. In the bottom-left corner, click **Add a Game → Add a Non-Steam Game**.  
3. In the window that appears:  
   - Click **Browse...**, navigate to the folder where you extracted the game, and select `PlantsVsZombiesRH.exe`.  
   - Click **Add Selected Programs**.  

---

### 2.5) Enable Proton Compatibility Layer
1. In Steam, locate the game in your Library.  
2. Click the **gear icon** (or right-click the game) → **Properties...**.  
3. Under **Compatibility**, check:  
   - *Force the use of a specific Steam Play compatibility tool*  
   - Select **Proton Experimental**  

**For the Chinese version, you are done** — the game should now launch and be playable.  
**For the English version, continue below.**

---

## English Version Setup

### 3) Use the native 'version' library in the Proton prefix
**Prerequisite:** Run the game at least once in Chinese to verify it launches correctly.

#### Method 1 (Recommended)
1. Open **Protontricks**.  
2. Select `PlantsVsZombiesRH.exe` (or the name you used in Steam), then click **OK**. Ignore any warnings.  
3. In the next window:  
   - Select **Default Wine prefix** and click **OK**.  
   - Choose **Run winecfg** and click **OK**.  
4. In the **winecfg** window:  
   - Ensure **Windows Version** is set to *Windows 10*. If not, change it and click **Apply**.  
   - Go to the **Libraries** tab, find `version` in the dropdown, and click **Add**.  
   - Click **Apply** again, and keep Protontricks open.

#### Method 2 (Alternative)
In Steam, open the game’s **Properties** → **General** → **Launch Options**, and add:  
```bash
WINEDLLOVERRIDES="version=n,b" %command%
```

---

### 4) Install 'dotnetdesktop6' in the Proton prefix
1. Open **Protontricks** again.  
2. Select the game and the **Default Wine prefix**.  
3. Choose **Install a Windows DLL or component** → **OK**.  
4. In the list:  
   - Scroll down, select `dotnetdesktop6`, and click **OK**.  
   - Complete the installation (it may run twice).  

When finished, Protontricks will reopen, indicating completion.

---

### 5) Launch the game
- The game should now launch with the **English translation**.  
- A **MelonLoader** terminal may appear while launching. To hide it, put this in **Launch Options** in Steam (can be combined with the override above):  
  ```bash
  WINEDLLOVERRIDES="version=n,b" %command% --melonloader.hideconsole
  ```

---

## Alternative Installation Guide (Wine/Winetricks)

If none of the guides above works, try this alternative:

### Prerequisites
- Latest PvZ Fusion version extracted to:  
  ```
  $HOME/Games/PvZ Fusion/
  ```
- `wine` package installed  
- `winetricks` package installed (optional)  

---

### 1) Get the required dependencies

#### Method 1 (Recommended)
1. Open **winetricks**.  
2. Choose **Select the default wineprefix** → **OK**.  
3. To install .NET 6 Desktop Runtime:  
   - Select **Install a Windows DLL or component** → **OK**.  
   - Select `dotnetdesktop6` → **OK**.  
4. To apply the `version` library:  
   - Select **Run winecfg** → **OK**.  
   - Set **Windows Version** to *Windows 10*, then click **Apply**.  
   - Go to the **Libraries** tab, find `version` in the dropdown, and click **Add**.  
   - Click **Apply**.  
5. Close winetricks by clicking **Cancel** twice.  

#### Method 2 (Alternative)
**To install .NET 6 Desktop Runtime:**  
1. Enter the `_Redist` folder.  
2. Run the installer with wine:  
   ```bash
   wine WindowsDesktop-Runtime-6.0.18-WIN-x64.exe
   ```

**To enable the 'version' DLL:**  
1. Run `winecfg`.  
2. Set **Windows Version** to *Windows 10*.  
3. Go to the **Libraries** tab → add `version` → **Apply**.  
4. Alternatively, prepend this when running the game:  
   ```bash
   WINEDLLOVERRIDES="version=n,b" wine PlantsVsZombiesRH.exe
   ```

---

### 2) Launch the game
Open a terminal in the game’s **Game Files** folder and run:
```bash
wine PlantsVsZombiesRH.exe
```

To hide the console window:
```bash
wine PlantsVsZombiesRH.exe --melonloader.hideconsole
```

---

### 3) Make a shortcut (Optional)
Create a file `LaunchFusion.sh` inside the `PvZ Fusion/` directory:
```bash
#!/usr/bin/env bash
wine "Game Files/PlantsVsZombiesRH.exe" --melonloader.hideconsole
```

Then run the script to start the game.

---

## Credits
- **Werlon** — original Linux installation guide  
- **Dimardan** — alternative installation method
