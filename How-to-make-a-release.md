## CURRENTLY UNDER CONSTRUCTION

## Overview
This document details the steps required to be taken in order for a new release to be made.  Release versions always take the form x.xx.x. For example, 1.30.0.

### Prerequisites
1. Install github-changelog-generator https://github.com/skywinder/github-changelog-generator
1. Generate your own github token https://github.com/settings/tokens/new
1. The ZoneMinder github project is already on your local drive and "upstream" points to the main repository.

### Release Naming Conventions
The ZoneMinder project uses the following triple dotted notation for release names:

1. a.bb.c where "a" is the major release, "bb" is the minor release, and "c" is the micro release. **Important:** Releases must always have a micro release value. Do not neglect this.
1. Release candidates shall append the suffix "-rcX" where "X" is the next available integer, starting with 1.

### User Forum
1. Create a new forum topic titled "ZoneMinder x.xx.x"
1. Review existing forums topics and consider archiving the oldest version

### Create a local release branch
1. Make sure you are in the master branch
```
   git checkout master
```
1. Make sure your local master branch is up to date
```
   git pull upstream master
```
1. Bump the file "version" in the root project folder to x.xx.x
```
   vi version
```
1. Commit changes
```
   git add .
   git commit -m "Bump version to x.xx.x"
```
1. Update the master branch with the new version
```
   git push upstream master
```
1. Create a new release branch
```
   git checkout -b release-x.xx.x
```
1. Create a tag **before** pushing upstream

### Create a new tag
1. Use this command for release candidates: git tag -a vX.XX.X-rcX
1. Use this command for final release: git tag -a vX.XX.X
1. git push 
1. Make sure and set the "-a" annotate flag or Steve will bug you
1. If the tag already exists, use the "-f" flag to force the update
1. git push upstream release-x.xx.x

### Generate the Release Notes
1. Clone the github-changelog-generator project
1. Change into the bin subfolder
1. Run the generator
```
   github_changelog_generator -o ../CHANGELOG.md -t <your github token> --no-issues --future-release x.xx.x --release-branch master ZoneMinder/ZoneMinder
```

### Create the Release on the github site
1. Go to https://github.com/ZoneMinder/ZoneMinder/releases/new
1. In the 'Tag version' field, enter the tag created in the above step (e.g. v1.26.4)
1. Give the release a title (Metallica songs and album names are best)
1. Write a short message to describe the significant changes in this release.  Include the shortlog in the release message surrounded in backticks to preserve formatting.

### Bump the version number in the wiki
```
kjohnson@vps:~/ZoneMinder$ git status
# On branch master
nothing to commit (working directory clean)
kjohnson@vps:~/ZoneMinder$ git pull
kjohnson@vps:~/ZoneMinder$ git checkout gh-pages
Switched to branch 'gh-pages'
kjohnson@vps:~/ZoneMinder$ echo 1.26.4 > version.txt
kjohnson@vps:~/ZoneMinder$ git add version.txt
kjohnson@vps:~/ZoneMinder$ git commit -m 'Bumped version number to 1.26.4'
kjohnson@vps:~/ZoneMinder$ git push origin gh-pages
```

### Follow-Up Tasks
```
1. Bump the version at update.zoneminder.com/version.txt
1. Make an announcement on Facebook
1. Make an announcement on Twitter

