# Overview

A tab through which a user can upload files. Either creating a new experiment, or adding files to an old one.

**Currently** it allows the location of an existing experiment by searching the name, requiring it spelled out completely. This might be changed later.
Another way to locate an existing experiment is to from the workspace press the _Upload To_-Button.

The tab itself will present the user with the choice of either modifying an old experiment, or creating a new one.

## Modify Existing Experiment
While modifying an existing experiment the annotations of the experiment is shown, and two buttons for browsing, and uploading files presented.

## Create New Experiment
Creating a new experiment allows the user to enter data for the annotations of the experiment. The required ones will be marked and must be entered in order to allow creation of the experiment.
Buttons for browsing files will also be presented, as well as buttons for creating with a subset, or all of the files. The subset of the different files can be selected via small buttons at the right of the file tabs.

## File 
Files are represented as file upload rows, where the name, a progress bar, a dropdown for selecting type, and a closebutton are presented. If _region_ or _profile_ type is chosen, the _Genome Release_ of the file can also be chosen via a dropdown.

## Error Messages
**TODO**: Enter all the error messages. Some may need to be changed to be more informative.

# Implementation
The _UploadTab_ also makes use of _UploadToExistingExpPanel_ for the uploads to existing experiments, and _UploadToNewExpPanel_ for creating them. These also implement the interface ExperimentPanel, which allows the fetching of genomeReleases, and deletion of FileRows. 
The _UploadFileRow_ is used for the progress bar and file representations.
_UploadTabController_ is responsible for the ActionListeners used, and the communication between the view and the model.

## Process
Here the acts available from this tab are briefly presented, along with whatever threads they use, and what other classes they contact.
### SelectFilesToUpload
### AddToExistingExp
### UploadToExperiment
### NewExp
### Select
### Upload
### Ongoing
### UploadSelectedFiles
### SpeciesSelected

# Problems
Some threads seem to be unnecessary, they have apparently added new ones as some kind of default. What they do is also poorly documented and the code could use some refactoring.
**SEVERELY** broken _updateProgress_ Thread started with each new Upload-Tab. This thread will each 100ms check the status of ongoing uploads. The problem is that these never get stopped - meaning that with each login/logout a new updating thread is started...
## Planned Changes
Remove search from upload tab, and make it usable from the search-tab instead. Probably moving directly from search to upload, and not allowing to change experiment under the tab.
Maybe add support for batch upload somewhere, including adding annotations as an excel-file.  