This command allows to replace name in death notices and bottom bar, however won't replace GOTV player bars on left/right side of the screen.

# PanoramaUI

This command has breaking changes in the HLAE PanoramaUI edition, please stick with the built-in command help and the changelog examples until this manual entry is updated: https://github.com/advancedfx/advancedfx/wiki/Source%3Amirv_replace_name

# Supported games

* Counter-Strike: Global Offensive

# Mini tutorial

You need to find out the id of the player of whom you want to replace the player name:

Enable<br/>
<tt>mirv_replace_name debug 1</tt>

Now when the player name is requested by the game (i.e. if the player does a kill and the death notification would be drawn), then the console will print s.th. like this:<br />
<tt>CUnknown::GetPlayerName: 7 -&gt; SomeName</tt>

Now you know that the player with name SomeName has the id 7.

You can use this to replace the player name now:<br />
<tt>mirv_replace_name 7 &quot;New fancy Name&quot;</tt><br />
The quotation marks are only needed, if the name contains spaces.

You can view the current active replacements using<br />
<tt>mirv_replace_name list</tt>

You can remove a particular replacement as follows (in our example the mapping for player 7):<br />
<tt>mirv_replace_name delete 7</tt>

If you have several replacements enabled and want to remove them all use:<br />
<tt>mirv_replace_name clear</tt>

# Reference

The command has a built-in reference, just enter<br />
<tt>mirv_replace_name</tt><br />
without parameters in console to print it.

# See also

* [[Source:Commands]]
