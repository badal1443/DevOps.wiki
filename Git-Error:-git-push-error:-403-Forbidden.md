# git push error: 
Error encountered when ran git push on linux machine having older version of git installed on my linux machine.

`error:` 
`The requested URL returned error: 403 Forbidden while accessing https://github.com/user/gitrepo.git/info/refs`  

## Steps to resolve the error:

This error was encountered when I tried pushing the code on github repo. I learn on one of the web page that this is due to an older version of git installed on my machine. I checked and found the version of git on my machine.

`git --version`  
`git version 1.7.1`

So I needed to have a newer version of git installed on my system. For that purpose I needed to remove older version, get the source code of new git , compile it and install it.

Seems like a cumbersome task, luckily found a shell script provided by Gist on github which does all of it and other clean up tasks for you. The [link](https://gist.github.com/eyecatchup/ccd23ad7e1154240d5d2/) is as follows.

https://gist.github.com/eyecatchup/ccd23ad7e1154240d5d2/ 

This script will be installing a newer version of git on your system, in this case version 2.4.4.

I ran this script, took several minutes to complete but finally things were in place and my I did not receive that message ever since.


