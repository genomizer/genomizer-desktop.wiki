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
