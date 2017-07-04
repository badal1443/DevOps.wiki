## Installing Git on your Linux Machine (Ubuntu 14.04).
Generally you will find the Git installed on your machine, you can check it by simply typing the following command on your linux server.</br>
Command: `git` or `git --version` </br>

Simply typing the git will show you a man page on `git` commands and options, and by using command `git --version` will show you the current version of git available on your machine. If git is not on your machine it will show some error similar to.  
 **_-bash: git: command not found_** . 
### Installing Git on Ubuntu
`sudo apt-get install git-all` . 
You can follow this [url](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) for more detailed info.  
Since now we have Git on our Linux machine we are ready to use it for CI/CD project. To have a better start with Git, you can read the man page on your machine , There are few commands which you must be aware to start with.
Type `git --help` on your machine's terminal , It will give you The most commonly used git commands.  

### Lets start by creating our first repo.  
Go to your linux terminal and create an empty directory with name similar to **firstRepo.git**. cd to that directory and now you can create an empty repo. by typing **git init**.  
`mkdir firstRepo.git` .  
`cd firstRepo.git` .   
`git init`









