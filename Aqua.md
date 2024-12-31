# The stuff related to aqua.

## Options
- **shouldDeleteMessage**: Indicates whether to delete the message after processing (true / false).
  
- **defaultSearchPlatform**: Specifies the default platform used for searching tracks.
  
- **restVersion**: Defines the version of the REST API being used.
  
- **plugins**: Lists any plugins that are integrated into the system.
  
- **send**: Function or method responsible for sending messages or data.
  
- **autoResume**: Indicates whether the player should automatically resume playback when possible. (true / false)

## Methods
- **init**: Initializes the aqua system or module.

- **createNode**: Creates a new node (server or instance) in the system.

- **destroyNode**: Destroys an existing node and releases its resources.

- **createConnection**: Establishes a new connection to a specified node or service.

- **createPlayer**: Creates a new player instance for media playback.

- **destroyPlayer**: Stops and destroys the specified player instance.

- **resolve**: Resolves or retrieves information based on a given identifier or parameters.

- **cleanupIdle**: Cleans up resources or connections that are idle or no longer in use.

- **cleanupPlayer**: Cleans up resources related to a specific player instance.

- **cleanup**: General method for cleaning up the aqua system's resources.