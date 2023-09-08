## Overview

You can edit any of the chapters of a C-MOOR book by editing the corresponding .Rmd file in the book's GitHub repository (e.g. https://github.com/C-MOOR/module-model-org-db).  Generally, you will
1. Create a new branch and make any changes you want
1. Create a PR
1. Preview your changes, and continue to work until it’s ready
1. Update `resources/dictionary.txt` if needed (spellcheck)
1. Request review
1. Merge the PR into the main branch

If that all sounds like gibberish to you, no worries!  The instructions in below give a walkthrough of how to do everything through the GitHub website.

(If you are comfortable with git and GitHub and would prefer, you can instead clone the repo, create a branch with your edits, and then submit a PR.)

*Note:* If you need to add a new chapter, see additional instructions on how to set up your new chapter [here](https://github.com/C-MOOR/C-MOOR_Template/wiki/Add-chapter).  Otherwise, follow the instructions below to edit existing chapters.

## File organization
*WIP*

## Edit a file

Once you’ve identified the file(s) you want to edit, 
1. Navigate to the top level of the repository and find the appropriate file. Click on it to view it, then click the pencil icon in the upper right to edit it.
1. Make any changes you want to make at this time.  (If you intend to make several changes, it’s fine to do only a subset of them right now.  You will have the opportunity to make additional changes later).
1. Click commit changes (upper right, green button), and choose “Create a new branch”.

While working on your edits, you will want to create a “branch”, which gives you a separate copy of the book where you can work without modifying the live website.  Once you’re happy with the updates, you will “merge” them into the `main` branch, and they will then be automatically added to the live website.

A good branch name gives a brief description of the goal of the changes, e.g.  `revise-FlyBase-chapter`.  (If you forget to change the branch name and end up with `username-patch-1`, that’s okay too.)

