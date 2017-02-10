# Version Control
Version control is a system that records changes to a file or set of files over time so that you can recall specific versions later. It has (mainly) three types:

- **Local Version Control System (LVCS):** Copies the files into another directory.
- **Centralized Version Control System (CVCS):** Has a single server that contains all the versioned files, and a number of clients that check out files from that central place.
- **Distributed Version Control System (DVCS):** Just like CVCC but clients don’t just check out the latest snapshot of the files: they fully mirror the repository. Thus if any server dies, and these systems were collaborating via it, any of the client repositories can be copied back up to the server to restore it. Every clone is really a full backup of all the data. **Git is a DVCS.**

# Git
Git is a distributed version control system that supports non-linear distributed workflows. It is an open-source project started by Linus Torvalds, the famous creator of the Linux operating system kernel. It was created for the development of the Linux kernel, with other kernel developers contributing to its initial development. Now it became a huge system that is used by millions of people.

## Setup
- [Download git for macOS](http://git-scm.com/download/mac). If you have Brew, you can also install Git with `brew install git`.
- [Download git for Windows](http://msysgit.github.io/).
- [Download git for Linux](http://git-scm.com/book/en/Getting-Started-Installing-Git).

## Create a Repository
Create a new directory, open it and run the command
```
git init
```
It'll create an empty repository.

### Checkout a Repository
You can create a working copy of a local repository by running the command
```
git clone /path/to/repository
```

If you want to get the repository from a remote server, your command will be
```
git clone username@host:/path/to/repository
```

### Git Workflow

Your local repository consists of three "trees" maintained by git.
The first one is your `Working Directory` which holds the actual files.
The second one is the `Index` which acts as a staging area and finally the `HEAD` which points to the last commit you've made.

![Git workflow](http://rogerdudler.github.io/git-guide/img/trees.png)

### Add & Commit
If you want to add a file to your repository (to **Index**), run
```
git add <filename>
```

or if you want to add all the files in your current directory, run this instead
```
git add *
```

This is the first step in the basic git workflow. To actually commit these changes use
```
git commit -m "Commit message"
```

Now the file is committed to the **HEAD**, but not in your remote repository yet.

### Pushing Changes
Your changes are now in the **HEAD** of your local working copy. To send those changes to your remote repository, execute
```
git push origin master
```



# References
- https://git-scm.com/book/en/v2/Getting-Started-Git-Basics
- http://rogerdudler.github.io/git-guide/
- https://www.tutorialspoint.com/git/git_basic_concepts.htm