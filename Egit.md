# Egit
Egit is the git-client for eclipse, it works with jgit to do things.  
There are tutorials on the internet, but since I didn't think they were good enough I wanted to make one myself.  
Oh, and because the group usually has problems merging.  
At times there will be embedded images, but for the most part it will just be a description.  
Oh, and since the school-computers are awkward and uses a neolithic-era eclipse-release (indigo) and thus an old version of egit this guide will be using eclipse juno.

## Basics
This guide can also be used by the guys who probably will be working on this next year, so even the basics should be covered.  

### Importing a project and stuff
So, creating a repository is annoying and slow, hell, it isn't even relevant in this case.  
The first part is to create an account on git, which shouldn't be any problem.  
Then that account must be made a collaborator on the project in order to be able to push to it.  
What pushing is I will get to later, chill. It's basically "upload".  
So, right-click somewhere in the project explorer, choose import, select "Project from Git" under the Git-category, then select "Clone URI".  
The URI (which even though it's one letter from it isn't impossible) for this part of the project is  
`https://github.com/genomizer/genomizer-desktop.git`
So paste that, then insert your username and password, in case you mess up read further ahead.  
Select all the branches. "_branches?_" I hear you say, well, git gud or skip ahead and read up on that.  
Then select where to download the project to, your initial branch (the one most work will be done on, and the one you go back to when you're done working on other stuff).  
Oh, and take "Import existing Eclipse projects", and you're ready to start.  