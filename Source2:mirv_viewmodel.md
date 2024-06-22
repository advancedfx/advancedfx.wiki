Override the default viewmodel and force whether to always be right-handed or left-handed.

# Supported Games

Only Counter-Strike 2 is supported.

# Usage

## Enable the feature

`mirv_viewmodel enabled 1` // 0 to disable.

## Set a custom viewmodel

`mirv_viewmodel set <X> <Y> <Z> <FOV> <0|1>`

X, Y, Z are the offset positions.

FOV is set to 68 by default.

The last value is whether it will be right- (0) or left-handed (1).

Asterisks (*) can be used to keep using the default engine value/state.

# Examples

###### Example #1: Custom viewmodel that is always right-handed

`mirv_viewmodel set 2 2.5 -2 68 0`

###### Example #2: Allow different hands with a custom viewmodel

`mirv_viewmodel set 1 1.5 2 68 *`