

<img width="334" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen Shot 2016-03-21 at 08.24.43.png">
RepoItemDetailView  

<img width="334" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen Shot 2016-03-20 at 16.19.20.png">
RepoItemListView


## Feature brainstorming:

Activity (incoming/outgoing)
incoming (all incoming) 
outgoing (all outgoing)
Repos (list view)
Statistics (all repos)
Settings (app settings)

**UI**  
- Pull to sync  
- Search  
- Advance search  
- Add/remove repos  

### Incoming / Outgoing
- Repo name, Repo date of commit, Commit title, Commit description - excerpt

### Repo
The TopBar should have: add,remove,search,~~settings~~

**Repo list item:**  
- Repo name - branch
- Repo branch-name
- Repo URL

When you click a repo list item, you should be taken to a detail view of this item. Which slides in from the right.

### Repo-item-view:
repo-details, repo-commits, file-tree-list, commit-graph , commit-punchcard, add&del-graph, 

**Repo-Details-View**  
This view should have everything the repo list item has and full description. And quick options like:
- repo-name:String = "Element"
- repo-URL:String = "https://github.com/eonist/Element"
- local-path:String = "~/Desktop/test"
- branch-name:String = "master"
- Broadcast:Bool = true
- Subscribe:Bool = true
- Auto-sync:Bool = true
- Auto-sync-interval:Int = 30sec
- ~~delete this repo (cmd+del)~~ Delete via right click in repoList, or by swipe
- ~~Auto-sync-file-change:Bool~~ (not yet)

### Statistics (across all projects)
add&del-graph, commit-graph , commit-punchcard

### Settings
- global auto sync interval (30sec)
- global auto sync file change (Bool)
- Prompt for commit title and desc (Bool)



## Resources:

Shell cmds outside bundle.  
http://stackoverflow.com/questions/29514738/get-terminal-output-after-a-command-swift?lq=1

This has a custom location path, could work:  
http://stackoverflow.com/questions/35058010/run-more-then-one-terminal-commands-with-nstask?lq=1

Seems to access the user folder:   (Also has cool path parsers). 
http://stackoverflow.com/questions/28072818/osx-swift-pass-path-with-space-as-argument-to-shell-script-called-by-nstask

Decode string. 
http://stackoverflow.com/questions/28310589/decode-a-string-in-swift

Encode string:  
http://dubinski.org/wpis/utf8-string-encoding/


- [x] Try to see if you can get `git status` to work
- [x] Assert if keychain integration works
- [x] Assert if the Auto-git-process works
- [x] setup the application with icons and views etc. (Drop the translucency at first)
- [x] create the repo list view first. adding and removing should work (store to xml)
- [ ] create the merge-conflict-resolution-dialog as a ListView
- [ ] create the repo details view. With a save button that saves to xml
- [ ] create the activity view. Each item should have commit title, commit desc, repo name, and date of commit

