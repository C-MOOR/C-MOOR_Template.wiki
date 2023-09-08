## Overview

You can edit any of the chapters of a C-MOOR book by editing the corresponding .Rmd file in the book's GitHub repository (e.g. https://github.com/C-MOOR/module-model-org-db).  Generally, you will
1. Make any changes you want, using a new branch
1. Open a PR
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

## Open a PR

Once your branch exists, you can open a **pull request** so you can preview the changes to the book.

A pull request (usually abbreviated “PR”) is a bit like “track changes” in Microsoft Word, or “suggesting” mode in Google Docs.  It shows a comparison of *your entire branch* (all the changes you’ve made in all files) with the main branch, so that you and your team can review the changes.

You can see instructions on how to open a PR at [ottrproject.org](https://www.ottrproject.org/writing_content.html#Open_a_pull_request)

It is totally fine (and even encouraged!) to open a PR that you’re still in the middle of working on.  Setting up a PR will render a preview of the book with your changes, which can be helpful to you as you write and also lets you easily share your changes with others so they can offer feedback.

(FYI, work-in-progress PRs may or may not be welcome in other GitHub repositories; some repos prefer you to wait until your edits are complete and ready for review before opening a PR.  But for C-MOOR books, go for it!)

Once you open a PR, you should see some “GitHub Actions” running towards the bottom of the PR page.  These will generate a preview of the book, and will add a comment to your PR with a  link to the preview.  Note that, for technical reasons, the preview looks slightly different (mainly the menu bar and table of contents) than the main book - this is fine.  The contents of the book chapters should render the same in the preview as they will in the main book.

### Troubleshooting

Occasionally the preview will fail - usually because of a typo somewhere, e.g.
- Mistakes in R code in the book
- Missing quotes/commas, or incorrect indentation in a configuration file (e.g. _bookdown.yml)
- Forgetting to make your Google Slides public, if your book is pulling images from a Google Slide deck

If you have any technical difficulties, you can reach out to the C-MOOR team for help troubleshooting.

