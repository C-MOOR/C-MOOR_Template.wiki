## Syncing

To send out a sync
1. Go to Actions and click "Sync Files" (you may need to first click "Show more workflows")
1. Click the "Run workflow" dropdown
1. Leave the branch set to main
1. Leave the "Tag to use?" set to 'null'
1. Click the "Run workflow" button

There is also a "Test Sync Files" action which lets you send out a sync to a single repository.  This can be useful for double checking the updates before sending them out to all the repositories.  Note that this will always use the top list of files from sync.yml, so it can't be used to test sync any specialized file subsets.

## Organization

We want to try to make it easy for repos to do their own thing without getting clobbered by updates from C-MOOR_Template, while still keeping a consistent look and feel across repos as well as keeping their OTTR actions up-to-date.

### Files:

- Where possible, make a subdirectory for C-MOOR_Template files (e.g. `assets/C-MOOR_Template/`) so that the subdirectory can be synced as a whole but repos are free to put their own content into the main directory (e.g. `assets`) however they want
- Sometimes this is not possible (see [OTTR expectations](https://github.com/C-MOOR/C-MOOR_Template/wiki/OTTR-expectations)).  In this case, sync individual files rather than the directory as a whole (e.g. `assets/style.css`, not `assets/`)

### Settings:

- Where possible, put settings we want to keep synced (e.g. displaying the C-MOOR logo at the top of the table of contents) in `_output.yml`, which will be synced.  Put settings that are more like suggested defaults in `index.Rmd`, which is not synced.
- Sometimes this is not possible (see [OTTR expectations](https://github.com/C-MOOR/C-MOOR_Template/wiki/OTTR-expectations)).  This will need to be addressed on a case-by-case basis