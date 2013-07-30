This page will attempt to explain the branching process that we are following, as well as provide a brief explanation for each of our current (at the time of writing) branches.

We are attempting to follow the branching model as explained [here](http://nvie.com/posts/a-successful-git-branching-model/).

There are currently seven branches:

1. master - We consider origin/master to be the main branch where the source code of HEAD always reflects a production-ready state.
1. develop - We consider origin/develop to be the main branch where the source code of HEAD always reflects a state with the latest delivered development changes for the next release. Some would call this the “integration branch”. This is where any automatic nightly builds are built from.
1. gh-pages - This branch is used to generate the github ZoneMinder page at http://zoneminder.github.io/ZoneMinder/ and has no direct affect on the actual ZoneMinder software.  Leave this one alone (mostly).
1. modern - This is a feature branch, the feature being a complete replacement of the ZM frontend.  Still written in PHP, this frontend leverages the CakePHP framework, jQuery and HTML5.
1. iconnor - This is another feature branch, with iconnor's (connortechnology) code for a distributed model of ZoneMinder.
1. nextimenoplugin - This is nextime's feature branch from https://github.com/nextime/zum, containing only patches not related to mastertheknife's perfpatches or the plugin patch.
1. kfir-proper - This is nextime's feature branch from https://github.com/nextime/zum, with perfpatches from masteroftheknife, plugin support and other patches.