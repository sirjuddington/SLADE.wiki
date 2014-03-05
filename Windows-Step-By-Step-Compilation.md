*This page is WIP*

## 1. Setup and Install Tools

### Install Visual Studio

Download VS2013 Express for Windows Desktop from [[here|http://www.visualstudio.com/downloads/download-visual-studio-vs#d-express-windows-desktop]]. Installation should be relatively straightforward, as there are no real installation options. It's a reasonably large download so may take a while.

### Install TortoiseGit

Download TortoiseGit from [[here|https://code.google.com/p/tortoisegit/wiki/Download]] and install it using default settings.

For TortoiseGit to work, you'll also need to download and install Git for Windows from [[here|https://code.google.com/p/msysgit/downloads/list]]. Get the latest 'Full Installer', and you can uncheck the 'Windows Explorer Integration' option during setup if you don't want to clutter up your explorer context menu with git stuff you probably won't use.

## 2. Setup Required Libraries

Create a folder somewhere on your hard drive to contain all the libraries and SLADE sources, if you don't already have something like this. For example purposes, this guide will assume the directory created is `C:\Dev`. Within this folder, create another one for all the libraries, eg. `C:\Dev\Libs`

### wxWidgets

Download the latest wxWidgets (Windows 7z) release from [[here|http://wxwidgets.org/downloads]] (currently 3.0.0). Extract the 7z to the libs folder, eg. `c:\Dev\Libs\wxWidgets-3.0.0`

Next, open the wxWidgets folder and open the file `build\msw\wx_vc10.sln` within. It should open in VS2013, click OK to upgrade the solution.

On the toolbar there should be a dropdown menu with 'Debug' selected - change this to 'Release' instead, then select 'Build->Build Solution' from the menu.

### SFML

### FluidSynth

### FreeImage

## 3. Download SLADE Sources and Compile

Open the folder created at the start of Step 2 (`C:\Dev`). Copy the following URL to the clipboard: `https://github.com/sirjuddington/SLADE.git`

Right click within the folder and select 'Git Clone...' - the previously copied URL should automatically show up in the URL text box. Click OK to get the SLADE sources.

Open the file SLADE-VS2012.sln 

Change 'Debug' to 'Release'