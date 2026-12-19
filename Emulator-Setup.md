# Dolphin

1. Go to `<Documents>\Dolphin Emulator\Config\RetroAchievements.ini`
and append a new entry named
`HostUrl = http://localhost:8000/`
2. Go to the directory where `Dolphin.exe` is located. If there are any `RA_Integration` files:
    1. If you want to be able to edit achievements, see [Patching RAIntegration](#ra_integrationdll).
   2. Otherwise, delete those files.
3. Launch Dolphin, navigate to Tools > Achievements, and type in any desired username and any password.

# RetroArch, DuckStation, others

Most other emulators have no ability to change the RA server name, so we need to patch that in the good old way.

1. Start LAHEE if you haven't already done so.
2. Type `patch <path_to_retroarch.exe>`
    * Example: `patch C:\RetroArch-Win64\retroarch.exe`
3. Launch RetroArch, navigate to the achievements menu, and type in any desired username and any password.

# Manual Patching

1. Download https://github.com/akechi-haruka/hexedit2/releases and place the .exe next to your emulator .exe file.
2. Create a backup copy of your emulator.
3. Open a command prompt in the folder where your emulator is located and execute
   `hexedit2 multi -t StringASCII <file> <file> https://retroachievements.org/dorequest.php http://localhost:8000/dorequest.php`
    * Example:
      `hexedit2 multi -t StringASCII duckstation-qt-x64-ReleaseLTCG.exe duckstation-qt-x64-ReleaseLTCG.exe https://retroachievements.org/dorequest.php http://localhost:8000/dorequest.php`
    * Make sure to replace the .exe file name.
    * You should get at least 1 hit.
4. Launch the emulator, navigate to the achievements menu, and type in any desired username and any password.

Alternatively, you may also just hexedit the string in the target binary manually.

# RA_Integration.dll

This is only required if your emulator loads RAIntegration from `RA_Integration[-x64].dll` or if you want to use
RAIntegration to edit achievements on LAHEE.

1. Start LAHEE if you haven't already done so.
2. Type `patch <path_to_raintegration.dll>`
    * Example: `patch C:\Duckstation\RA_Integration.dll`
    * Note that this file may also be called `RA_Integration-x64.dll`. If both exist, patch both.