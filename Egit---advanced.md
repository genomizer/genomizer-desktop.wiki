# Ridiculing the bad egit-user
Go to the next section to actually know how to solve it, this is basically for you to understand the problem.  
  
So, you've just made a bunch of changes, like, everywhere, you messed with some imports, removed a couple of lines, changed a couple of lines and added some.  
Being content with your effort you commit and push but a non-fast-forward comes up, so you pull, fail, merge, add to index, commit and push.  
Now maybe you forgot testing, and some esoterical thing stops working and nobody can figure out why, so someone tests the commit before yours and finds that it works, but when testing yours it turns out it doesn't.  
Now some might interject saying "but i tested and made sure it worked!", but, what if some part of your commit it incompatible with code another person has worked on?
It could take hours to find out just what went wrong, now if only you had committed multiple times, everything would have been so much easier.  
What's that? Always committing everything at once is easier?  
Is it hard to come up with good commit messages?  
You still want to do it? Seriously? Hahahaha, oh wow, what are you, 12? Only kids play on easy mode! People will laugh at your incmpetence!  
  
Now after ridiculing you for way too long I'll actually start explaining what to do if you've, say, made a ton of changes everywhere.  
Using the console/terminal is actually easier for this part, which feels like a total paradox, but... I can't quite explain how, it just is, but since it's annoying to set up I won't mention how to do that, besides, this is egit, not git.  
If you can/must use the terminal, these guides are amazing  
https://www.youtube.com/watch?v=Wl0NfWYrvlY  
https://www.youtube.com/watch?v=1tqMjJeyKpw  
  
But I cannot stress this enough, committing multiple files with multiple changes can slow work to a crawl,
 if you suspect anyone in your group of doing this then burn them at the stake for witchcraft.  
  
# The actual guide
## Staging like it's
Oh, right, what staged means, I should have mentioned that.  
In egit, when you add to index, like, when you're done merging, then you add the file to the stage, eclipse doesn't show a thing you do, namely, when you save a file you add it to the staging area instantly, which makes it behave quite differently than git. In git you need to do "commit -a" to stage and commit, otherwise you can use "add", to add to the staging area then do "commit" the stuff in the staging area.  


## The actual actual guide
This guide will be comparatively short, but complex.  
The first part is to open the "git staging" view, I hope this feature exists on the versions used on the university computers, I could check, then again I could also try to learn the ancient Sumerian language, which I would need to understand those prehistoric features, like, over-reliance on the command line.  
Just go to Window->Show View->Other...->Git->Git Staging.
If you now have a file selected, a file with non-commited but saved changes (so that there's an implication arrow next to it) the file should show up under "Unstaged Changes", if you double-click that it will compare your version to the latest committed version.  
This will involve a whole lot of manual editing, since egit can think _"from one empty line followed by javadoc to two empty lines followed by javadoc... No, surely the second empty line must be a replacement for the first line of the javadoc!"_  
So don't trust egit to handle this the way you want, be pessimistic.  
![](http://a.pomf.se/auxlqh.png)  
Yeah, yeah, this might not cover all the problems, b- but like, a- at least th- three, and that's pretty good...  
But in any case, the part on the left is your file, the part on the right is the index  
The best way to explain the index is as follows: normally when you commit a file you add all the changes to the file to the index, then it saves the index.  
Now, you might think you want to save everything separately, but you don't need to since git only remembered differences  
IT should now look something like this:  
![](http://a.pomf.se/hoobvc.png)  
So now since we have two different changes, let's first copy one of them:  
![](http://a.pomf.se/rsbpcu.png)  

Notice in this case that it's cool to use the copy tool, since no lines have been changed.  
In any case, after that you should select the left part, press ctrl-s, then write a commit message in the lower-right corner and then commit. If it says "nothing staged" save both the left and right parts again.  
Now do the same thing but with the other change(s).  
In my case i now have two commits, and i can see that one is
```
     }
 
+
     /**
      * Listen to the OK button in the ratioCalc popup. Will hide the window.
```
and the other is
```
     }
 
+
     /**
      * Show the ratioCalc popup. TODO: Remove Thread
```
So now it's actually possible to use only of them, it's just the history that says that one is after the other, if you want to you can ignore one and thus only keep some of the changes.  