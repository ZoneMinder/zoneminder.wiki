We need to focus on getting our house in order before we consider larger, newer features.

At the same time, we should focus on specific issues for specific releases, so that we can release more often.

## 1.28.1

Open for comments

-Finish up RTSP additional fixes
-Build and Test
-Verify we have "cherry picked" the desired commits from master

## 1.28.2

Proper `zms` MPEG streaming.

Requirement:  Able to reliably stream existing events, and live streams, as `mode=mpeg&format=webm` and `mode=mpeg&format=mp4`

'Reliably' should be defined:  For existing events, they should play from start to finish, and allow pausing and jumping.  For live streams, a certain amount of time should be specified - say, 5 minutes, for now.  We can then do a page reload, in order to work around any memory leaks in `zms`.

## 1.28.3

`zms` bug and memory leak fixes.

Goal: Play live streams, via zms, in `mode=mpeg&format=webm` and `mode=mpeg&format=mp4`, indefinitely.

## 1.28.?

???

## 1.29

 * Release Candidate of the new bootstrap skin
 * ???