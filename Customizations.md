## bookdown yaml settings

The yaml settings for bookdown are split between two files:

1. `_output.yml`
2. The yaml header of `index.Rmd`

### 1. `_output.yml` - don't edit

The `output.yml` file will be synced with C-MOOR_Template to keep it up to date.  This enables us to do things like updating the logo or links for C-MOOR.

This means you should not make changes to `_output.yml` as they will be lost when C-MOOR_Template sends out an update.

### 2. `index.Rmd` - customize to your needs

`index.Rmd` comes with some yaml settings that are useful defaults and help set a consistent look and feel for C-MOOR books, but you can  add/modify/remove them as needed.

Settings in `index.Rmd` will override settings in `_output.yml` if needed.  If you do find it necessary to override settings, raise an issue in C-MOOR_Template - this may indicate some adjustments are needed to `_output.yml`.

Source:
> "All documents located in the same directory as _output.yml will inherit its options. Options defined explicitly within documents will override those specified in the shared options file." https://bookdown.org/yihui/rmarkdown/html-document.html#shared-options

### Exceptions

#### css

OTTR requires the css to be specified in `_output.yml`, not `index.Rmd`.  If a repo needs custom css, they will need to modify `_output.yml` and then decide how to deal with receiving updates from C-MOOR_Template

- Could unsubscribe from updates to _output.yml by setting up a separate group in C-MOOR_Template `sync.yml`.  The repo would not receive changes if there are updates to the C-MOOR logo, header image, etc.
- Could continue to receive updates, and just make sure to add back their css to _output.yml before merging each sync PR.  Annoying, but I think we won't be sending out updates very frequently, so hopefully not too much of a burden?
- Depending what the css changes are, could instead consider adding them to C-MOOR_Template instead, which would make it available to all repos based on C-MOOR_Template

### Notes on default settings

#### `split_by`

The `split_by` option lets you set whether to split the rendered output into separate pages at each H1 header (`split_by: chapter`) or at each H2 header (`split_by: section`)

For C-MOOR_Template we default to `split_by: section`, but this can be changed in `index.Rmd`.

Splitting by section helps prevent content chapters from getting overwhelmingly long.  For shorter chapters that are better suited to stay on a single page, skip H2 headers and just use H3s to prevent the chapter from being split up.  This works well when you have a mix of long content chapters (use H2s), and short assignment chapters (use H3s).  C-MOOR modules should generally use this structure to maintain consistency and reusability.

## Footer

To make edits to the footer that is displayed on all pages, you can edit `footer.html` (located in the root directory)
