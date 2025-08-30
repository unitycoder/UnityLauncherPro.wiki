# Instructions

## Video Guide (doing initial setup)
- https://www.youtube.com/watch?v=N3X9W430Kj0

## Getting Started : Initial Setup
- Download latest Release, unzip it and run UnityLauncher.exe (there is no installer, its standalone executable)
- If you cannot start exe, need to Unblock it first. Right click on the Exe file, Select Properties and Check [x] Unblock box and press Apply<br>
![image](https://github.com/unitycoder/UnityLauncherPro/assets/5438317/a9953814-89d2-41d2-adc1-a55c58986cda)
- On the first run, go to Settings Tab
- Assign "Unity Installation Parent Folders". This is list of folders, under which your Unity installations are located
- Launcher will then search for any "YourParentFolder\UnityXYZ\Editor\Unity.exe"-files
- For example: if you have installed Unity versions under "C:\Program Files\Unity\Hub\Editor" or "C:\Program Files\", Browse and Add that "root" folder (you can add multiple folders, if you have unity versions installed on other drives)
- Example image: I have unity installation folders below these locations ![image](https://user-images.githubusercontent.com/5438317/206923060-5f70a0d8-f702-4af2-a275-c3d625b23fba.png)

## Special Keys
- **Return/Enter**: Open selected project
- **ESC**: Clear search
- **Arrow Keys** : Move in the recent projects grid (up/down for rows and left/right for cells)
- **Page Up/Down** : Jump page in the recent projects grid
- **Home/End** : Go to first/last item in the recent projects grid
- **Del** : Remove selected project from the list (Only removes item from list, doesn't delete folder from disk)
- **F5**: Refresh. (Depends on current tab. Refresh project/editor/updates list)
- **F2**: Rename project title (only if enabled in settings)
- **Alt+E** : Open Explorer for current recent project or editor folder
- **ALT+Q** : Kill selected project Unity (if it was launched from here)
- **Hold Left Shift Down** : When opening project from Explorer, to force Unity Version select window open (useful if you want to see what version this project is, or want to upgrade it and its not in recent projects list)

## Settings
![Image](https://github.com/user-attachments/assets/fa4e004a-f3c6-47d5-996f-9b603048ad18)

### Projects
- **Search project path also** : Search matches from project path, useful if want to search by folder name
- **Enable Project title rename F2** : Doesn't rename actual file project folder, but saves custom title in ProjectSettings/ProjectName.txt
- **Show current target platform** : Shows platform column in project list
- ![image](https://github.com/user-attachments/assets/008ba5ed-e013-4325-86ec-230ef5987968) 
- **Enable platform selection** : enables dropdown in the project list to switch platform
- **Show commandline arguments column** : Shows column for custom project commandline params
- **Show git branch column** : Shows column for project git branch info and option for "Check for Plastic branch"
- **Search Parent Folders for branch info** : Check parent folder for branch info (for example if your unity project is part of another project, its not in the root folder)
- **Ask name for New Project** : If disabled, uses automatic quick project naming
- **Show SRP column** : Displays Render Pipeline column
- **Show projects that don't exist on disk** : List in recent projects, even if the project folder is missing (useful for remembering where you had the project that was moved elsewhere in folders)
- **Maximum recent projects count** : How many recent projects you want to keep (Unity Hub maximum is 40)
- **Project name**:
    - Folder or ProjectName.txt : Takes project title from project folder, or from if ProjectSettings/ProjectName.txt if it exists
    - Settings ProductName : Takes project title from Project player settings ProductName field
- **Maximum Recent projects count** : Original Unity limit was 40 recent projects, projects over that are saved into app settings
- **Use Init script for new projects** : Your init file (must be inside application /Script/ folder) https://github.com/unitycoder/UnityInitializeProject and https://github.com/unitycoder/UnityLauncherPro/wiki/Initialize-Project-Script
- **Root Folder for New Projects** : When you click &quot;Create Project&quot; in main page, new project is generated under this path+UnityVersion (eg. /2017a/)
- **WebGL Relative Build Path** (inside Builds/) : For running webgl server on selected project, you can set additional folder where your webgl builds usually are, so that browser will automatically open the build index.html

### UI
- **Use human friendly last modified date** : Displays last modified date as "9 minutes ago, 2 days ago" etc.
- **Date format** : set your custom date formatting string here (textbox is colored red, if its invalid) See [reference](https://docs.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings).
- **Load custom theme** : You can set your custom theme file here https://github.com/unitycoder/UnityLauncherPro/wiki/Custom-themes

### General
- **Minimize to tray** : When window is minimized, hides application into taskbar icon area
- **Close after opening project** : Closes launcher after running project (not really useful)
- **Close after launching from Explorer** : Close launcher after running from commandline or Explorer (recommended)
- **Allow single instance only** : Activates already running instance, instead of starting another application instance
- **Use Unity Alpha Release Notes Site (only for final versions)** : Displays release notes here https://alpha.release-notes.ds.unity3d.com
- **Use Unofficial Release Watch List (for latest downloads)** : Checks recent releases from https://github.com/unitycoder/UnofficialUnityReleasesWatcher/blob/main/unity-releases.md
- **Disable UnityHub launch at Editor start** : Creates dummy UnityHub IPC port to disable hub from starting (This will cause you to be logged out in Editor)
- **Streamer mode** : Hide project name, folders and branch (if you want to hide those screen recording/streaming)
- ![image](https://github.com/user-attachments/assets/c4eec7c0-85af-4481-af41-4731c23ea843)


### System
- **Register Explorer context menu** : Install registry entry for Explorer context menu (Recommended, it helps a lot)
- **Run this app automatically on startup** : adds registry entry to run at start (and optionally as minimized)
- **Initial webgl server port** : When launching unity local webglserver, uses this port, if not available then +1
- **Shortcut .bat files folder** : If you create shortcut for project, .bat launch files are saved here
- ABD args: ADB commandline arguments
- **Patch Hub editors.json** : If want to install modules from Unity Hub https://github.com/unitycoder/UnityLauncherPro/issues/23

### Recent Projects / Context Menu
- Copy Unity Version : Copies selected row Unity version to clipboard
- Copy Project Path : Copies selected row project path to clipboard
- Show in Explorer : Opens Explorer in the Project folder
- Open PersistantDataPath : Opens Explorer in the ..AppData\LocalLow\PublisherName\ProjectName folder (player.log file is here)
- Create ShortCut to Desktop : Creates batch file and shortcut to launch this project directly from the shortcut icon
- Kill Process : Kills selected Unity instance (if its running)
- Start WebGL server : Launches webserver with webgl build (if it exists in assigned webgl folder path)
- Install & Run latest APK : Installs latest APK file to connected Android device (*requires ADB to be on PATH)
- Build/Android, Build/IOS : Builds project from Commandline (Doesnt work if project is already open in Unity editor)
- Build/Custom : Runs custom build script (works only if it exists in the project) *https://github.com/unitycoder/UnityLauncherPro/pull/199
- Tools/Exclude Path from Defender : Runs powershell script to ignore this project folder from Windows Defender
<img width="241" height="280" alt="image" src="https://github.com/user-attachments/assets/1e8b0154-9d71-4274-ae8e-7362af2e2877" />

### Setting ADB to be available from PATH variable
This is needed, if you want to use the 1-click ADB Logcat button
- Type Environment in Windows start menu to open "Edit the system environment variables"
- Click "Environment variables"
- System variables, select "PATH", click EDIT
- Click NEW, browse for your ADB folder (if you have installed it manually, it can be like C:\sdk\Android\android-sdk\platform-tools")
- Save, close those windows
- Restart UnityLauncherPRO

### Tips
- If you install all your Unity Editors under single folder, scanning the editors at startup could be faster (since every folder inside "installation folders" is checked if it contains unity.exe), so try using "c:\program files\U\unity2022_1" instead of default "c:\program files\unity2022_1", so then only folders inside "c:\program files\U\*" are scanned for editors.