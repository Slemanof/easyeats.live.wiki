# 1 Branches
![](https://nvie.com/img/git-model@2x.png)
## 1.1 Permanent/ core branches
### 1.1.1 Master

Is the latest, fully functioning version of the code deployed for use.
### 1.1.2 Develop

Is the branch where features are sorted for development/ release.
## 1.2 Supporting/ secondary branches
### 1.2.1 Feature
Features in development are assigned a team of developers and a branch. Proper naming of branches results in easy orientation throughout the project and tracking of progress.

Important information about features is:

1. Group
2. Feature

As such, an example name of a feature branch currently being worked on may be:
> group1-searchbar

or

> group2-loginwindow


### 1.2.2 Release
Are branches with lined up features which are, to the best of our knowledge, ready for deployment and merge with the master branch.
### 1.2.3 Hotfix
Are branches meant for immediate addressing of bugs/ issues that were not identified prior to deployment. 

# 2 Issues
## 2.1 What issues are meant for
Issues are a tool meant for the co-operative solving of problems that spring up in the development process. They can be described as mini forums, in which a user makes a post inquiring about a certain problem they are having, hoping to receive some assistance/ feedback from his/ her peers.
## 2.2 How issues should be used
Generally, before opening a new issue, it is recommended to search for solutions to the problem you are having. There may already have been an issue which addressed it, or there may be a coherent solution available elsewhere online. 
### 2.2.1 Describing the problem 
If your problem has not been discussed yet, and you cannot find a solution online, an issue should be opened. 

Below are some general pointers for how issues should be formatted:
* A title and description which coherently describe the issue.
* Color-coded labels that categorize the problem 

Note: It is advised to keep questions & answers as concise and to the point as possible. A long paragraph of unorganized thoughts may be more confusing and counter-productive than no paragraph at all.

### 2.2.2 Labels
Labels are an intuitive tool allowing submitters of issues to categorize their problem. It makes it easier for people to browse through issues and locate those they know how to answer. For example, it is unlikely that a UI designer would be the most qualified person for solving a dependency issue in the body of the code.

Below are some general pointers for how issues should be labeled:
* When possible, use already existing labels, crated either by GitHub or your peers
* When needed, create new labels which are universally useful. (e.g, should a large part of the project be based on the PHP language, but you are experiencing problems with javascript, you should make sure to make the distinction by creating a new "js" label). Please avoid reusing the same colours for different labels as much as possible, in order to avoid confusion.
### 2.2.3 Assignees
Assignees are people who are in one way or another connected to the problem. They may be people who are familiar with the specific area in which the problem lies, or also people who have encountered the same issue and would benefit from a solution for it.

Assignees are selected either during the drafting of the issue itself, or from the panel on the right side of the page once the issue is already open.


