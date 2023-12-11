## Overview

You can edit any of the chapters of a C-MOOR book by editing the corresponding .Rmd file in the book's GitHub repository (e.g. https://github.com/C-MOOR/module-model-org-db).  To do this, you will need a GitHub account, and will need to be added to the book's repository so that you have permission to edit it.  Generally, you will:
1. Make any changes you want, using a new branch
1. Open a PR
1. Preview your changes, and continue to work until it’s ready
1. Update `resources/dictionary.txt` if needed (spellcheck)
1. Request review
1. Merge the PR into the main branch

If that all sounds like gibberish to you, no worries!  The instructions in below give a walkthrough of how to do everything through the GitHub website.

(If you are comfortable with git and GitHub and would prefer, you can instead clone the repo, create a branch with your edits, and then submit a PR.  This will go smoother if you have been added to the repo - some of the GitHub actions won't work in a fork.)

**Note:** If you need to add a new chapter, see additional instructions on how to set up your new chapter [here](https://github.com/C-MOOR/C-MOOR_Template/wiki/Add-chapter).  Otherwise, follow the instructions below to edit existing chapters.


## File organization

When viewing the book's repository, you can see a list of all the files used in the book by looking at the file named `_bookdown.yml`.

They are listed in the order they appear in the book.

For technical reasons most book chapters are made up of two (or more) .Rmd files:

1. A numbered file (e.g. `02a-prelab_model_organisms.Rmd`) which only contains the chapter title
1. One or more files that contain the contents of the chapter  (e.g. `​​model_org_Drosophila.Rmd` or `database_FlyBase.Rmd`).  These are usually the files you want to edit (unless you want to change the chapter title).

So, if you want to edit one of the existing book chapters, first look in `_bookdown.yml` to figure out the name of the file you need to edit, and then you can find that file in the root directory of the repository and make any changes you need.


## Edit a file

Once you’ve identified the file(s) you want to edit, 
1. Navigate to the top level of the repository and find the appropriate file. Click on it to view it, then click the pencil icon in the upper right to edit it.
1. Make any changes you want to make at this time.  (If you intend to make several changes, it’s fine to do only a subset of them right now.  You will have the opportunity to make additional changes later).
1. Click commit changes (upper right, green button), and choose “Create a new branch”.

While working on your edits, you will want to create a “branch”, which creates a separate copy of the book where you can work without modifying the live website.  Once you’re happy with the updates, you will “merge” them into the `main` branch, and they will then be automatically added to the live website.

A good branch name gives a brief description of the goal of the changes, e.g.  `revise-FlyBase-chapter`.  (If you forget to change the branch name and end up with `username-patch-1`, that’s okay too.)

**Note:** If you don't have permission to edit the book, it won't let you create a branch and may offer instead create a "fork" (an independent copy of the book owned by you rather than C-MOOR).  If this happens, stop here and ask to be added to the book.

If you're not sure whether you're in a fork or a branch, you can can tell the difference by looking at who owns the repo - if the repo name and url say `C-MOOR/book-name` then you're good; if they say `your-username/book-name` then you need to be added to the original repo and then try again.


## Open a PR

Once your branch exists, you can open a **pull request** so you can preview the changes to the book.

A pull request (usually abbreviated “PR”) is a bit like “track changes” in Microsoft Word, or “suggesting” mode in Google Docs.  It shows a comparison of *your entire branch* (all the changes you’ve made in all files) with the main branch, so that you and your team can review the changes.

You can see instructions on how to open a PR at [ottrproject.org](https://www.ottrproject.org/writing_content.html#Open_a_pull_request)

It is totally fine (and even encouraged!) to open a PR for a branch that you’re still in the middle of working on.  Setting up a PR will render a preview of the book with your changes, which can be helpful to you as you write and also lets you easily share your changes with others so they can offer feedback.

(FYI, work-in-progress PRs may or may not be welcome in other GitHub repositories; some repos prefer you to wait until your edits are complete and ready for review before opening a PR.  But for C-MOOR books, go for it!)

Once you open a PR, you should see some “GitHub Actions” running towards the bottom of the PR page.  These will generate a preview of the book, and will add a comment to your PR with a  link to the preview (this will take a few minutes; you can see the status towards the bottom of the PR page).  Note that, for technical reasons, the preview looks slightly different (mainly the menu bar and table of contents) than the main book - this is fine.  The contents of the book chapters themselves should render the same in the preview as they will in the main book.

### Troubleshooting

Occasionally the preview will fail - usually because of a typo somewhere, e.g.
- Mistakes in R code in the book
- Missing quotes/commas, or incorrect indentation in a configuration file (e.g. _bookdown.yml)
- Forgetting to make your Google Slides public, if your book is pulling images from a Google Slide deck

If you have any technical difficulties, you can reach out to the C-MOOR team for help troubleshooting.


## Continue editing

Your PR is connected to your *branch*, not to any specific file or change you’ve made.  Once you’ve opened a PR, you can continue to make edits, and the preview will automatically update to reflect your new changes.  You just need to **make sure your edits all happen in the branch associated with your PR**.

To make additional edits:
1. Navigate back to the top level of the repository, and make sure you are in the correct branch using the dropdown menu in the upper left.
    1. ![image](https://github.com/C-MOOR/C-MOOR_Template/assets/13210811/897ed2c0-a90d-4994-ab57-413cb81b146b)
    1. You can double check which branch you are in by looking at the url - you should see your branch name in the url.  For example, if you are on a branch named `add-database-pubmed`, the the url will look like this:
`https://github.com/C-MOOR/module-model-org-db/tree/add-database-pubmed`
1. Find the file you want to edit.  Click on it to view it, then click the pencil icon in the upper right to edit it.
1. Make your edits, then click commit changes (upper right, green button), and choose “Commit directly to the `your-branch-name` branch”.
1. Go back to your PR, and you should see that the rendering, spell-check etc. actions are being rerun.  After a couple of minutes the preview should be updated with your latest edits.

While working on your PR, don’t worry too much about “what should be in a commit”.  Commits capture and summarize the history of your changes as you make them, in all their messy glory :).

### Commit messages

Commit messages should be informative and short - they’re there to give an at-a-glance story about the changes being made. 
- Some examples might be “add section on FlyBase IDs”, “add photo of fruit fly”, “rewrite FlyBase intro”.
- Work can be split across multiple commits, e.g. “start section on fruit fly life cycle”, “work on fruit fly life cycle”, “more work on fruit fly life cycle”, “finish drafting fruit fly life cycle”.
- It’s fine to have little commits, e.g. “fix header format”, “update link”, or “typos”.

When working on a C-MOOR book, we recommend committing early and often, so that you can see your changes in the preview.


## Update spellcheck

If you’ve added new content, you may need to update the spellcheck dictionary with any new biology/science words.

The spellcheck action has a file that contains a list of words that should be permitted (similar to “Add to dictionary” in Microsoft Word).  This file can be found at `resources/dictionary.txt`.

Add any new words on new lines.  We usually keep the list in alphabetical order to keep things organized, but the computer doesn’t care what order the words are in as long as they are each on their own line.


## Request Review

If it’s a small edit, (e.g. typos, formatting, updating links, small wording changes) or an edit that’s time-sensitive, you can skip review.

Otherwise, alert people to review your changes.  Because the PR generates a preview, it’s easy to share with people even if they aren’t comfortable with GitHub - you can link them directly to the first page of the preview.

GitHub provides features to “request review” from someone, and if they review your work through GitHub they can comment on individual lines and make suggestions that you can accept/reject with the click of a button (similar to "Track Changes" in Microsoft Word or "Suggestions" in Google Docs).  These features can be accessed from the PR page (upper right).  This is convenient if everyone is comfortable with GitHub, but is definitely not required.  Use whatever platform(s) you and your reviewers are comfortable with and active on to let people know it’s ready for review and collect any feedback.


## Merge into `main`

Finally, you’re ready to get your changes onto the live website!

After all the ceremony of setting up your PR, merging is quite easy.  Just scroll down to the bottom of your PR and click “merge”.  Wait a few minutes for the site to rerender, then double check the live site to make sure your changes went through.

If there are any problems, you can open a new PR to fix them.  And feel free to bother the C-MOOR team if you have any technical difficulties.

TADA! You have updated the book.

