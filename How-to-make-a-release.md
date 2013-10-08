## Overview
This document will details the steps required to be taken in order for a new release to be made.  These examples assume you are releasing 1.26.4, with the previous version being 1.26.3.


## Make it so!
1. Update configure.ac
1. Update version
1. Update distros/debian/Changelog
1. Update distros/debian/postinst
1. Update distros/ubuntu1204/Changelog
1. Update distros/ubuntu1204/postinst
1. Update "Version:" string in distros/redhat/zoneminder.cmake.el6.spec & zoneminder.el6.spec
1. Update "Version:" string in distros/fedora/zoneminder.cmake.f19.spec & zoneminder.f19.spec
1. CMakeLists.txt
1. Tag your release.  If you're not using GPG, replace ```-s``` with ```-a```.
```
git shortlog --format='[%h] %s' v1.26.3..HEAD|git tag -s -F - v1.26.4
```
As we don't have a good changelog anywhere, I like to keep a shortlog of the commits with each tag and with each release.
1. Push the tag
```
git push origin v1.26.4
```
1. Create a github release from that tag.  Include the shortlog in the release message surrounded in backticks to preserve formatting.
1. Finally, bump the version number:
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