## Step 1
Download Archive with SDK file and unzip. Notice two folders, one names `Build` and the other named `TemplateData` The `Build` folder contains generated SDK binaries and the `TemplateData` contains loading screen resources and the Ambiarc JS side implementation. 

## Step 2
Locate the generated SDK binaries in the project you are updating:
[SDK FIles](https://drive.google.com/file/d/1-9Pas_fAqFH5YgdOxuB0CnJfYitccmCP/view)
Remove these binaries and replace them with the binaries from the `Build` folder in step 1.

## Step 3
If you have not modified your loading screen, you can replace your local `TemplateData` with the one from step 1. If you modified your loading screen, you will need to locate the `ambiarc.js` file within `TemplateData` and replace your local `ambiarc.js`.

## Step 4
Locate your embedded map file. In Ambiarc projects this is usually called `map.html`.


