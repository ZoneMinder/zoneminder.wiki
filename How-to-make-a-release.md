## CURRENTLY UNDER CONSTRUCTION

## Overview
This document details the steps required to be taken in order for a new release to be made.  Release versions always take the form x.xx.x. For example, 1.30.0.

### User Forum
1. Create a new forum topic titled "ZoneMinder x.xx.x"
1. Review existing forums topics and consider archiving the oldest version

### Create a local release branch
1. git checkout master
1. git pull upstream master
1. Bump the file "version" in the root project folder
1. git add .
1. git commit -m "Bump version to x.xx.x"
1. git push upstream master
1. git checkout -b release-x.xx.x
1. git push upstream release-x.xx.x

### Tag your release.
1. Create the tag
**If you're not using GPG, replace ```-s``` with ```-a```**
```
git shortlog --format='[%h] %s' v1.26.3..HEAD|git tag -s -F - v1.26.4
```
1. Push the tag
```
git push origin v1.26.4
```

### Create a github release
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

