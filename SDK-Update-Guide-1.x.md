### Notes: 
* Generated SDK binary filenames change on each map update. So do not use the filenames in this guide to find your own SDK files.
* Create a backup of your own files before following this guide.

## Step 1: Download the SDK and Unzip
Download an archive from [the release page](https://github.com/Ambiarc/Feedback-Tracker/releases/tag/1.2.121) and unzip. Notice two folders, one named `Build` and the other named `TemplateData` The `Build` folder contains generated SDK binaries and the `TemplateData` contains loading screen resources and the Ambiarc JS side implementation. 

## Step 2: Replace Your Projects Old Generated SDK Binaries
Locate the generated SDK binaries in the project you are updating. They should look similar to the following and are usually located in a single folder on their own:

![SDK Files](https://github.com/Ambiarc/Feedback-Tracker/blob/master/generated_files.png?raw=true)

The filenames are generated so they will be named differently but will have a similar format. Remove these binaries and replace them with the binaries from the `Build` folder from Step 1.

## Step 3: Update your ambiarc.js file
If you have not modified your loading screen, you can replace your local `TemplateData` with the one from Step 1. If you modified your loading screen, you will need to locate the `ambiarc.js` file within `TemplateData` and replace your local `ambiarc.js` file.

## Step 4: Update References to Generated SDK Binaries
Locate your embedded map file. In Ambiarc projects this is usually called `map.html`. In the file you will notice two references the generated SDK binaries. One being a JS file and the other being a JSON file.

![file 1](https://github.com/Ambiarc/Feedback-Tracker/blob/master/sdk_file_1.png?raw=true)

![file 2](https://github.com/Ambiarc/Feedback-Tracker/blob/master/sdk_file_2.png?raw=true)

Replace the JSON file reference with a reference to your updated JSON reference and do the same for the JS file. 



