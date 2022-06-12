[Git](https://git-scm.com/) is what is known as a **version control system** - what it does is it allows programmers to write code on their own, and synchronises any changes across multiple devices. Think of Git as the Google Docs of writing code and building software - multiple people can edit a doc, and Google Docs handles any inconsistencies for them. That said, Git is a little bit more hands-on than Google Docs, so this guide will run through basic Git commands and best practices when it comes to this project.

## Basic commands

To start off, clone the repository by doing `git clone https://github.com/coopsoc/coopsoc.com.au.git`. This creates a local "version" of the project that is hosted on GitHub.

Before making any changes, however, first make a **branch** using `git checkout -b {branch_name}`, titling it whatever you're working on. What this does is it creates a copy of that project, except you can make changes to that copy without it affecting the main version of the project. This is very important, as we want to keep the main branch of our repository bug-free, and when we write code we often introduce bugs - it's far better to write code in a controlled environment like a separate branch.

After you've finished writing some code, you can add all the files you've changed by using the `git add -A` command. To add specific files but not others, you can do `git add {filename}`, but in most cases you would add all the files that have been altered.

Git groups these file changes together into what are known as **commits** - each commit can be thought of as a "snapshot" of a codebase, much like the version history of a Google Docs file (except it's one you have to create manually). To create a commit, do `git commit -m "{insert message here}"`, where the message should be something that describes the exact change you're doing (e.g. if you're making the skeleton for the about page, make the commit message something like "creating rough about page").

Once you've finished making all the changes you need, to synchronise these changes with GitHub's version of the repository, you will need to do `git push`. This basically "pushes" all the changes you've made on your local machine to the GitHub servers.

## Git Guidelines

When implementing something, make sure to follow these guidelines:

1. Make a separate branch using `git checkout -b`, as stated in the "Basic Commands" section.
2. Try to follow [Conventional Commits](https://github.com/coopsoc/coopsoc.com.au.git), specifically the "commit message with scope" bit and feat, fix and merge - everything else is optional.
3. Once you're finished with all your changes and everything looks done, make a pull request on GitHub.
4. Get someone to review the code before merging.
5. Before merging the branch into `main`, make sure to do a `git pull` first and resolve any merge conflicts there. VS Code has a handy tool for that, but if you get stuck at any point feel free to message me :DD