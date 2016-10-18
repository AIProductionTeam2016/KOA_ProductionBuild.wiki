### Getting Started:
I like to start with a clean project, UE4 can act up otherwise. So:

**Open** git bash in the directory you want to clone the project into.
	You can right-click in said directory and chose "Git Bash Here"

**Clone** the project to your directory.

	**Command:** git clone https://github.com/AIProductionTeam2016/KOA_ProductionBuild.wiki.git

The default branch is develop, which we never want to work directly on.
Next we want to **checkout** the branch we're currently working on.

	**Command:** git checkout _yourBranchName_

If you forget what the exact name of your branch is, you can view
all current branches by the following:

	**Command:** git branch -a

Next, we'll want to **pull** all the important changes (if any) that have been
pushed to develop since we last worked on our branch.

	**Command:** git pull origin develop

All that's left to do before you can get started working is to build the project
for the first time. Just open the .uproject and UE4 will tell you it needs to
rebuild the dll files. That's fine. Once the project fully opens you're good to
start working.

###Working with Git:
The best thing to do when working with Git is to **add** and **commit** your 
work whenever you complete a semi-minor task. A good way to keep track of this is
to create a trello card with a checklist of things you need to accomplish. Then anytime
you're able to check one of the items off, do an **add** and **commit**.

First we need to check all of the files we've created/changed.

	**Command:** git status

Then there are two ways to **add** files for your commit:
	To add EVERYTHING that was listed in "git status."

		**Command:** git add -A

	To add INDIVIDUAL files.

		**Command:** git add _filepath_
		**Example:** git add Content/Game/Assets/ExampleAsset/TEXT_ExampleTexture.uasset

Sometimes git will track changes to certain files, namely level files, if you just open and close them.
Even without making any direct changes. So if you notice a file listed by "git status", and you're 
sure you haven't made any changes to said file, you can **remove** it BEFORE you add. 

	**Command:** git checkout -- _filepath_
	**Example:** git checkout -- Content/Game/Assets/ExampleAsset/TEXT_ExampleTexture.uasset

After everything is added, we now want to **commit** our changes.

	**Command:** git commit -m "_Description of the changes you made_"

At the end of the work day or whenever you're ready to **push** your changes to github.

	**Command:** git push origin _yourBranchName_

###Problems:
Git has decent documentation and a large community. A lot of snags you run into have probably 
already been solved. 

If you're not 100% sure of a fix, take a snip of it and create a message board on basecamp.