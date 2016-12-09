0.0.4
* Added !np remove
 * Removes the current track from the library list
* Changed the queue system
 * Queue is now built on program startup and rolls though it one by one.
 * Once a track is played its moved to the back of the queue.
* Added Logging
 * Log file can be found .\logs.txt
* Added !restart was added due to some VERY unstable results I'm trying to track down.
* Added !export
 * !export playlist
 * !export blacklist
 * !export log
* Changed !playlist
 * !playlist add url
 * !playlist remove url
* Changed !blacklist
 * !blacklist add url
 * !blacklist remove url