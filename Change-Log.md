0.0.5
* Added !ping
* Added !export config
* Added !urbanDictionary
 * !ud tag
* Added !vote
 * !vote up/+
 * !vote down/-
 * If a song is down voted 3 times we will auto purge the track from the playlist.
 * If a song is voted up It will appear a little more often
* Added !play title "Sonic R"
 * This will find the tracks that contains Sonic R.  If one track is returned then we will queue it up.  If 2 or more return we will return the results to the user to refine the search again.
* User can only now submit 5 tracks to the queue
 * This can be adjusted in the config
* Added !maxSubmitted to adjust the ma number of tracks a user can submit to the queue.
* Added !smut
 * !smut danbooru tag  
* Added !vol arg
 * Pass a value between 1 and 100 for a percent value.
* Fixed the bot from disconnecting right away from the voice room when connection to the gateway is lost.
 * Still disconnects from voice rooms… still looking into it
* Rolled back player.SendAudio to the first implementation to see if it helps with the disconnect errors
* Changed !play to now also respond to search query's from the index
* Changed the max a log file will grow to; is now 1mb before its archived.
* Fixed the frequency the bot hits YouTube to get data.
 * Storing the filename in the list and checks to make sure it can find the file.  If it is unable to them it will go download the file.
* Fixed !queue
 * Now supports args to define the number of value you want returned
 * Now supports reading from the library queue rather than just user submitted values
* Changed !export to need to be an in the admins role to run the function.
 * Change was made because of !export config contains bot's key.
 * This lets someone else pick up the bot if something happens to the main server and they can run a copy of the bot as a failover if needed.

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