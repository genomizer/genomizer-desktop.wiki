## Cherry picking
So, now you have at least one commit in a line, for example  
```
A---C--D--E  
B--/  
```
Where C is the latest one from the repository and D and E were just created by using the staging.  
So now the program doesn't work, how do you find out if it's D, E or both that broke it?  
It's pretty simple, just right-click C, select create branch, type in a name and check it out.  
![](http://a.pomf.se/rblkpd.png)  
Now it should say like  
![](http://a.pomf.se/xqrajs.png)  
Now just select the commit you want to test by itself, rightclick->cherry pick  
Now it should look like  
![](http://a.pomf.se/vraagl.png)
Now you'll see that it's basically commit C with commit E, skipping D.  