Welcome to the jk64-plugin-youtube wiki!

## Plugin Attributes Reference

* **Autoplay**

  Start playing video automatically on page load.

* **Allow Full-Screen**

  Show the full-screen button in the player.

* **Show related videos from other channels**

  Offer "related" videos from other channels after video ends. (If unticked, related videos from the same channel may be offered)

* **Show video annotations by default**

  The user can show/hide video annotations at runtime.

* **Loop**

  Make the video play in a loop. (Note: if you set the Start and End attributes, they only apply to the first playing; on the first repeat it seems to go back to playing the entire video)

* **Show controls**

  Show the player controls.

* **Modest branding**

  Hide the prominent Youtube logo.

* **Disable keyboard**

  Cause the player to not respond to keyboard controls.

* **Show Captions**

  Show closed captions by default, even if the user has turned captions off. The default behavior is based on user preference.

* **Item value is a Play List**

  Play the playlist identified by the value of the item. Default is to interpret the value of the item as a single video ID.

* **Width**

  Width for the iframe. May be specified in pixels (e.g. `400px`) or percentage of container's size (e.g. `100%`).

* **Height**

  Height for the iframe, typically specified in pixels (e.g. 400px).

* **Start from**

  Set to the number of seconds from video start to start playing from. Substitution variable is allowed, e.g. `&P1_START.`

* **End at**

  Set to the point of the video to stop playing (that is, number of seconds from start of video, not relative to the "start from" attribute). Substitution variable is allowed, e.g. `&P1_END.`

* **Captions Language**

  Default language that the player will use to display captions. Set the parameter's value to an [ISO 639-1 two-letter language code](http://www.loc.gov/standards/iso639-2/php/code_list.php).

  If you use this parameter and also set the Captions option on, then the player will show captions in the specified language when the player loads. If you do not also set the Captions option, then captions will not display by default, but will display in the specified language if the user opts to turn captions on.

* **Progress bar colour**

  This specifies the colour that will be used in the player's video progress bar to highlight the amount of the video that the viewer has already seen. Valid parameter values are red and white, and, by default, the player uses the colour red in the video progress bar.

  Note: Setting the colour parameter to white will disable the Modest Branding option.

* **Interface language**

  Sets the player's interface language. The parameter value is an [ISO 639-1 two-letter language code](http://www.loc.gov/standards/iso639-2/php/code_list.php) or a fully specified locale. For example, fr and fr-ca are both valid values. Other language input codes, such as IETF language tags (BCP 47) might also be handled properly.

  The interface language is used for tooltips in the player and also affects the default caption track. Note that YouTube might select a different caption track language for a particular user based on the user's individual language preferences and the availability of caption tracks.

* **Source** set to the Youtube video ID.

## Useful links:

* https://developers.google.com/youtube/player_parameters
* [apex.world](https://apex.world)