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

## Add Files and folders to your new repo:   
To add your new project to this repo, you can simply copy your project into firstRepo.git directory which is your repository name. Once you added you project folder/files to your repository folder, you can use git commands to commit these files, the process is depicted as followings.   
`cp <project_folder> <path to git repo>` .   
`cd firstRepo.git`  
`git add .` :adds all the files in git repo

###Committing the added files for the first time.   
Now comes the part where you have to specify some initial user configurations, not much just 2 crucial information git is looking for. You can do this well in advance by editing the config file or you can easily do it during the first commit.  

`git commit -m "committing"`  

### It will echo a message something like following block of information. It will not allow you to commit the changes until you provide the user's name and email address. 
>*** Please tell me who you are.   
>
>Run   
>
>  git config --global user.email "you@example.com"   
>  git config --global user.name "Your Name"   
>
>to set your account's default identity.     
>Omit --global to set the identity only in this repository.    
>
>fatal: unable to auto-detect email address (got 'badal@Learning_Linux.(none)')

### To provide user's config info(user's name and email address) use following commands.   
`git config --global user.email "you@example.com"`   
`git config --global user.name "Badal"`

### You can now finally commit the changes in Git repo on your linux server. Use the following command.   
`sudo git commit * -m "First commit to my ubuntu machine's repo"`











