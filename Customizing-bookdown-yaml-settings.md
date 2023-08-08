The yaml settings for bookdown are split between two files:

1. `_output.yml`
2. The yaml header of `index.Rmd`

## 1. `_output.yml` - don't edit

The `output.yml` file will be synced with C-MOOR_Template to keep it up to date.  This enables us to do things like updating the logo or links for C-MOOR.  

## 2. `index.Rmd` - customize to your needs

Settings in `index.Rmd` will override settings in `_output.yml` if needed.  If you do find it necessary to override settings, raise an issue in C-MOOR_Template - this may indicate some adjustments are needed to `_output.yml`.