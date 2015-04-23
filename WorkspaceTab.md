# Overview
The workspace is where experiments are handled.  
Things are added to the workspace from the search-tab, so the user needs to go to upload, create a new experiment, upload it then go to search and add it to workspace.  
In any case, in the workspacetab experiments that the user works with can be viewed.  
The user can also choose some options, Delete from database, Remove from Workspace, Download, Upload to and Process.

## Upload to
Choosing an experiment then clicking "Upload to" instantly takes the user to the upload-tab where the experiment in question will already have been selected.

## Process
Choosing an experiment and pressing "To process" open the processtab and the files of the experiment is added to the "Files"-area.

## Download
Selecting an experiment and pressing "download" opens a prompt where the user can choose a folder to download all the files into.  
If the user chooses a file the same thing happens but just the file in question is downloaded, don't know if it's possible to select and download multiple files (with shift or something).  

## Remove from workspace
Removes the experiment from the workspace

## Delete from database
Completely deletes the experiment, should probably have some better security to it, like "you need to be the author or be sysadmin" or something.