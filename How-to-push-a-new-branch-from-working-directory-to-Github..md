# Push a newly created branch from working directory to Github.

To use git commands to create a new branch in your working directory and push it to Github, follow these steps.

## Create a new branch first in your working copy.   
`git branch testbranch`   

## Optional: If you wish to add new changes in this branch, create a new file and commit it there.
`touch testbranch.c`  
`git add testbranch.c`   
`git commit testbranch.c -m "Committing code for new testbranch"`   

## Now if you try to push the changes using simple `git push` command, it won't work, as this branch does not exist on Github repo.
    [sayali@localhost CPrograms]$ git push
    warning: push.default is unset; its implicit value has changed in
    Git 2.0 from 'matching' to 'simple'. To squelch this message
    and maintain the traditional behavior, use:
    
      git config --global push.default matching
    
    To squelch this message and adopt the new behavior now, use:
    
      git config --global push.default simple
    
    When push.default is set to 'matching', git will push local branches
    to the remote branches that already exist with the same name.
    
    Since Git 2.0, Git defaults to the more conservative 'simple'
    behavior, which only pushes the current branch to the corresponding
    remote branch that 'git pull' uses to update the current branch.
    
    See 'git help config' and search for 'push.default' for further information.
    (the 'simple' mode was introduced in Git 1.7.11. Use the similar mode
    'current' instead of 'simple' if you sometimes use older versions of Git)
    
    fatal: The current branch testbranch has no upstream branch.

## Use this command instead to push the new branch from working wopy to Github.   
    git push --set-upstream origin testbranch

