## Overview
The sample project demonstrates the capability of the Evennia Plugin for Unreal. Use the following steps to install the plugin for your own project.

## Install the Evennia Plugin for Unreal
Purchase the plugin from the Unreal marketplace and install it to you existing Unreal 4.22 game engine. Enable the plugin in your own project. Take note that the plugin is designed for multiplayer games that use a standalone server. 

## Migrate Evennia Sample Project elements
Migrate the Evennia folder in the sample project to your own project. You could consider to edit and use the various batch files in the root directory of the sample project to start the Evennia server and the Unreal server and clients.

## Implementing the Evennia components for your project. 
The following components should be implemented for your project. The GameMode needs to be set to EvenniaGameMode. This will set the following default classes for the game. Refer to the Architecture page to understand how the various classes interact. 

<img src="https://raw.githubusercontent.com/wiki/castlelorestudios/EvenniaPluginSampleProject/images/EvenniaComponents.png" 
alt="IMAGE ALT TEXT HERE" border="10" /></a>

### EvenniaGameMode
The Evennia GameMode class sets the name values of the various classes and sets the PlayerState object values in the controller.  


<img src="https://raw.githubusercontent.com/wiki/castlelorestudios/EvenniaPluginSampleProject/images/GameModeSettings.png" 
alt="IMAGE ALT TEXT HERE" border="10" /></a>


### EvenniaController
The EvenniaController provides the necessary communication between the clients and the server. When clients send information to Evennia it has to pass through the EvenniaController, which will send it to the EvenniaActorComponent that is attached to the GameState

### GameState 
The GameState class serves an important role in implementing the EvenniaActorComponent and to interface with the various clients' PlayerState classes. 

### EvenniaActorComponent
The Evennia Actor component is the heart of the communications between the Evennia Server and Unreal Engine. It has the function of sending messages to Evennia on behalf of each player, to retrieve and parse messages from Evennia and to keep the network connections of each player with Evennia alive. To configure the actor component to be able to access the Evennia server, provide the IP address where the Evennia server is running, and the port number that the Portal plugin is listening on. The variables on the actor component where these values can be set are called "IP" and "Port." The default values for these variables are, '127.0.0.1' for the IP address and 8082 for the portal plugin. 

### EvenniaRoomComponent
The Evennia Room component can be used to attach to any room or location that you want to use to trigger a message to Evennia. To configure the room component, adjust the "room" and "command" variables. The "room" variable is the value that the location is known as to the Evennia server, and the "command" is the exit name that will be sent to Evennia when a player triggers the collision on the room actor. 

### EvenniaPlayerState
The Player State class serves as the location where all the player-related variables are stored. This would be the place to add any variables that you wish to keep for the duration of gameplay. 

### EvenniaThirdPersonCharacter
The Evennia ThirdPersonCharacter contains some blueprint logic to enable the regular gameplay. If you are using your own character make sure to copy the blueprint logic of the EvenniaThirdPersonCharacter to your own character. 