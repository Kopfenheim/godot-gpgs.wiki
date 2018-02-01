Functions and callbacks for implementing the real-time multiplayer using Google Play Game Services. 

***

### Important note
**Make sure that you enable real-time multiplayer** in the Play Services project for your app in the Google Play Console. The option can be found in your linked apps.

It is recommended that you also read Google's [Real-Time Multiplayer concepts](https://developers.google.com/games/services/common/concepts/realtimeMultiplayer) to get a better understanding of how real-time multiplayer is implemented by Google Play Game Services
***

# Functions
## Creating a room
* ### rtmStartQuickGame(int minAutoMatchPlayers, int maxAutoMatchPlayers, int playerRoleBitmask)
	Start a quick automatched game. No UI is shown and it is up to the game to update the UI as the players connect
	* **Parameters**
		* minAutoMatchPlayers: Minimum number of player required to start the real-time multiplayer game
		* maxAutoMatchPlayers: Maximum number of players that can be included in a real-time multiplayer game
		* playerRoleBitmask: Exclusive bitmasks for the automatching request. The logical AND of each pairing of automatching requests must equal zero for auto-match. If there are no exclusivity requirements for the game, this value should just be set to 0. You can use this to restrict only one player per role within any given match.
	* **Returns**
		* Nothing
* ### rtmShowInvitePlayerUI(int minPlayers, int maxPlayers, boolean allowAutoMatch)
	Shows the default UI provided by Google Play Game Services that allows the currently signed in player to select a friend to play the game with and invite them to a match. This UI also allows you and the player to define how many players will be invited and the remaining required players will be auto-matched. All the invited players need to have joined the match before any auto-matching will be performed. 
	* **Parameters**
		* minPlayers: Minimum number of players that the currently signed in player must select before they can start the match (not including the currently signed in player)
		* maxPlayers: Maximum number of players that can be included in a real-time multiplayer game (not including the currently signed in player)
		* allowAutoMatch: If true, the player will have the option to have any remaining player slots be automatched. If false, the auto-matching option will not be shown 
	* **Returns**
		* Nothing
* ### rtmShowWaitingRoomUI(int maxPlayersToStartGame)
	Show the default waiting room UI provided by Google Play Game Services which can be used to let the player
	* **Parameters**
		* minAutoMatchPlayers: Minimum number of player required to start the real-time multiplayer game
		* maxAutoMatchPlayers: Maximum number of players that can be included in a real-time multiplayer game
		* playerRoleBitmask: Exclusive bitmasks for the automatching request. The logical AND of each pairing of automatching requests must equal zero for auto-match. If there are no exclusivity requirements for the game, this value should just be set to 0. You can use this to restrict only one player per role within any given match.
	* **Returns**
		* Nothing
* ### rtmHideWaitingRoomUI()
	Close the waiting room UI if needed. Any results from the Waiting Room UI will be ignored
	* **Parameters**
		* None
	* **Returns**
		* Nothing

## Room and Participants Information
* ### rtmGetAllParticipantIDs()
	Gets the participant IDs of all the players connected to the room that the currently signed in player is a part of. The participant IDs are not the same as a player ID and change from match to match. But, these participant IDs are required for uniquely identifying a player within the room.
	* **Parameters**
		* None
	* **Returns**
		* `String` with the participant IDs of all players connected to the room. The IDs are separated by the `,` delimiter. To get the delimiter you can also use the module's `getDelimiter()` method.
* ### rtmGetParticipantDisplayName(String participantID)
	Get the display name of a participant connected to the room
	* **Parameters**
		* participantID: The participant ID of the participant whose display name you want to get
	* **Returns**
		* `String` with the display name of the particpant specified by the participant ID
* ### rtmRequestParticipantIcon(String participantID, boolean hiRes)
	Start the asynchronous process of downloading a participant's icon from Google Play Game Services and saving it in the app's local storage.
	* **Parameters**
		* participantID: The participant ID of the participant whose icon you want to request
		* hiRes: If it is true, then the module will try to download a high-resolution version of the participant's icon if available or a standard resolution icon if the hi-res icon is unavailable. If it is false then the module tries to download the standard resolution icon.
	* **Returns**
		* `boolean` It is `true` if an icon is available to download for the participant and the process was started successfully. It is `false` otherwise.
* ### rtmGetParticipantStatus(String participantID)
	Get an integer code value to represent a participant's current status in the room
	* **Parameters**
		* participantID: The participant ID of the participant whose status you want to know
	* **Returns**
		* `int` a code to specify the participant's status in the room. You can find the code definitions [here](https://developers.google.com/android/reference/com/google/android/gms/games/multiplayer/Participant). The code definitions are also summarized below:

				0: STATUS_NOT_INVITED_YET
				1: STATUS_INVITED
				2: STATUS_JOINED
				3: STATUS_DECLINED
				4: STATUS_LEFT
				5: STATUS_FINISHED
				6: STATUS_UNRESPONSIVE
* ### rtmIsParticipantConnected(String participantID)
	Close the waiting room UI if needed. Any results from the Waiting Room UI will be ignored
	* **Parameters**
		* participantID: The participant ID of the participant whose connection status you want to know
	* **Returns**
		* `boolean` represting whether or not the participant is connected to the room

## Invitations
* ### rtmShowInvitationInbox()
	Shows the default Invitation Inbox UI provided by Google Play Game Services. The player can decide to accept or decline an invitation using this UI and a callback will be sent to your script about the player's decision
	* **Parameters**
		* None
	* **Returns**
		* Nothing
* ### rtmJoinInvitation(String invitationID)
	If you recieve a callback that the currently signed in player has recieved an invitation to play a real-time multiplayer game, then you can use this method to join the room associated with that invitation ID.
	* **Parameters**
		* invitationID: The unique invitation ID associated with the invitation recieved by the player which is needed to let the player join the corresponding real-time multiplayer room
	* **Returns**
		* Nothing
* ### rtmCheckForInvitation()
	Checks for an invitation in the background and sends a callback if an invitation is pending. It is only recommended to use this method at the start of the app. You don't need to actively check for any new invitations while the app is runnning because the module will automatically send a callback which you can handle in your game script.

	**NOTE: During my testing this method always suggests that no invitation is available even though an invitation can be seen in the invitation UI. I have been unable to figure out how to solve it so far. So, try using this method at your own peril**
	* **Parameters**
		* None
	* **Returns**
		* Nothing

## Sending data
* ### rtmSendReliableData(String data, String participantIDs)
	Send a reliable data packet to the specified participants in the room. You will recieve a callback once the data is sent and another callback when it is confirmed to have been recieved by a participant.
	* **Parameters**
		* data: The data you want to send to the specified participants
		* participantIDs: the participant IDs of all the players you want to send the data to. The IDs in the string must be separated by the `,` delimiter. To get the delimiter you can also use the module's `getDelimiter()` method.
	* **Returns**
		* Nothing
* ### rtmSendReliableDataToAll(String data)
	Send a reliable data packet to all the participants in the room. You will recieve a callback once the data is sent and another callback when it is confirmed to have been recieved by a participant.
	* **Parameters**
		* data: The data you want to send to the specified participants
	* **Returns**
		* Nothing
* ### rtmSendUnreliableData(String data, String participantIDs)
	Send a unreliable data packet to the specified participants in the room.
	* **Parameters**
		* data: The data you want to send to the specified participants
		* participantIDs: the participant IDs of all the players you want to send the data to. The IDs in the string must be separated by the `,` delimiter. To get the delimiter you can also use the module's `getDelimiter()` method.
	* **Returns**
		* Nothing
* ### rtmSendUnreliableDataToAll(String data)
	Send a reliable data packet to all the participants in the room.
	* **Parameters**
		* data: The data you want to send to the specified participants
	* **Returns**
		* Nothing

# Callbacks
Uses the fifth instance ID passed to `init()` through `instanceIDsStr` when initializing the module (i.e. `{id for real-time multiplayer script}`)

## Room Creation
**WORK IN PROGRESS**

## Room Status Updates
**WORK IN PROGRESS**

## Invitations
**WORK IN PROGRESS**

## Waiting Room UI
**WORK IN PROGRESS**

## Data Sending and Receiving
**WORK IN PROGRESS**