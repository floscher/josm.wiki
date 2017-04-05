An inofficial mirror of the Subversion repository for the JOSM OpenStreetMap editor.

The branches have the following purposes:
* **`svn/*`** All branches with prefix `svn/` have been created with `git-svn` and represent the unmodified branches from the SVN repository (note, that the svn:externals are missing from this branches).
* **`trunk`** Every commit gets a corresponding commit on this branch, which adds `.gitignore` files based on the `svn:ignore` property and it also adds the contents of any `svn:external`.
* **`cron`** This branch contains the scripts, that are used to keep this repository up-to-date.