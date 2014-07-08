### Instructions
1. Create a new issue identifying the upcoming release.  
1. Copy and paste the text below into the issue.  It should automatically format into a list of check boxes

*--- Copy Below this Line ---*

\### Documentation<br>
\- [ ] Wiki – Update Wiki documentation to reflect any changes to existing features<br>
\- [ ] Local – Update internal documentation to reflect any changes to existing features<br>
\- [ ] Wiki – Add new documentation to Wiki for any new features<br>
\- [ ] Local – Add new internal documentation for any new features<br>

\### Build<br>
Tested with the following build method:<br>
\- [ ] AutoTools<br>
\- [ ] CMake<br>

\### Distro<br>
These tests were performed on the following Linux distributions:<br>
\- [ ] Ubuntu LTS<br>
\- [ ] Ubuntu<br>
\- [ ] CentOS/Redhat<br>
\- [ ] Fedora<br>
\- [ ] Other<br>

\### Browser<br>
These tests where performed using recent versions of the following browsers:<br>
\- [ ] FireFox<br>
\- [ ] Chromium<br>
\- [ ] Chrome<br>
\- [ ] Internet Explorer<br>
\- [ ] Safari<br>
\- [ ] Mobile (state browser)<br>
\- [ ] Other<br>

\### Startup<br>
\- [ ] Verify initscript can auto-start ZoneMinder during the boot process<br>
\- [ ] Verify initscript can manually stop, start, and restart ZoneMinder<br>

\### Filters<br>
\- [ ] Verify a filter can be manually executed<br>
\- [ ] Verify a background filter runs automatically<br>

\### Authentication<br>
\- [ ] None - Trivial<br>
\- [ ] Plain – Set authentication to plain and verify<br>
\- [ ] Hashed – Set authentication to hashed and verify<br>
\- [ ] Remote – Set authentication to remote and verify<br>

\### Streaming Methods<br>
\- [ ] Local – Verify successful stream from this camera type<br>
\- [ ] Http – Verify successful stream from this camera type<br>
\- [ ] Ffmpeg – Verify successful stream from this camera type<br>
\- [ ] Libcurl – Verify successful stream from this camera type<br>
\- [ ] Libvlc – Verify successful stream from this camera type<br>

\### Recording Functions<br>
\- [ ] Monitor - Verify this function works<br>
\- [ ] Modect - Verify this function works<br>
\- [ ] Record - Verify this function works<br>
\- [ ] Mocord - Verify this function works<br>
\- [ ] Nodect - Verify this function works<br>

\### PTZ Control<br>
\- [ ] Verify ptz control works<br>

\### Skins<br>
\- [ ] Classic – verify field alignments<br>
\- [ ] Flat – verify field alignments<br>

\### Log Files<br>
\- [ ] Inspect log files for anything unusual<br>

\### Upgrade<br>
\- [ ] zmupdate - Verify an upgrade for a recent minor release<br>
\- [ ] zmupdate – Verify an upgrade for a past major release<br>

\### Optional Features<br>
\- [ ] X10 - verify basic communication with an x10 device<br>
\- [ ] E-mail – verify events are sent through e-mail<br>
\- [ ] Upload – verify events are uploaded<br>
\- [ ] eyeZm – verify this works<br>
\- [ ] Cambozola – verify from Internet Explorer<br>


\### API<br>
\- [ ] Verify that you can query monitors and events