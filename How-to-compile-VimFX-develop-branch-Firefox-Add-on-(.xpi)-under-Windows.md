# How to compile VimFX _develop branch_ Firefox Add-on (.xpi) under Windows

## What you need:
1. VimFX files
2. node.js + npm
3. coffee-script
4. zip archivator

### Step 1: VimFx Files
Navigate to [VimFx develop branch](https://github.com/akhodakivskiy/VimFx/tree/develop)  
Press __Download ZIP__

Unzip to any place that you will find comfortable to navigate to with Command Promt.

### Steps 2-3: easy way if you don't have node.js installed
Install __[Chocolatey](http://chocolatey.org/)__. It's windows package manager.  


Open Command Promt with Admin rights  
Press `Command + X` and then `A` for choice

To install __[NodeJS + NPM](http://chocolatey.org/packages/nodejs)__  
Enter:
`choco install nodejs`  
  
Then for __coffee-script__ enter  
`npm install -g coffee-script`  
This will install coffee-script globally

### Step 4: translating coffee script files to javascript
Navigate to root folder of VimFX using Command Promt  
Then enter `C:\ProgramData\chocolatey\lib\nodejs.commandline.0.10.33\tools\coffee.cmd -cb .`

### Step 5: make xpi file
Go to VimFX/extension folder and zip all files there. Not folder, but contents of it. Rename your .zip archive to .xpi Icon should change to Firefox-like

### Step 6: install extension
Double click. Firefox will launch and install VimFx add-on.
  
***

_This tutorial wouldn't be possible without immense guide and help from [lydell](https://github.com/lydell). Thanks!_