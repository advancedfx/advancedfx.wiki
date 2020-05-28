**_Not recommended for beginners!_**

Allows stopping the time without affecting campaths or other HLAE features that rely on demo time.

## Commands

`mirv_time mode` currently supports `curTime` (default behaviour, pauses when demo is paused) and `resumePaused` (resumes when paused).

`mirv_time pausedTime` Print / set currently used paused time (added to curTime).

**Be aware that time travel may have side effects**: examples are stateful features like mirv_aim and some mirv_calcs.

**Tip**: You can use `mirv_cmd add` to schedule the pausing / un-pausing (and mirv_cmd save / load to save / load it to / from an XML file), one should also combine it with setting `mirv_time pausedTime` e.g. to 0.

# See also

* [[Source:Commands]]