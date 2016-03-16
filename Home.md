Welcome to the jk64-plugin-youtube wiki!

## Plugin Attributes Reference

* **Autoplay** Set to Yes to have video automatically start playing on page load.

* **Allow Fullscreen mode** Set to No to hide the full-screen button in the player.

* **Show Related afterwards** Set to No to stop "related" videos being offered after video ends.

* **Start from** Set to the number of seconds from video start to start playing from. Substitution variable is allowed, e.g. `&P1_START.`

* **End at** Set to the point of the video to stop playing (that is, number of seconds from start of video, not relative to the "start from" attribute). Substitution variable is allowed, e.g. `&P1_END.`

* **Show video annotations by default** This is the default setting for the player. The user can show/hide video annotations at runtime.

* **Loop** Set to Yes to make the video play in a loop. (Note: if you set the Start and End attributes, they seem to only apply to the first playing; on the first repeat it seems to go back to playing the entire video)

* **Show info** Set to No to hide info like the video title, uploader, etc.

* **Show controls** Set to No to hide the player controls.

* **Width** width of the player in pixels (value less than 200 will be ignored).

* **Height** height of the player in pixels (value less than 200 will be ignored).

* **Source** set to the Youtube video ID.

## Useful links:

* https://developers.google.com/youtube/player_parameters
* [apex.world](https://apex.world)