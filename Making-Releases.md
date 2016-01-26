# About
This document describes how to port the changes to the official [gajim-plugins](https://trac-plugins.gajim.org/browser)
repository.

# Tagging a release

1. Execute `git changelog`. Add version number and sum up changes where it does
   seem to make sense. The `CHANGELOG` file should not just mirror the git
   history.
2. Bump the version number in `manifest.ini`
3. Commit the created changes with the message: *"Release version 0.X"*
4. Create a **signed** git tag with `git tag 0.X --sign -m "Release version 0.X"`
5. Push the changes and tag to GitHub `git push origin master --tags`

# Making the release available

To make the release available via Gajim Plugin Installer, the change history
from the `gajim-omemo` repository needs to be migrated to the `gajim-plugins`
Mercurial repository.

## Prerequisites

This guide assumes that you have installed `git`, `mercurial` and
`git-remote-hg`. You (obviosly) have a `gajim-omemo/` directory and you have SSH
access to the `gajim-plugins` Mercurial repository.

Using the `git-remote-hg` clone `gajim-plugins` like this
```shell
git clone "hg::ssh://hg@hg.gajim.org/gajim-plugins"
```

## Migrating history

1. Create patches with `git format-patch 0.X-1.. -o ../gajim-plugins`
2. `cd ../gajim-plugins`
3. Create an omemo integration branch `git checkout -b omemo-0.X`
4. Import history `git am *.patch --directory=omemo/`


## Make Checks

After the history is imported you need to test the omemo plugin. There are at
the moment no automatic tests, you have to do it by hand. Symlink the omemo
plugin directory with your `~/.local/share/gajim/plugins/omemo` and make some
manual tests.


## Publishing

Merge the omemo integration branch and push it
```shell
git checkout master
git merge --no-ff omemo-0.x -m "Release omemo plugin version 0.X"
git push origin master
```