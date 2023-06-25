## DiabloX compiling guide with Visual Studio
1. Both running the game or compiling a build require access to the DIABDAT.MPQ file.  It can be obtained by installing GOG version of Diablo.  Alternatively, it can be copied from a Diablo 1 CD to `C:\Users\[username]\AppData\Roaming\diasurgical\devilution` folder.  The the following three steps are only needed if using the Diablo 1 CD and can be skipped if the GOG version of the game is installed.
   1. Open File Explorer and type `%AppData%` in the address bar to navigate to the Roaming AppData folder
   2. Create a folder called `diasurgical` and then `devilution` inside of it
   3. Copy `DIABDAT.MPQ` from Diablo 1 CD into the newly created devilution folder
2. Install [Visual Studio](https://visualstudio.microsoft.com) (Community is the free version).
   1. During installation make sure to install `Desktop development with C++` workload which includes the required `C++ CMake tools for Windows` and `Windows SDK` components.  The Windows SDK component version that is installed will depend on the currently installed Windows build version.  This component can be installed or updated after updating Windows to the latest version by running Visual Studio Installer and clicking on `Modify`.
   2. After installation there is no need to create or sign in to an account, so click on `Not now, maybe later` and then select `General` for Development Settings.
   3. Close all opened windows of Visual Studio.
3. Install [Git 64bit for Windows](https://git-scm.com/download) with the default installation settings.
4. Install vcpkg.
   1. Open File Explorer and type `%UserProfile%` in the address bar to open user profile folder.
   2. Next type `cmd` in the address bar to open Command Prompt.
   3. In Command Prompt:
      1. Type `git clone https://github.com/microsoft/vcpkg` to clone vcpkg in the user profile folder.
      2. Type `.\vcpkg\bootstrap-vcpkg.bat` to run the vcpkg bootstrap.
      3. Type `.\vcpkg\vcpkg integrate install` to integrate vcpkg with Visual Studio (may require administrator elevation).
5. Install [SMPQ](https://launchpad.net/smpq) 64bit.
   1. Open File Explorer and type `sysdm.cpl` in the address bar to open System Properties.
   2. Next click on the `Advanced` tab and then `Environment Variables`.
   3. Under the `System variables` section click on the row with `Path` in the first column and click `Edit`.
   4. Click on `New` and type `C:\Program Files\SMPQ` to add SMPQ path to the system.
6. Install GitHub Desktop and clone GitHub repository `ikonomov/DiabloX` to `C:\Users\[username]\Documents\GitHub`.
7. Open Visual Studio.
   1. Open a local folder: `C:\Users\[username]\Documents\GitHub\DiabloX`.
   2. Once Visual Studio opens, click on `View > Output` in the Menu bar to open the Output panel.
   3. Click on `File > Open > CMake` in the Menu bar and type `%UserProfile%\Documents\GitHub\DiabloX\CMakeLists.txt`.
   4. Wait for Visual Studio to load.  The Output panel at the bottom of the screen should say `CMake generation finished`.  If warnings show up, restart Visual Studio.
   1. Select `x64-Release` target in the Configuration drop-down list just below the Menu bar.
   2. Wait for Visual Studio to load the files and display `CMake generation finished` in the Output panel for CMake.
   3. Click on Select Startup Item drop-down list and choose `devilutionx.exe`.
   4. Finally click on `Build` in the Menu bar and then select `Build devilutionx.exe`.
   5. When the build is finished the Output panel for Build should say `Build succeeded`.
8. To locate the compiled files, open File Explorer and type `%UserProfile%\Documents\GitHub\DiabloX\build\x64-Release` in the address bar.  The following files are needed from this folder in order to run the game and must be present in the same folder as devilutionx.exe:
   1. `devilutionx.exe` (used to run the game)
   2. all the `.dll` files
   3. `devilutionx.mpq`