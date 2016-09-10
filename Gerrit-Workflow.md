* [Set up new Gerrit project](#set-up-new-gerrit-project)  
* [Set up local GIT repository](#set-up-local-git-repository)  
* [Course project structure - all tasks in one single repository](#course-project-structure---all-tasks-in-one-single-repository)  
* [Gerrit workflow](#gerrit-workflow)

##Set up new Gerrit project

1) Login to https://review.clouway.com with your GitHub account

2) If the student has no group it can be created from menu `People` and child menu `Create group`. Name of the group should be like `Course T4 Ivan Genchev`.

3) From top main menu select `Projects` and then from child menu `Create project`

4) Enter project name with format `t4-ivan-genchev` and inherit right from `Cource` 

_*No short names or nicknames are allowed. The mentors or team leaders are responsible for creation of the incubator projects._    

5) After group is created you will be asked to enter `Members` of the group and `Included groups`. For `Member` fill the name and email of the student. For `Included groups` enter `Mentors`. `Included groups` allows the members of that group to see the project.  

6) From `Project` -> `Access` -> `Edit` -> `Add reference` - > `Add permision` select `Read`. In the input with label `Group name` select the group you just created. _(following the example will be Course T4 Ivan Genchev)_ and `Save changes`

##Set up local GIT repository

1) Login to https://review.clouway.com with your GitHub account

2) From the main menu in the top left corner select `Projects` and then from the child menu select `List`. Then list with the project that you have access will be displayed. Select the one you want.

3) Copy the link for cloning `git clone https://git.clouway.com/project-to-clone` and paste it in terminal.

4) You will be asked for username and password. If you do not know them from the top menu select `My` then from child menu select `Groups`. Left menu will appear. From it select `HTTP Password` and you will see them. If there is no password click on `Generate password` button. Enter them in terminal.

5) If project is cloned correctly, folder with the name of the project will appear. Make your changes. Let say you created new file. Added to git `git add test.txt` then commit `git commit -a -m "some commit message"` Push using `git push origin HEAD:refs/for/master`

If it is first time you try to push you will get error: 
`ERROR: missing Change-Id in commit message footer`. 

To fix it enter in terminal:
`gitdir=$(git rev-parse --git-dir); curl -o ${gitdir}/hooks/commit-msg https://review.clouway.com/tools/hooks/commit-msg ; chmod +x ${gitdir}/hooks/commit-msg`

Hit enter.

The line above will generate automatically `Change-Id` for each of your next commits, so that the error above will not be displayed anymore. 

Then amend the commit `git commit --amend` and push using `git push origin HEAD:refs/for/master`  

##Course project structure - all tasks in one single repository 

All tasks from the course will go in this project. For each topic of the course must be created separate folder like: `Collections` , `Testing` etc. All task from the topic will be in this folder. 

Tempalte : `[project home]/[cource topic]/[cource task]/[...required packages]` (java packages always starts with com.clouway)

```
project-home/collections/task1/com/clouway...
project-home/collections/task2/com/clouway...
project-home/collections/task3/com/clouway...
project-home/testing/task1/com/clouway...
project-home/testing/task2/com/clouway
...
```   
_task1, task2 ... is of course bad naming of the tasks - used only for example_

Names of the folder in the project must be:
`introduction`, `objects`, `repositories`, `exceptions`, `testing`, `mocks`,`buildTools`, `xmlJson`, `threads`, `networking`, `patterns`, `jdbc`, `html`, `servlets`, `scrum`, `guice`, `angularjs`, `gae`

##Gerrit workflow  

http://www.vogella.com/tutorials/Gerrit/article.html#gerrit_workflow

The following describes a typical workflow of a developer who uploads a Gerrit review and a reviewer.

1) The developer fetches or pulls in the latest changes from the Git repository

2) The developer create a new local branch based on the origin/master branch. This step is optional but it is considered a good practice to create an independent branch per change to avoid unnecessary dependencies between commits (Gerrit reviews).

3) The developer implements a change(new feature, bug fix, documentation change) and create a commit in his local repository with these modifications.

4) The developer implements (if necessary) more changes and amends the existing commit, until he is satisfied with the change.

Afterwards you perform the following steps.

5) Push the change to the Gerrit review system to the refs/for/master refspec to create a change for the master branch.

6) If you receive improvement suggestions, fetch the latest changes and rebase your patch onto origin/master

Repeat the last three steps until the patch is finally accepted and merged into the codebase (or until the change is completely rejected). Finally you can delete your local branch

