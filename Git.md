
![git](https://user-images.githubusercontent.com/38837385/171995872-2f401015-323d-4396-a4c3-0d412b402df3.jpeg)


# Introduction
 Global information tracker (aka GIT), as evident from its full name, is a tracker that specifies changes in file(s) over a period of time, since the file was initially created and added to a repository in git.

Learn basics of git [here](https://www.geeksforgeeks.org/what-is-a-git-repository/), and bash the commands out in your local shell, for an [experimentalRepo](https://github.com/SachBisht/experimentalRepo) like this.

Linus Torvalds, the creator of Git (and a lot more), had his first git commit, with a [commit message](https://initialcommit.com/blog/git-commit-messages-best-practices) that said:

```
Initial revision of "git", the information manager from hell
```

The commit also included a readme. The first paragraph of the file read:

```
GIT - the stupid content tracker

"git" can mean anything, depending on your mood.

 - random three-letter combination that is pronounceable, and not 
   actually used by any common UNIX command.  The fact that it is a
   mispronunciation of "get" may or may not be relevant.
 - stupid. contemptible and despicable. simple. Take your pick from the 
   dictionary of slang.
 - "global information tracker": you're in a good mood, and it actually
   works for you. Angels sing, and a light suddenly fills the room. 
 - "goddamn idiotic truckload of sh*t": when it breaks

This is a stupid (but extremely fast) directory content manager.  It  
doesn't do a whole lot, but what it _does_ do is track directory
contents efficiently.
```


**If you're a developer, and don't know what git is, and what are it usage, then you must not skip this page. It'll help you a lot. Read it once, even if you know about git. Even I've been reading this again and again, since I've been writing this.**

# Working
 (Skip this part if you're not interested in how git works, and rather start working on it directly.)

 Just like while playing a game, we get through checkpoints. What they do is save our progress till that point. 
Why are they there? Its more of a failsafe, for when you do something wrong, and instead of starting from the very beginning, you go to your last checkpoint. Git is somewhat similar in working.

Throughout development, a project/ repository has several save points, aka commits. All commits in the project combined, are called as commit history. It allows us to rollback or fast-forward the current code to any other commit in the commit history of the project.

Go ahead and deep dive into [how git works](https://phoenixnap.com/kb/how-git-works).

# Advantages and features
 * It helps us with tracking changes (add, modify, delete) in a repository/ project that has been added in it. It also manages the history of these files, along with the author name and date of contributions for the same.
 * It helps us with the traceability of files. This means that it provides a revision of changes made over a while. It helps in identifying the development 
of a project (a file, for instance) through various stages, with respect to contributions done by several developers.
 * Branching and merging is one of the features that is evidently used more that the creation of repository (obviously). More on it later.
 * It also helps in reduction of errors and duplication of code and files, along with keeping older versions of files as well, in order to track changes done prior to the current/final version of the file/files.

# Usage

 Check here, on how to [[work with Remote repos from your local machine| Working with Remote repos]].