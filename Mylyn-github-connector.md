# Overview
Ok, so, "Why?" is the first question.  
Because it's baller, and fast, and... good...?  
Like, everything you can do with github issues on github you can do in mylyn, but it's better since you can go to the code faster.

## Installing
The setup/install is annoying though, but it's worth it.  
I don't know how it is on the unicomps, but if it is just skim this instead.  
Start by pressing the arrow next to "new task" in the Task List-view, and select "Add Repository..."  
![](http://a.pomf.se/zbvigr.png)  
Doing this opens a dialog, if you now only see "Bugzilla" it means the github connector isn't installed.  
So go to the eclipse marketplace, and install the mylyn github connector.  
Oh, it says "No repository found"?  
I'm pretty sure that is because it's missing stuff, so go there manually, go to install new software, site: http://archive.eclipse.org/egit/github/updates-2.3  
Now it might say "missing stuff", which is good, so insert http://download.eclipse.org/egit/github/updates instead.  
Oh, that doesn't work because you're missing stuff?  
Well install/update to the latest Egit.  
Now then, now it should work, if you take add repository GitHub Gists, Issues and Pull Requests should also exist in that menu.  
## Setup
Now that it's installed and you can see "Github issues" as an option select that, now a new window appears.    
As server add https://github.com/genomizer/genomizer-desktop  (notice the lack of .git)
Make sure to enter your github username and password, to make sure you entered it correctly press "Validate Settings" in the lower left corner. Don't change any other setting.  
When it asks about creating a new query do it.  
If now causes some form of error, cancel, delete the repository from the "Task Repositories" view and add it again.  
As a title to the query just type "Open", then just press accept.  
Now all the issues from github will be in eclipse, and you can comment, create new, mark as finished etc. Without any problem.  