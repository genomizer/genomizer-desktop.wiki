# Overview  
The easily most straight-forward tab.  
Here the user can search for experiments, the query-builder can do everything the user can do manually (I think, not sure), wait, no, the query-builder isn't as good, will add issue and link soon  
  
The query-builder operates by having multiple search-options, for example, the user can add a search option where "ExpID" contains "a", this adds a[ExpID] to the query-field in the top.  
The user can either use the query-builder or enter a query manually, then either press a button for searching or a button for clearing the query-field and all the search-options from the query-builder.
  
The user can leave the query-field blank to get all the experiments, it's also possible to add NOT to multiple options to filter things out in case the user only know for example that it contains "exp" and is not an "RNA-seq"-experiment.  
  
Once the user has searched for experiments they can be added to the workspace and from there for example deleted, will talk more about that in the workspace-section.

# Implementation
  
First off a bunch of setups are run, it's also here actionlisteners and things, after that it's just to show the view, clear the searchfield and set the active tab, regular and boring stuff.  
  
## setUpQuerySearchTab
initiates a button, then sets up the annotations-array, which is just a name, a string-array and a boolean. 
The rows are stored in a CopyOnWireArrayList, basically a thread-safe ArrayList.  
No threading takes place here, nor are any listeners added.
  
## setUpSearchHeader
Now things start to actually happen.  
Here the bar at the top is setup, like, the one where you choose manual or... builder/whatever, and search and clear, the bar that can't handle the screensize slightly above minimum.  
Flowlayout, then things happen.  
First the searchButton is created from the CustomButtonFactory, the clearButton from the same place, then something bad happens, the clearbutton is given an actionlistener, which runs on the gui-thread, pretty bad.  
  
The next two setups both run one line of code.  
  
So since this tab actually gets the listeners and such from controller those will now be laid out.  
As usual main creates a controller which creates controllers.  
## QuerySearchTabController
Only has 3 listeners, pretty little, wait, isn't it...  
Oh wow, there are a ton of things wrong here, first of all, there are listeners everywhere in QuerySearchTab.
