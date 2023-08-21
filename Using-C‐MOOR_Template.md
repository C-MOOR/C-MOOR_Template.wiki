To create a new C-MOOR module from C-MOOR Template, follow the instructions for [starting a new OTTR course](https://www.ottrproject.org/getting_started.html#Starting_a_new_OTTR_course) with the following changes:

- Use [C-MOOR_Template](https://github.com/C-MOOR/C-MOOR_Template) instead of OTTR_Template at the template repository that you will make a copy of.
- If the new repo belongs to the C-MOOR organization
  - You should be able to skip "*set up your GitHub personal access token*" since it's already been set up for C-MOOR.
  - Skip "*set up branch rules*" - this requires a paid account, and C-MOOR is using the free tier
- For "*enroll your repository for OTTR updates*", instead of adding your repo to the OTTR_Template `sync.yml`, add it to the C-MOOR_Template [`sync.yml` file](https://github.com/C-MOOR/C-MOOR_Template/blob/main/.github/sync.yml).  C-MOOR_Template will pass along updates from OTTR after making any necessary adjustments.

## License

Your new repository will be set up with a CC-BY 4.0 License.  If you wish to use a different license and/or to include material that is distributed under a different license, you should:

1. Update `LICENSE.md`
2. Update `footer.html`
