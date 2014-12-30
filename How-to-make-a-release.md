## Overview
This document will details the steps required to be taken in order for a new release to be made.  These examples assume you are releasing 1.26.4, with the previous version being 1.26.3.


## Make it so!

### Update version files
1. git pull
1. Update /configure.ac
1. Update /version
1. Update /CMakeLists.txt
1. Update /distros/debian/changelog
1. Update /distros/ubuntu1204/changelog
1. git add .
1. git commit -m 'Bumping to version $version'
1. git push origin master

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

### Update zoneminder.com
```

### Post an update to https://www.facebook.com/zoneminder
```

### Post an update to the twitter feed