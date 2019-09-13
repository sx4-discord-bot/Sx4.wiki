# V2.2

* Updates
    * Tax avoiders have been removed.
    * You can now sort and reverse order on any leaderboard command using the sort and reverse options, ie: `lb bank --sort=name --reverse` this would sort the leaderboard by the users name and would reverse it so it's z-a rather than a-z. 
    * When using help on a command/module it is now case insensitive, it'll default to a module if no options are given in the case there's a command and module with the same name. 
    * Added module and command options on help which if used will only search for modules/commands when using them. For example: `help welcomer --command` would disregard defaulting to the module and show you the help for the command.
    * Added server, channel and user options for usage and top commands this allows you to filter these commands by usage by a certain server/user/channel.
    * Added trigger edit, so you can edit your triggers rather than having to delete and re-add them.
    * Added command and module options to `blacklist disabled commands` to filter by module and command.
    * You can now update any modlog as long as you have administrator.
    * Added `edge`, adds the edge effect to any image/gif.
    * Added `invert`, inverts the colours of any image/gif.
    * Added `canny`, adds the canny effect to any image/gif.

* Bug Fixes
    * Fixed a bug which meant you couldn't check how much reputation you had through the amount option in reputation.
    * Fixed a bug which meant you could activate a Lended Pickaxe even if you didn't have one.
    * Fixed a bug where the welcomer would not be sent to dms if the option was on.
    * Fixed a bug which meant whitelisting and blacklisting commands/modules wouldn't work under certain conditions.
    * Fixed a bug where a delete message wouldn't be logged if it was solely an attachment.

* Improvements
    * Sx4 now uses MongoDB over RethinkDB, this should mean queries are quicker so even faster response time (Probably won't be noticeable) 
    * Sx4s data structure has been improved all around to improve the speeds of queries and to be more organized 
    * Renamed suggestion delete to suggestion reset to follow consistencies and delete is now a new alias for suggestion remove.
    * When using reminder add with the at syntax it'll now take into account the time zone you provided when comparing the current date if you don't provide a date for the command, ie: `reminder add thing at 19:00 PST`

* Important Information
    * As of this version, Sx4 now stores all messages it sees. These messages will be used for statistics only, they will not be sold to any third parties and there will be no way for the public to view any 
    message which is stored. This will be done to give you more statistics to view in your servers we will also use the data to show you statistics for the bot. These statistics will be added to the server stats command in the future after checking the performance of the current storing methods.
    * In the message object these are the things which are stored:
        * Message Id
        * Guild Id
        * Channel Id
        * Author Id
        * Shard Id
        * Edited
        * Timestamp
        * Attachments (This is true or false based on whether the message has attachments or not, it does not store the attachments used)
        * Message content