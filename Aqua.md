# Aqua Documentation

## Overview
Aqua is a Node.js event-based audio player client for Discord that connects to Lavalink nodes to provide music playback functionality.

## Options
- **shouldDeleteMessage**: Whether to delete messages after processing (default: `false`)
- **defaultSearchPlatform**: Default platform for track searches (default: `'ytsearch'`)
- **leaveOnEnd**: Whether to leave voice channel when playback ends (default: `true`)
- **restVersion**: Version of REST API to use (default: `'v4'`)
- **plugins**: Array of plugins to load (default: `[]`)
- **send**: Function for sending data, can be customized (defaults to internal method)
- **autoResume**: Whether to automatically resume disconnected sessions (default: `false`)
- **infiniteReconnects**: Whether to infinitely attempt reconnections (default: `false`)

## Core Properties
- **client**: The Discord client instance
- **nodes**: Array of Lavalink node configurations
- **nodeMap**: Map of instantiated Node objects
- **players**: Map of active Player instances
- **clientId**: Discord client ID
- **version**: Current Aqua package version

## Supported Sources
```js
 *     - "youtube music": "ytmsearch"
 *     - "youtube": "ytsearch"
 *     - "spotify": "spsearch"
 *     - "jiosaavn": "jssearch"
 *     - "soundcloud": "scsearch"
 *     - "deezer": "dzsearch"
 *     - "tidal": "tdsearch"
 *     - "applemusic": "amsearch"
 *     - "bandcamp": "bcsearch"
```

## Methods

### Initialization & Setup
- **constructor(client, nodes, options)**: Creates a new Aqua instance
  ```js
  const aqua = new Aqua(discordClient, [
    { host: "localhost", port: 2333, password: "youshallnotpass" }
  ], { defaultSearchPlatform: "ytsearch" });
  ```

- **init(clientId)**: Initializes Aqua and connects to configured nodes
  ```js
  aqua.init("123456789012345678");
  ```

### Node Management
- **createNode(options)**: Creates and connects to a new node
  ```js
  aqua.createNode({
    name: "us-node",
    host: "lavalink-us.example.com",
    port: 2333,
    password: "password123"
  });
  ```

- **destroyNode(identifier)**: Disconnects and removes a node
  ```js
  aqua.destroyNode("us-node");
  ```

- **leastUsedNodes**: Getter that returns available nodes sorted by load

### Player Management
- **createConnection(options)**: Creates a player and connects to a voice channel
  ```js
  const player = aqua.createConnection({
    guildId: "guild123",
    voiceChannel: "voice456",
    textChannel: "text789"
  });
  ```

- **createPlayer(node, options)**: Creates a player instance on a specific node
  ```js
  const player = aqua.createPlayer(aqua.nodeMap.get("us-node"), {
    guildId: "guild123",
    voiceChannel: "voice456"
  });
  ```

- **destroyPlayer(guildId)**: Destroys a player and cleans up resources
  ```js
  await aqua.destroyPlayer("guild123");
  ```

- **get(guildId)**: Gets an existing player by guild ID
  ```js
  const player = aqua.get("guild123");
  ```

- **search(query, requester, source = this.defaultSearchPlatform)** Simple search system
  ```js
      const result = await client.aqua.search(focused, interaction.user);
      console.log(result) // Will return as result (on resolve would be result.tracks)
  ```

### Track Resolution
- **resolve({ query, source, requester, nodes })**: Searches for tracks or resolves URLs
  ```js
  // Search YouTube
  const results = await aqua.resolve({
    query: "never gonna give you up",
    source: "ytsearch",
    requester: interaction.user
  });
  
  // Direct URL
  const track = await aqua.resolve({
    query: "https://www.youtube.com/watch?v=dQw4w9WgXcQ",
    requester: interaction.user
  });
  ```

### Voice State Management
- **updateVoiceState({ d, t })**: Handles Discord voice state updates (internal)

## Events
Aqua extends EventEmitter and provides these events:

- **nodeCreate**: Emitted when a node connects successfully
- **nodeDestroy**: Emitted when a node is destroyed
- **playerCreate**: Emitted when a player is created
- **playerDestroy**: Emitted when a player is destroyed
- **trackStart**: Emitted when an track start.
- **queueEnd**: Emitted when an track end / queue ends.
- **trackError** Emitted when an track gets an error
- **trackStuck** Emitted when an track gets stuck
- **socketClosed** Emitted when an player socket closes.

## Examples

### Basic Setup
```js
const { Client, GatewayIntentBits } = require('discord.js');
const { Aqua } = require('aqualink');

const client = new Client({
  intents: [
    GatewayIntentBits.Guilds,
    GatewayIntentBits.GuildVoiceStates
  ]
});

const aqua = new Aqua(client, [
  {
    name: "main-node",
    host: "localhost",
    port: 2333,
    password: "youshallnotpass"
  }
]);

client.once('ready', () => {
  aqua.init(client.user.id);
  console.log('Aqua initialized!');
});

// Handle voice state updates from Discord
client.on('raw', (packet) => {
  if (packet.t === 'VOICE_SERVER_UPDATE' || packet.t === 'VOICE_STATE_UPDATE') {
    aqua.updateVoiceState(packet);
  }
});

client.login('your-token-here');
```

### Playing Music
```js
// Command handler example
async function playCommand(interaction) {
  const query = interaction.options.getString('song');
  const voiceChannel = interaction.member.voice.channel;
  
  if (!voiceChannel) {
    return interaction.reply('You need to be in a voice channel!');
  }
  
  try {
    // Get or create a player
    let player;
    try {
      player = aqua.get(interaction.guildId);
    } catch {
      player = aqua.createConnection({
        guildId: interaction.guildId,
        voiceChannel: voiceChannel.id,
        textChannel: interaction.channelId
      });
    }
    
    // Search for the track
    const result = await aqua.resolve({
      query,
      requester: interaction.user
    });
    
    if (result.loadType === 'error' || !result.tracks.length) {
      return interaction.reply('No results found!');
    }
    
    // Play the track
    player.queue.add(result.tracks[0]);
    
    if (!player.playing) {
      player.play();
    }
    
    return interaction.reply(`Added to queue: ${result.tracks[0].title}`);
  } catch (error) {
    console.error(error);
    return interaction.reply('An error occurred!');
  }
}
```

## Connection & Load Balancing

Aqua automatically handles:
- Finding the least used node for optimal load distribution
- Region-specific node selection when specified
- Reconnection attempts based on configuration
- Voice state synchronization with Discord

For advanced use cases, refer to the detailed API documentation and explore the Events system for creating responsive music bots.