New tagline for GitSyncOSX: "Make git effortless and fun" or just the old "Automates routine git tasks"

~~Contemplate including a twitter connection to GitSync~~ (Eonist completed 112 Commits today see more stats here) And then there is a link to a stats page. 112 Commits to 4 projects. 210 Lines were added, 44Lines were deleted. 964 characters were added, Or 2.4x A4 pages of text were added etc (visualize this). Then include charts etc. And then host the site somewhere. and add this feature as a Pro feature. GitSync standalone will remain free.

Implement folder syncing. only sync part of a git repo (idea needs research)

Investigate the idea that you **Subscribe** to a repo and optionally **Brodcast** to a repo. simpler for people to wrap their head around the concept of subscribing and broadcasting, also makes up nice illustration icons and maybe use words like: **Transmit** and **Receive** or better : **Live subscription**, **Live broadcast** 

Add the posibility to add empty folders to a project (.gitkeep) via the project prefs win

Add a semi artificial inteligence engine named suggested commit message or SCM which returns commit messages based on the context of the commit

Try to install a git server on an Raspberry Pi, then use GitSync with it. Ultimate local network collaboration tool for coders,designers and project managers?

An option in the project panel, prefer remote versions. Greate for ipads!

For the ipad version of GitSync: get rid of ICloud and implement **libgit2** directly in the code

Pull down with two fingers to force update all active repo items, rubberband animation

What if you could view recent repo history by clicking on the repo item and it expanded the list to reveal the 5 last commits, TIME/AUTHER/STATS etc
and what if you then could expand in further by clicking on the item in the commit history. and see diff log etc. And then contract the item by clicking a - minimize button for each expanded view. Draw this concept tomorrow when the Adonit Dash Pen arrives. Or better yet the view slides to the left to reveal history, like ios

**Interfaceless** What if the interface is only revealed on mouse over of one of the items, and stays put when one item is selected

You dont need branch in the list, A name is sufficient since you can just name it "Element - Dev" (lists only needs 1 column) which means you dont need collumn descriptions. 

The ability to assign a 512 x2 .icon to each Repo item from the info view (Think twitter app for osx) This is motivating when you manage alot of libraries. Default Icons for Github bitbucket etc. 

To remove a repo item you use two fingers and slide to the right to reveal delete / active or pause btn / etc buttons. 

The list view should be like this: Item name (to the left) , 2 days ago (to the left, indicating last update) clicking the item should slide the interface to the left (IOS style) to reveal More info and history, this detail view is also updated live so you can scout new updates as they roll in, the app header will have a site map: > Element > Commit > Commit ID > File.txt > etc


Detail view should have a big Icon of the Repo in the top left, then the Name, Branch etc to the left (Editable), commit nrs, pause, status, brodcast checkbox, subscribe checkbox , then a tab view bellow this that has history, stats, graphs, file browser, settings 

History shows a list of commits with comment title, data and auther. click it and another view is slided in from the right with details about this commit. 

Stats is a list of statistical Numbers

Graphs show commit count per week in a NodeGraph (Simple to impliment)

FileBrowser shows a tree-view of the folder file structure in the repo. dubble click to open file etc. 

Settings have been described before

The icon design should be more Material Design 3desque with a shadow. 


**The most important feature** to get right is the one that squashes all the incrimental commits into one defining commit. Say you have been working all day to a dev branch and you want to commit this to the master branch, you need a way to select every commit from when you started to where you are now and then just right click and hit squash and then a prompt is displayed with suggested commit msg and description that you are able to edit your self. If you dont impliment this feature there will simple be too many commits, and repositories may be slow to process, and hard to navigate. 

**Sync after x-amount of changes** to the code. 20 deletes,text changes,new files then sync. 

**Option to prompt the user**  for a commit msg and desc (some may not like automated msg and desc)
