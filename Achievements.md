Functions which allow you to manipulate the achievements functionality of Google Play Game Services. Make sure to create some achievements in the Google Play Console under your "Google Services" game. Record the IDs for each achievement you want to manipulate in the game. It is recommended that you store them as `const` values in your script.

# Functions
* ### showAchievementsUI()
	Displays the default Google Play Game Services' Achievement UI. This allows the player to see their current progress in regard to your game's achievements
	* **Parameters**
		* None
	* **Returns**
		* `boolean`: `true` if the Achievement UI was started successfully and `false` otherwise

* ### unlockAchievement(String achievementID)
	Unlocks a one time achievement for the currently signed in player.
	* **Parameters**
		* achievementID: The ID of the achievement you wish to unlock
	* **Returns**
		* Nothing

* ### incrementAchievement(String achievementID, int incrementBy)
	Increments an incrementable achievement. If the achievement's required value is reached then that achievement is automatically unlocked.
	* **Parameters**
		* achievementID: The ID of the achievement you wish to unlock
		* incrementBy: Value to increment the achievement by
	* **Returns**
		* Nothing

# Callbacks
Uses the second instance ID passed to `init()` through `instanceIDsStr` when initializing the module (i.e. `{id for Achievement script}`)

However, there are no callbacks defined for this functionality