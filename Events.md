# Aqua Events Documentation

## Track-Related Events

### trackStart
Emitted when a track begins playback.
```js
aqua.on('trackStart', (player, track, payload) => {
  console.log(`Now playing: ${track.title}`);
});
```
**Parameters:**
- **player**: The player instance that started the track
- **track**: The track object that started playing
- **payload**: Additional data from the Lavalink node

### trackChange
Emitted when the player switches to a different track.
```js
aqua.on('trackChange', (player, newTrack, previousTrack) => {
  console.log(`Changed from ${previousTrack.title} to ${newTrack.title}`);
});
```
**Parameters:**
- **player**: The player instance
- **newTrack**: The newly playing track object
- **previousTrack**: The previously playing track object

### trackEnd
Emitted when a track finishes playing.
```js
aqua.on('trackEnd', (player, track, payload) => {
  console.log(`Finished playing: ${track.title}`);
});
```
**Parameters:**
- **player**: The player instance
- **track**: The track that finished playing
- **payload**: Contains data such as reason (FINISHED, REPLACED, etc.)

### trackError
Emitted when a track encounters a playback error.
```js
aqua.on('trackError', (player, track, error) => {
  console.error(`Error playing ${track.title}: ${error}`);
});
```
**Parameters:**
- **player**: The player instance
- **track**: The track that experienced an error
- **error**: Error details from Lavalink

### trackStuck
Emitted when a track becomes unresponsive during playback.
```js
aqua.on('trackStuck', (player, track) => {
  console.warn(`Track ${track.title} is stuck, attempting recovery...`);
});
```
**Parameters:**
- **player**: The player instance
- **track**: The stuck track

## Connection Events

### socketClosed
Emitted when the WebSocket connection to Discord voice closes.
```js
aqua.on('socketClosed', (player, reason) => {
  console.log(`Voice connection closed: ${reason}`);
});
```
**Parameters:**
- **player**: The player instance
- **reason**: Reason for the socket closure (provided by Discord)

## Player Events

### playerLeave
Emitted when a player leaves a voice channel.
```js
aqua.on('playerLeave', (player, sessionId) => {
  console.log(`Player left voice channel in guild ${player.guildId}`);
});
```
**Parameters:**
- **player**: The player instance
- **sessionId**: The voice session ID

### playerDestroy
Emitted when a player instance is destroyed.
```js
aqua.on('playerDestroy', (player, reason) => {
  console.log(`Player in guild ${player.guildId} was destroyed: ${reason}`);
});
```
**Parameters:**
- **player**: The player instance being destroyed
- **reason**: Reason for destruction (if provided)

### playerMove
Emitted when a user moves the bot between voice channels.
```js
aqua.on('playerMove', (player, previousPosition, newPosition) => {
  console.log(`Moved from channel ${previousPosition} to ${newPosition}`);
});
```
**Parameters:**
- **player**: The player instance
- **previousPosition**: Previous voice channel ID
- **newPosition**: New voice channel ID

## Node Events

### nodeError
Emitted when a Lavalink node encounters an error.
```js
aqua.on('nodeError', (node, error) => {
  console.error(`Node ${node.options.name || node.options.host} error: ${error}`);
});
```
**Parameters:**
- **node**: The node instance
- **error**: Error details

### nodeConnect
Emitted when a Lavalink node successfully connects.
```js
aqua.on('nodeConnect', (node) => {
  console.log(`Node ${node.options.name || node.options.host} connected`);
});
```
**Parameters:**
- **node**: The connected node instance

### nodeDisconnect
Emitted when a Lavalink node disconnects.
```js
aqua.on('nodeDisconnect', (node, reason) => {
  console.log(`Node ${node.options.name || node.options.host} disconnected: ${reason}`);
});
```
**Parameters:**
- **node**: The disconnected node instance
- **reason**: Reason for disconnection

### nodeReconnect
Emitted when a Lavalink node attempts to reconnect.
```js
aqua.on('nodeReconnect', (node) => {
  console.log(`Node ${node.options.name || node.options.host} is reconnecting...`);
});
```
**Parameters:**
- **node**: The node instance attempting to reconnect

### nodeDestroy
Emitted when a Lavalink node is destroyed.
```js
aqua.on('nodeDestroy', (node, reason) => {
  console.log(`Node ${node.options.name || node.options.host} was destroyed: ${reason}`);
});
```
**Parameters:**
- **node**: The node instance being destroyed
- **reason**: Reason for destruction (if provided)

## Debug Events

### debug
Emitted for debugging purposes with detailed information.
```js
aqua.on('debug', (message) => {
  console.debug(`[Aqua Debug] ${message}`);
});
```
**Parameters:**
- **message**: Debug information

## Usage Example

```js
const player = aqua.createConnection({
  guildId: interaction.guildId,
  voiceChannel: interaction.member.voice.channel.id
});

// Track events
aqua.on('trackStart', (player, track) => {
  interaction.channel.send(`🎵 Now playing: **${track.title}**`);
});

aqua.on('trackEnd', (player, track) => {
  if (player.queue.size === 0) {
    interaction.channel.send('Queue ended, leaving voice channel');
  }
});

aqua.on('trackError', (player, track, error) => {
  interaction.channel.send(`❌ Error playing **${track.title}**: ${error}`);
  player.skip(); // Skip the problematic track
});

// Node events
aqua.on('nodeConnect', (node) => {
  console.log(`Connected to Lavalink node: ${node.options.name || node.options.host}`);
});

aqua.on('nodeError', (node, error) => {
  console.error(`Lavalink node error: ${error}`);
});
```