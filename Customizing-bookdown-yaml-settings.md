The yaml settings for bookdown are split between two files:

1. `_output.yml`
2. The yaml header of `index.Rmd`

## 1. `_output.yml` - don't edit

The `output.yml` file will be synced with C-MOOR_Template to keep it up to date.  This enables us to do things like updating the logo or links for C-MOOR.

This means you should not make changes to `_output.yml` as they will be lost when C-MOOR_Template sends out an update.

## 2. `index.Rmd` - customize to your needs

`index.Rmd` comes with some yaml settings that are useful defaults and help set a consistent look and feel for C-MOOR books, but you can  add/modify/remove them as needed.

Settings in `index.Rmd` will override settings in `_output.yml` if needed.  If you do find it necessary to override settings, raise an issue in C-MOOR_Template - this may indicate some adjustments are needed to `_output.yml`.

Source:
> "All documents located in the same directory as _output.yml will inherit its options. Options defined explicitly within documents will override those specified in the shared options file." https://bookdown.org/yihui/rmarkdown/html-document.html#shared-options