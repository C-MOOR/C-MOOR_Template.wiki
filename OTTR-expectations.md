OTTR hardcodes some expectations about where certain files and settings are, so we can't move them.  Here are some we know about:

Files:

- `style.css` and `box_images/` need to stay in the top of `/assets` (not in a subdirectory), or OTTR's tocless render breaks

Settings:

- css must be set in `_output.yml` (not `index.Rmd`), or OTTR's tocless render breaks, or OTTR's tocless render breaks