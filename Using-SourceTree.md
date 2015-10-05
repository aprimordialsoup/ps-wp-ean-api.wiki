This guide talks about using SourceTree in order to work with this repository.


## Step 1 - Download & Install SourceTree

Visit this link to download SourceTree:
[Atlassian SourceTree](https://www.sourcetreeapp.com/)

Install it by running the executable.
If you do not have a BitBucket account, you create one for free.


## Step 2 - Check Out the Repo

To check out the repository, first click the "**Add Repository**" button:  
[[images/add_repository.png]]

A "**Clone Repository**" dialog will prompt you for the repository ULR, and where you would like to store it on your local computer:  
[[images/clone_repository.png]]

Enter the following information:

**Source Path / URL** :  
https://github.com/aprimordialsoup/ps-wp-ean-api.git  
**Destination Path** :  
*the plugins directory of your WordPress install, with* **ps-ean-api** *added at the end*  
(e.g. /www/wordpress/plugins/**ps-ean-api**/ )  
**Bookmark Name** :  
ps-ean-api

You should now have the plugin available in your WordPress installation.


## Step 3 - Contributing

In order to contribute to the project, you must branch off from the **master** branch. As you make changes in your branch, commit them to the repo as a way of backing up your work at every step along the way. Once you are happy with your changes, and everything is working, you will then need to create a request to pull your changes into the master branch.

#### Creating Branches

In order to create a new branch, first make sure you are on the master branch:  
[[images/master.png]]  
Pull all the latest changes from the repo to make sure you are up-to-date:  
[[images/pull.png]]  
Then, click the "Branch" button in order to create a new branch:  
[[images/branch.png]]  

A dialog will prompt you to create a name for your new branch.  
[[images/new_branch.png]]

Please use the following naming convention:
- the first word is either “FEATURE” or “BUG” in all caps
- a descriptive title for your work
- make sure to use dashes (-) instead of spaces
- if you have a task number, please include it in the title  
e.g. "FEATURE-widget-ui", "BUG-display-alignment", "FEATURE-123-accessing-hotel-info", etc.

You should be automatically switched to the new branch:  
[[images/new_branch_feature_123.png]]

#### Making Changes

Click to select your branch in the left-hand menu:  
[[images/selected_branch.png]]  
On the right-hand side, you should see your branch in the graph display.  
The blue bubbles indicate the state of the branch. The above diagram shows that the new "**FEATURE-123-accessing-hotel-info**" branch, is at the same state as the "**master**" branch - since it was just checked out.  

#### Committing Changes

Once you make some changes in your branch by adding new files, or by editing some code, click on the "**Uncommitted changes**" line in the graph:  
[[images/uncommitted_changes.png]]  
Below you will see a list of "Staged Files" and your "Working Files":  
[[images/uncommitted_changes_files.png]]  
This diagram shows that a number of images have been added, and nothing is committed yet.  
Select the files you wish to commit, and drag them into the "Staged Files" area:  
[[images/staging_files.png]]  
Click the "Commit" button:  
[[images/commit_button.png]]  
Which will display the "Commit Dialog":  
[[images/commit_dialog.png]]  
Enter a meaningful commit message to help identify what work has been done in this particular set of changes.  
Commit often, as this ensures a backup of your work is stored in the repo. Since you are working on a separate branch, there is no way your commits can break anything for anyone. So please, _commit early, and commit often_!

#### Pushing Changes to the Repository

Once you are happy with all the changes you've made, and all the commits you've made, you are now ready to push all those commits to the server.

Before pushing your changes, however, it is highly recommended that you make sure your code includes any updates that have been made on the server since you last synched your code. In order to do this, first you need to Fetch all the updates.  
[[images/fetch.png]]  
And Pull all the changes into your branch if any have been made.  
[[images/pull_1.png]]

Now you can Push all the changes.  
[[images/push.png]]

#### Merging Branches

At times there will be changes made to the master branch (or another branch), which you need to pull into your branch in order to continue working. This step is also necessary before you make your final commit and push your changes as you prepare for a pull request.

First you need to Fetch all the updates that have been made.  
[[images/fetch.png]]  
Then you need to Pull them down to your computer.  
[[images/pull.png]]  

Now comes the step where you merge the code from a specific branch (for example 'master'), into yours. You need to right-click on the branch in the left-hand menu, and select "merge ___ into ___":  
[[images/merge_master_into_branch.png]]

This will pull all the changes from that branch into yours. Now you can make all of your commits, and push your changes to the server, having merged with the current master branch.

#### Creating a Pull Request