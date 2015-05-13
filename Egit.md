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

### Actually doing stuff 101
Git is a pretty advanced thing, it's not just "a thing you use when programming", nor is it _just_ revision control, it's as Linus said "the stupid content tracker".  
I'll only explain how git it used, not what it is, but I still need to mention some things.  
In git every version of a file isn't stored, but rather, the differences are stored, so if you remove one line of code and add another all you tell git is that you for example removed line 12 and added line 12.  
Normally you would also say why you did this, so a commit-message is also important.  
The reason I mentioned this is so that people don't go "b-b-but making many commits is hard! And because of that, bad!" and the proceed to come up with ideas about why it's bad, but trust me, making a whole lot of commits is never bad, since you can always squash multiple commits to become one at a later time should you feel the need.  
Woah, I should totally move that to a separate section, eh, l8r, gotta go fast.  
In eclipse, you will now have a bunch of folders and packages, they work about the same as they do on github.  
If you open a file, change some things and then save, a implication-arrow will appear on the project, the folder the file you just edited is in and the file itself, this means that you have changed things, now to actually send this to everyone else just right-click on the file, folder or project, then select team->commit.  
Here you should, as previously mentioned write a good message, that makes it obvious what has been done. But don't add a wall of text.  
Oh, and if you've done a lot of changes everywhere in the file without committing you're a terrible human being, read further ahead about git staging.  
After committing just to team->push on the project.  
In case you got some "non-fast-forward rejected"-thing or something read ahead.

### Pulling and Merging ~~aka Dying inside~~
This title is actually sort of wrong, Pull is "fetch and merge", but I refer to manual merging, like when conflicts arise.  
If you pull and egit says like "merged" or, like, doesn't seem to generally indicate that something is wrong, then you're good to go and you can safely push.  
At times though this won't work, if it says "can't merge from multiple heads" or something your eclipse and egit are too old and you need to update to, for example, juno.  
But if it simply says something about conflict and a red diamond/rhombus appears next to a file then take it easy, merging is usually pretty easy as long as you follow some set rules/norms.  
First of all, since git usually has a serious problem with empty lines, or someone can't use the correct formatter, just set eclipse to remove indentation from empty lines when saving, oh, and remove unused imports as well, nobody will complain.  
![java->editor->save actions->configure->remove trailing whitespace](http://a.pomf.se/yxngvx.png)  

### Actually merging
So, you pulled and it said  
![Update Result: Result Conflict](http://a.pomf.se/xxwxef.png)  
And now you have a red diamond, and a bunch of text like  
![before ======= is your stuff, after is their](http://a.pomf.se/ocyqba.png)  
Now you can do this manually, but that's pretty slow and stupid, so don't, since you have tools.  
Rightclick on the file, team->merge tool and select "Use HEAD (the last local version) of conflicting files"  
You will now be taken to another view, since there probably a lot of non-conflicting changes (like if you didn't change a line but the new version has), so press Copy All Non-Conflicting Changes  
![Location of the button](http://a.pomf.se/rqrcrl.png)  
![](http://a.pomf.se/ycjiny.png)  
Now to make eclipse care about this, select the java file in the upper-right corner, this will update it so only conflicting merges will be left  
![](http://a.pomf.se/vupyks.png)  
Now i will mention the most important thing ever:  
<u>**NEVER USER COPY WHEN IT'S AN ACTUAL CONFLICT**</u>  
Now for some reason this cut a part of the file off, but since the copy-button is the devil's tools I will avoid it, and use manual copy instead, now instead of selecting a bunch of text I'll just double-click the beginning curly bracket to select the whole method (since the part on the left just ends abruptly)  
![](http://a.pomf.se/luwvdu.png)
then copy, then select the same place on the left and paste, in this case some lines were lost, but they're easy to add
![lost stuff](http://a.pomf.se/jmwwfe.png)  
The last conflict is an actual conflict, one caused by difference, here you have to do some thinking about how to do stuff, again, never copy from right to left.  
Once you're satisfied rightclick on the file, select team->add to index  
However, now egit was acting retarded or something, so just manually fix the problems  
![WHY](http://a.pomf.se/nptjng.png)  
So after removing that the red rhombus and red error-sign should be gone, instead it should be a white asterisk in a black box, which means that the file is staged, but since you've changed it there will also be an implication arrow which means that it's partially-staged, I'll get to that later, when talking about committing the same file multiple files.  
All you need to do is commit the whole project, it will probable say something like  
  
```
Merge branch 'Tesktop' of https://github.com/genomizer/genomizer-desktop.git into Tesktop  
  
Conflicts:  
	src/controller/SysadminController.java  
```
  
Then just commit, well, actually, you should probably run the program first to make sure you didn't break something, but whatever.  
Actually, this thing is too long, I'll make another one for staging.