This command allows to filter death notifications and to control the death notification display time.

# PanoramaUI

This command has breaking changes in the HLAE PanoramaUI edition, please stick with the built-in command help and the changelog examples until this manual entry is updated: https://github.com/advancedfx/advancedfx/wiki/Source%3Amirv_replace_name

# Supported games

Only Counter-Strike: Global Offensive is supported!

# Mini tutorial

## Only show kills by a specific player

Let's assume you want to only show kills by player PlayerName:

Enable<br />
<tt>mirv_deathmsg debug 1</tt>
and wait until PlayerName does a kill, then write down the attackerUid (or wait until he gets killed and write down the victimUid).

Now if you want to block everything except kills by that player use the uid number you just noted down:

<tt>mirv_deathmsg block !_uid_ \*</tt>

Or if you want to see him getting killed too, then enter this instead:

<tt>mirv_deathmsg block !_uid_ !_uid_</tt>

If you want to clear all blocks again enter:

<tt>mirv_deathmsg block clear</tt>

## Setting death notice display time

This on is easy, just enter

<tt>mirv_deathmsg cfg noticeLifeTime _f_</tt>

Where _f_ is a floating point value in seconds, i.e. 100 or 7.5.

To restore the default behaviour enter:

<tt>mirv_deathmsg cfg noticeLifeTime -1</tt>

Currently the settings will be applied when the next death message is printed (whether blocked or not). Meaning don't be surprised if it takes that long to update your new settings.

## Modify display time of specific death messages

This is possible with the <tt>mirv_deathmsg modTime</tt> command.

It is similar to the <tt>mirv_deathmsg block</tt> command described above, except that it takes an additional **multiplier value** argument that overrides the game's default multiplier value (<tt>mirv_deathmsg cfg localPlayerLifeTimeMod</tt> for highlighted frags, 1.0 for other frags). A negative multiplier value means blocking the message (so <tt>mirv_deathmsg modTime</tt>  is just a generalization of <tt>mirv_deathmsg block</tt>).

The resulting death notice life time is [<tt>mirv_deathmsg cfg noticeLifeTime</tt>] * [multiplier value] for matched entries (if there are multiple matching entries, then the last entry's value is used, except if any of the entries has a negative value, then the entry is blocked).

For example to display all death messages by player with id _uid_ 1.5 times as long as other messages (this is the default value for highlighted death messages) enter:<br />
<tt>mirv_deathmsg modTime _uid_ * 1.5<br />
mirv_deathmsg modTime * _uid_ 1.5</tt>

**If you just want to control the highlighted death message duration alone, then there is a much easier way**, see 
[[Display highlighted player death messages longer|Source:mirv_deathmsg#display-highlighted-player-death-messages-longer]]

## Clearing the feed

You can clear the feed by setting <tt>mirv_deathmsg cfg noticeLifeTime 0</tt>. Then the next frag will make the death message feed clear. Don't forget to restore the default behaviour by setting <tt>mirv_deathmsg cfg noticeLifeTime -1</tt>. 

## Controlling highlighting

### Control which player is highlighted

Let's assume you want to highlight player PlayerName:

Enable<br />
<tt>mirv_deathmsg debug 1</tt>
and wait until PlayerName does a kill, then write down the attackerUid (or wait until he gets killed and write down the victimUid) printed into console.

Now if you want to highlight that player in the death notices use the _uid_ number you just noted down:

Enter into console:<br />
<tt>mirv_deathmsg highLightId _uid_</tt>

### Disable highlighting

Enter into console:<br />
<tt>mirv_deathmsg highLightId 0</tt>

### Restore default game behaviour

Enter into console:<br />
<tt>mirv_deathmsg highLightId -1</tt>

### Display highlighted player death messages longer

For the highlighted player the death notice life time is calculated by <tt>localPlayerLifeTimeMod * noticeLifeTime</tt>. The default value for localPlayerLifeTimeMod is 1.5, the default value for noticeLifeTime is 5.0. You can set localPlayerLifeTimeMod to an different value using <tt>mirv_deathmsg cfg localPlayerLifeTimeMod</tt>. To restore the default behaviour set it to -1.

## Viewing default values for items in mirv_deathmsg cfg

If you enter mirv_deathmsg cfg alone, then you will see, that HLAE uses -1 to signal to use the default value for an item.
The default value can be viewed in console by setting <tt>mirv_deathmsg debug 2</tt> and waiting for a frag to happen.

# <tt>mirv_deathmsg fake</tt>

This sub-command allows faking death notifications, for more information see [[mirv_deathmsg fake|Source:mirv_deathmsg fake]].

# More options

There are more options for the mirv_deathmsg command and it's subcommands, just enter the command / subcommand without parameters to get a help printed in console.

# See also

* [[Source:Commands]]
