To create an object from which the various functions of the module can be called:
* Godot versions lower than 3.0		
		
		if Engine.has_singleton("GodotPlayGameServices"):
			gpgs = Engine.get_singleton("GodotPlayGameServices")
			gpgs.init(get_instance_id(), true)
		
		
* Godot 3.0 or above

		if(Globals.has_singleton("GodotPlayGameServices")):
			gpgs = Globals.get_singleton("GodotPlayGameServices")
			gpgs.init(get_instance_ID(), true)


## Instance IDs and Callbacks
The first entry of the `gpgs.init()` function takes in the instance ID of the script. In Godot, every .gd file has a unique instance ID. We need to pass in the intance id of a script to the module so that the module can call the callback functions.

"Callback" functions are just normal functions with specific names and inputs which get called by the module. By using the Instance ID passed in using `init()`, the module can try to call that specifically named "callback" fuction in the script associated with the instance ID and pass in data which can then be used in the script.

In this way, you can call a function in the module which might internally start an asynchronous task and send the result of that asynchronous task back to the script after some time by calling a specifically name "callback" function.

The module defines what the name and inputs of the a "callback" functions must be. The user can simply create that "callback" function in their script just like any other function in GDScript and use the data passed into the function as inputs. Essentially, the instance ID tells the module where you have defined your "callback" functions.

For example: you might have a "callback" function named "_on_play_game_services_sign_in_success" which passes in `(int signInType, String playerID)`. All that needs to be done in the script (whose instance ID was passed in to the `init()` function) is:

	func _on_play_game_services_sign_in_success(signInType, playerID):
		# use the data
		pass

## Passing in instance IDs to init()
In the code snippets shown above, the instance ID of just a single script is passed into the `gpgs.init()` function. This means that if you need to use the Real-Time Multiplayer aspects of the module (which has over 20 different callbacks), then your script could become very cluttered and messy. To solve this, you can pass in the instance IDs of various different scripts to the `init()` function.

The initance IDs for the scripts you want to use must be cancatenated as one single string and must be separated by a `,`. The instance IDs must be ordered as follows inside the string:

	{id for player sign in and info script},{id for Achievement script},{id for Leaderboards script},{id for Saved Games script},{id for real-time multiplayer script}

For example: The string could look something like `944,948,952,957,962` or `944,944,944,944,962` (if you want to use a different script for the real-time multiplayer callbacks but the same script for all other callbacks)

In Godot 3.0, you could use the following code to generate the string:

	func createInstanceIDs():
		var delimiter = gpgs.getDelimiter()
		var a = String($PlayerSetup.get_instance_id())
		var b = String($Achievements.get_instance_id())
		var c = String($Leaderboards.get_instance_id())
		var d = String($SavedGames.get_instance_id())
		var e = String($RealTimeMultiplayer.get_instance_id())
		var instanceIDs = a + delimiter + b + delimiter + c + delimiter + d + delimiter + e
		print(instanceIDs)
		return instanceIDs
 
You might also decide to put all you callback functions in a single script, in which case just use `gpgs.init($nodeWithCallbacks.get_instance_id(), true)`.