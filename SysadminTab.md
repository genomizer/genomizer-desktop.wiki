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

# Implementation
So, I (vb) wasn't sure if I should keep this in a separate page, but since it wasn't going to be that much, and the navigation would be clogged I decided not to  
Man, i keep for- woah, digressing here, in any case, this part will be way more informal  
  
So, the chain is main>|new controller>updateview>updatetabs>sysadminTabUpdate>|GUI.sysadmintabupdate>sysadminTab.setController>|SysadminTab.setContrller>createSysadminTabs
When i write | i mean code from another file, like, with "sysadminTab.setController>|SysadminTab.setContrller" i mean that the local variable sysadminTab's setController is run, which is the code from SysadminTab. umm... or just go ctrl-alt-h on createSysadminTabs and work your way up to see where everything comes from.  
Anyway, a jtabbedpane is made, a changelistener is added from SysadminTabChangeListener, and then some buttons are looped through, and it's in there the tabs are created, like, the code  
`                case ANNOTATIONS:
                    sysadminTabPane.addTab(button.getValue(),
                            buildAnnotationsView());
                    break;`
is run which basically means that the button with the name ANNOTATIONS opens what is created by buildAnnotationsView, a method that just returns a jpanel.  
However, the methods are also added in for example buildAnnotationsView and buildGenomeReleaseView. So if you want to change what buttons do in the sysadmin-tab, go there.  
Oh, and the code that's run when the tabs are pressed is dictated by SysadminTabChangeListener, note however that it's only "change", so if you're in the annotations-view and press annotations nothing happens. Oh, and it just does a case-switch on the names of the buttons something that's kinda slow, wished it could be done with enums or something. 
Also, since all methods is added in SysadminTabChangeListener it's also there that all threading-errors can arise.