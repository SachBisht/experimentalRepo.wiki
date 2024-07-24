# Prerequisites
* A repository on your remote VC program (Gitlab, Github, etc.)
* TortoiseGit.
* Some friends telling you **"you can do it."**

# Introduction
 There are several operations that can be performed while working with git. Some of the most prominent and regularly used operations are shown here.

- **Cloning a repository** : This is the first operation that is performed while working with an existing repository.

- **Creating a new repository** : This is the first operation that is performed while working with a new repository.

- **Pull** : Pull is use to get the data from your remote repository to your local repository. It gets the metadata as well as the file/content updates.

- **Fetch** : Fetch is use to perform a metadata fetch only. It does not get the file/content changes from remote repository to your local repository.

- **Commit** : Commit is done when changes and addition/removals of files/content is to be staged locally, and are ready to be pushed to remote Repository. This operation does not push your changes to remote repository.

- **Push** : Push is done in order to push the changes that were committed in your local repository, to your remote repository.

- **Stash Push** : Stash is use to save the changes in a stash, which can be retrieved later. Stash works in LIFO or Stack manner.

- **Stash Pop** : Stash Pop is used to retrieve changes which were pushed to the stash. It works in LIFO or Stack manner.

- **Merge** : Merge is used to merge one branch into another, by creating a new merge commit that shows both branches histories.

- **Switch/ Checkout** : Switch/ Checkout is used to switch to a different branch, in order to merge or add changes in another branch.

- **Rebase** : Rebase is used to integrate one branch into another, applying the commits one by one, creating a linear history without a merge commit.


**PS**: Between Merge and Rebase, most of the developers prefer using Merge operation, as it is much easier and simplified, and doesn't have consequences as Rebase. So, if you're just a beginner, try Merging more often, and do a more in-depth study on Rebase. You can find the difference between the two [here](https://www.atlassian.com/git/tutorials/merging-vs-rebasing).
