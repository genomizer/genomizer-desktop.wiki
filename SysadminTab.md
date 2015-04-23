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
