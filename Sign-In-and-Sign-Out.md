Functions and callbacks for signing in the player or signing them out

# Functions
* ### signInInteractive()
	Sign in to Google Play Game Services by displaying the full sign in UI
	* **Parameters**
		* None
	* **Returns**
		* Nothing
* ### signInSilent()
	Sign in to Google Play Game Services silently without showing the UI. This might fail if the player is signing in for the first time, or after a long time, or if some new permissions are required. A callback will called if this fails and you can call `signInInteractive()` to sign the player in properly.
	* **Parameters**
		* None
	* **Returns**
		* Nothing
* ### signOut()
	Sign the currently signed in player out of your game
	* **Parameters**
		* None
	* **Returns**
		* Nothing

# Callbacks
Uses the first instance ID passed to `init()` through `instanceIDsStr` when initializing the module (i.e. `{id for player sign in and info script}`)
* ### _on_play_game_services_sign_in_success(signInType, playerID)
	Called when the player signs in successfully
	* `int` signInType : Tells you if the sign in was achieved silently or interactively

				0: Silent sign in
				1: Interactive sign in
	* `String` playerID : A unique google ID for the currently signed in player. This ID remains consistent across all sessions
* ### _on_play_game_services_player_info_failure(signInType)
	Called when the player signs in successfully but the player's information can not be obtained
	* `int` signInType: Tells you if the sign in was achieved silently or interactively

				0: Silent sign in
				1: Interactive sign in

* ### _on_play_game_services_sign_in_failure(signInType)
	Called when the sign in process fails. If the `signInType` is 0, then you can try using `signInInteractive()`
	* `int` signInType: Tells you if the sign in was achieved silently or interactively

				0: Silent sign in
				1: Interactive sign in

* ### _on_play_game_services_sign_out(success)
	Called after the the module tries to sign out the player
	* `boolean` success: It is `true` if the perviously signed in player was signed out successully and is `false` if sign out was unsuccessful