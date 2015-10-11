This guide might be slightly out of date. You should probably look at the [tools documentation](https://github.com/akhodakivskiy/VimFx/blob/develop/documentation/tools.md) as well.

## What you need:
1. VimFx files
2. node.js + npm
3. gulp
4. zip archivator

### Step 1: VimFx Files
Navigate to [VimFx develop branch](https://github.com/akhodakivskiy/VimFx/tree/develop)  
Press __Download ZIP__

Unzip to any place that you will be comfortable to navigate to with Command Promt.

### Steps 2-3: easy way if you don't have Node.js installed  
Install __[Chocolatey](http://chocolatey.org/)__. It's a package manager for Windows.


Open Command Promt with Admin rights  
In Windows 8 you can do this by pressing `Command + X` and then `A` for choice  

To install __[NodeJS + NPM](http://chocolatey.org/packages/nodejs)__  enter:
`choco install nodejs`

Then install __gulp__ be entering
`npm install -g gulp`

### Step 4: install dependencies and build extension (xpi) with gulp
Navigate to root folder of VimFX using Command Promt  
Enter `npm install`. Wait until job is finished.  

Then enter `C:\ProgramData\chocolatey\lib\nodejs.commandline.0.10.33\tools\gulp.cmd xpi`  
_**Note**: node.js version can change. Be sure to update command according to it. Command above is actual as of December 15, 2014_

### Step 5: install extension
After gulp finished it's work, go to your VimFX directory and then `build` folder. There you can find your VimFX.xpi  
Double click. Firefox will launch and install VimFX add-on.

***

_This tutorial wouldn't be possible without immense guide and help from [lydell](https://github.com/lydell). Thanks!_  
Also be sure to check [CONTRIBUTING.md](https://github.com/akhodakivskiy/VimFx/blob/develop/CONTRIBUTING.md) file. There you can find a lot of useful information.
