# Player area of Aqualink (whoaaa)

## Properties
- **guildId**: The ID of the guild (server) where the player is active.
- **textChannel**: The text channel where the bot can send messages.
- **voiceChannel**: The voice channel where the player will connect to perform playback.
- **connection**: The current connection object to the voice server.
- **filters**: The audio filters currently applied to the playback.
- **mute**: Indicates whether the player is muted (options: true/false).
- **deaf**: Indicates whether the player is deafened (options: true/false).
- **volume**: The current volume level of the player (usually a percentage or decimal).
- **loop**: The loop mode of the player (options: 'track', 'queue', 'off').
- **queue**: The current queue of tracks that will be played.
- **position**: The current position in the currently playing track (in seconds).
- **current**: The currently playing track object.
- **previousTracks**: An array of tracks that have been played before the current track.
- **playing**: A boolean value indicating whether the player is currently playing a track.
- **paused**: A boolean value indicating whether the player is currently paused.
- **connected**: A boolean value indicating whether the player is connected to the voice channel.
- **timestamp**: The timestamp of when the current track started playing.
- **ping**: The latency of the connection to the voice server.
- **isAutoplay**: A boolean value indicating whether autoplay is enabled or disabled.
- **get**: Can be used to get the current Player.

## Methods

- **.play()**: Starts playing the specified track.
  
- **.connect()**: Connects the player to the designated voice channel.
  
- **.destroy()**: Destroys the player instance, releasing all resources and connections.
  
- **.pause( true / false)**: Pauses the currently playing track.
  
- **.seek(position)**: Seeks to a specified position in the currently playing track (in seconds).
  
- **.stop()**: Stops the currently playing track and clears the queue.
  
- **.setVolume(volume (0 - 200))**: Sets the volume level of the player.
  
- **.setLoop(mode ('none', 'track', or 'queue'))**: Sets the loop mode for the player (options: 'track', 'queue', 'off').
  
- **.setTextChannel(channel)**: Sets the text channel for the bot to send messages to.
  
- **.setVoiceChannel(channel)**: Sets the voice channel the player will connect to.
  
- **.disconnect()**: Disconnects the player from the voice channel.

- **.skip()**: Skips the current track and plays the next track in the queue.
  
- **.getQueue()**: Retrieves the current queue of tracks that are scheduled to be played after the current track.
  
- **.shuffle()**: Shuffles the current queue, randomly rearranging the order of the tracks.
  
- **.replay()**: Replays the currently playing track from the beginning. If the loop mode is 'track', it will replay the track continuously until stopped.