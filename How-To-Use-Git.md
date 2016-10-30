## Step 1 - Install git
1. Download and install git from https://git-scm.com/
1. Install on computer using default settings

## Step 2 - Clone our repository to your computer
1. Go to our repository and click the "clone or download" green button
1. Copy the URL
1. Right-click desired location on your computer
1. Click on "Git Bash Here"
1. Type and enter: `git clone URL_HERE`
1. Type and enter: `cd DIRECTORY_NAME` This will move you into the directory of our project, alternatively, you can just right-click inside the directory of our project and "Git Bash Here". You should be in the master branch of the repository by now indicated by the "master" keyword in parentheses.

## Step 3 - Make a branch
Every time you want to work on something, create a branch for it. This will help isolate work and prevent conflicts with other people when merging back to the main branch.

1. Type and enter: `git branch branch_name` Please keep branch name lowercase with underscores
1. Type and enter: `git checkout branch_name` This will move you into the branch you made. `git checkout master` will move you back onto the main branch

From this point make changes to the project while you are inside this branch

## Step 4 - Add changes, commit, and push
Now that you have finished making your changes to the project its time to put your changes onto the branch where everyone can view it

1. Type and enter: `git add .` This will add all changes within the directory. Alternatively, `git add -A`
1. Type and enter: `git status` This will show you the items you are preparing to commit
1. Type and enter: `git commit -m "MESSAGE_RELEVANT_TO_CHANGES"` When writing a message, specify what you added, changed, or deleted. You can also omit the quotation marks to go into VIM but keep the message all in one line. The commit command saves the changes into your local computer
1. Type and enter: `git push origin branch_name` This command saves the changes to the online repository where everyone can view. If you are wondering the meaning of origin, it is the remote repository url. This means you are pushing to the branch of the repository. Use `git remote -v` to see which remote repository you are using
1. Type and enter: `git status` once more to check if everything is ok

## Other helpful stuff
* If you accidentally added somthing you didnt want to add use `git reset`
* If you accidentally committed something you didn't want to commit use `git reset --soft HEAD~1` to remove the commit but keep the information. Use `git reset --hard HEAD~1` to remove the commit and delete the information.
* Bash will remember changes even if you exit the application so local changes are saved
* `git log` will show you the commit history
* Refer to https://confluence.atlassian.com/bitbucketserver/basic-git-commands-776639767.html for simple information
* Refer to https://git-scm.com/docs for more detailed information