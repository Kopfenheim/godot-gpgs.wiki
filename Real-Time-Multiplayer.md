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
**WORK IN PROGRESS**

## Invitations
**WORK IN PROGRESS**

## Sending data
**WORK IN PROGRESS**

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