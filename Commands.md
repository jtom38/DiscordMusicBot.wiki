Alpha Commands
* !play
	* Description: Queues up the youtube value submitted
	* Parameter: 1 URL.string
	* Example: !play youtube.com/watch
	* Alias Commands: None
	* Permissions: @Everyone
* !skip
	* Description: Skips the current playing track.
	* Parameter: None
	* Example: !skip
	* Alias Commands: None
	* Permissions: @Everyone
* !stop
	* Description: Stops the music player
	* Parameter: None
	* Example: !stop
	* Alias Commands: None
	* Permissions: @Everyone
* !summon
	* Description: Summons the bot to the users voice room. Starts playing music
	* Parameter: None
	* Example: !summon
	* Alias Commands: None
	* Permissions: @Everyone
* !rm
	* Description: Removes lines from a text channel
	* Parameter: 1 Count.int
	* Example: !rm 100
	* Alias Commands: None
	* Permissions: @Everyone
* !plExport
	* Description: Returns a backup copy of the currently running playlist file.
	* Parameter: None
	* Example: !plExport
	* Alias Commands: !ple
	* Permissions: @mods
* !blExport
	* Description: Returns a backup copy of the current running blacklist file.
	* Parameter: None
	* Example !blExport
	* Alias Commands: !ble
	* Permissions: @Mods
* !defaultRoom
	* Description: On startup join the voice room the is defined in the config file.
	* Parameter: 1 roomID.ulong
	* Example !defaultRoom 139135090637668353
	* Alias Commands: None
	* Permissions: @Admins
	* Notes: If this value is not set the bot will need to be summoned to a room.
* !vol
	* Description: Changes default audio level being sent out by the bot
	* Parameter: 1 volume.int
	* Example: !vol -10
	* Alias Commands: None
	* Permissions: @mods
	* Notes: Currently not working
* !halt
	* Description: Shuts down the bot.  Needs to be restarted from console level.
	* Parameter: None
	* Example: !halt
	* Alias Commands: shutdown
	* Permissions: @Admins
	* Notes: Server owner will need to restart the bot.
* !restart
	* Description: Soft restarts the bot
	* Parameter: None
	* Example: !restart
	* Alias Commands: None
	* Permissions: @Mods
* !shuffle
	* Description: Shuffles the user submitted tracks.
	* Parameter None
	* Example: !shuffle
	* Alias Commands: None
	* Permissions: @Everyone
* !np
	* Description: Displays the information on the currently playing track.
	* Parameter: None
	* Example: !np
	* Alias Commands: None
	* Permissions: @Everyone
* !queue
	* Description: Displays the currently queued tracks submitted by users
	* Parameter: None
	* Example: !queue
	* Alias Commands: None
	* Permissions: @Everyone
* !plAdd
	* Description: Adds url to the playlist.
	* Parameter: 1 
	* Example: !plAdd youtube.com/watch
	* Alias Commands: !pla
	* Permissions: @Mods
* !blAdd
	* Description: Adds url to the blacklist
	* Parameter: 1
	* Example: !blAdd youtube.com/watch
	* Alias Commands: !bla
	* Permissions: @Mods
* !plRemove
	* Description: Removes a url from the playlist
	* Parameter: 1 
	* Example: !plRemove youtube.com/watch
	* Alias Commands: !plr
	* Permissions: @Mods
* !blRemove
	* Description: Removes a url from the blacklist
	* Parameter: 1
	* Example: !blRemove youtube.com/watch
	* Alias Commands: !blr
	* Permissions: @Mods
* !serverids
* !setGroupDefault
* !setGroupMods
* !setGroupAdmin
