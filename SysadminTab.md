aka Administration
# Overview
The SysadminTab right now is for editing what annotations exists and... something about genome releases.  
I'll get to that.
The tab has sub-tabs inside it, and they're dynamic, like, they have the same listener and adding more shouldn't even be a problem.

## Annotations
The Annotation-tab is eponymously where annotations are added, edited or removed.
It has a simply table-layout, where the rows are name, types and forced, example:  

| Name        | Types           | Forced  |
| ------------- |-------------| -----|
| experiment type      | RNA-seq,ChIP-chip,ChIP-seq | false |
|Species | Homo sapiens, Drosophilia melanogaster, Mus musculus | true|
|comments | freetext | false|

The Name is self-explanatory.  
  
Types is either what options the user has when choosing to add said annotation or if it's freetext.  
In the case of Species the user can choose between Homo sapiens, Drosophilia melanogaster and Mus musculus.  
Freetext just means that the user can write anything the user wants.  
  
Forced refers to if the user must choose that annotation, since Species is forced the user must choose an alternative among the options for Species.  
  
  
The user can also search for annotations, using the name of the annotation.  
  
## Genome Files
The Genome Files tab is where Genome Releases are managed, it is also here the sysadmin can add species...?
Ok, the Genome Files area is broken.  
For example: There's an area called "Add new species" where there's a textfield called "Species", right next to that is a button called "Add".  
However, the listener for the panel doesn't even have a case for that button, so you can't "Add" anything to anywhere.  
In any case, there's a table where with Version and Species:  

| Version | Species |
| ------------- |-------------|
| 1      | Drosophilia melonogaster |
  
No idea what "Version" means though.  
  
In any case there's also an area called "Add new genome release" where the sysadmin can input a version in freetext, a species and genome files for said genome release.  
  
Not sure how that works though.