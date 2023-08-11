## Syncing

To send out a sync
1. Go to Actions and click "Sync Files" (you may need to first click "Show more workflows")
1. Click the "Run workflow" dropdown
1. Leave the branch set to main
1. Leave the "Tag to use?" set to 'null'
1. Click the "Run workflow" button

There is also a "Test Sync Files" action which lets you send out a sync to a single repository.  This can be useful for double checking the updates before sending them out to all the repositories.  Note that this will always use the top list of files from sync.yml, so it can't be used to test sync any specialized file subsets.