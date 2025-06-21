This can replace the names of players in some parts of the HUD, such as the killfeed and [...?]

# Supported Games

Counter-Strike 2. For CS:GO, see [[Source:mirv_replace_name|Source:mirv_replace_name]].

# Usage

First you will need to find either the user ID or XUID of the player that you want to replace the name of:

* `mirv_replace_name help players`

The user ID is usually different for every demo, so if you want to only affect a specific player in every demo, use XUID instead.

UserID example:
* `mirv_replace_name byUserId add 1 NewName`

XUID example:
* `mirv_replace_name byXuid add x1234567890 "Name with Spaces"` // Use quotation marks when spaces are present

## Print existing settings

* `mirv_replace_name byUserId print`
* `mirv_replace_name byXuid print`

## Remove settings

* `mirv_replace_name byUserId remove <id>`
* `mirv_replace_name byXuid remove x<numbers>`

# See also

* [[Source2:mirv_deathmsg]]

