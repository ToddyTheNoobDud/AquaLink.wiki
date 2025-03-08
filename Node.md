# Aqua Node Documentation

## Overview

In Aqua, there are two primary ways to access node information:

1. **aqua.nodes**: An array containing node configurations
2. **aqua.nodeMap**: A Map object containing instantiated Node class instances

## Node Class

The Node class establishes and maintains connections to Lavalink servers.

## Constructor Options

```js
const node = new Node(aqua, {
    name: "primary-node",       // Optional, defaults to host
    host: "localhost",          // Required
    port: 2333,                 // Optional, defaults to 2333
    password: "youshallnotpass", // Optional, defaults to "youshallnotpass"
    secure: false,              // Optional, enables WSS/HTTPS
    regions: ["us", "eu"],      // Optional, for region-specific routing
    sessionId: null             // Optional, for resuming connections
}, {
    resumeTimeout: 60,          // Optional, seconds to keep session alive
    autoResume: false,          // Optional, auto-resume disconnected sessions
    reconnectTimeout: 2000,     // Optional, base reconnect delay (ms)
    reconnectTries: 3,          // Optional, max reconnection attempts
    infiniteReconnects: false   // Optional, keep trying to reconnect indefinitely
});
```

## Properties

### Connection Properties
- **name**: Identifier for the node (defaults to host)
- **host**: Hostname or IP address of the Lavalink server
- **port**: Port number of the Lavalink server
- **password**: Password for Lavalink authentication
- **secure**: Whether to use secure WebSocket/HTTP connections
- **sessionId**: Session ID for resuming disconnected sessions
- **wsUrl**: WebSocket URL for Lavalink connections
- **connected**: Whether the node is currently connected
- **regions**: Array of region identifiers for region-specific routing

### Configuration Properties
- **resumeTimeout**: Time in seconds to keep session alive for resuming
- **autoResume**: Whether to automatically resume disconnected sessions
- **reconnectTimeout**: Base delay in milliseconds between reconnection attempts
- **reconnectTries**: Maximum number of reconnection attempts
- **infiniteReconnects**: Whether to continue reconnection attempts indefinitely

### Statistics (stats)
```js
{
    players: 0,               // Total players on this node
    playingPlayers: 0,        // Players currently playing audio
    uptime: 0,                // Node uptime in milliseconds
    memory: {
        free: 0,              // Free memory in bytes
        used: 0,              // Used memory in bytes
        allocated: 0,         // Allocated memory in bytes
        reservable: 0,        // Maximum memory in bytes
        freePercentage: 0,    // Free memory percentage
        usedPercentage: 0     // Used memory percentage
    },
    cpu: {
        cores: 0,             // Number of CPU cores
        systemLoad: 0,        // System CPU load
        lavalinkLoad: 0,      // Lavalink CPU load
        lavalinkLoadPercentage: 0 // Lavalink load percentage
    },
    frameStats: {
        sent: 0,              // Audio frames sent
        nulled: 0,            // Null audio frames
        deficit: 0            // Frame deficit
    },
    ping: 0                   // Ping to the Lavalink server in ms
}
```

### Server Info (info)
```js
{
    buildTime: 0,             // Build timestamp
    filters: [],              // Available audio filters
    git: {                    // Git information
        branch: "",
        commit: "",
        commitTime: 0
    },
    jvm: "",                  // JVM version
    lavaplayer: "",           // Lavaplayer version
    plugins: [],              // Installed plugins
    sourceManagers: [],       // Available source managers
    version: ""               // Lavalink version
}
```

## Methods

### connect()
Establishes a WebSocket connection to the Lavalink server.

```js
await node.connect();
```

### destroy(clean = false)
Disconnects from the Lavalink server and cleans up resources.

```js
// Normal destruction (destroys players on this node)
node.destroy();

// Clean destruction (doesn't affect players)
node.destroy(true);
```

### getStats()
Fetches the latest statistics from the Lavalink server.

```js
const stats = await node.getStats();
console.log(`Players: ${stats.players}, Playing: ${stats.playingPlayers}`);
```

### resumePlayers()
Attempts to resume disconnected players on this node.

```js
await node.resumePlayers();
```

## Accessing Nodes

### Using `aqua.nodes` (Raw Configuration)
```js
// Log all node hosts
aqua.nodes.forEach(node => {
    console.log(node.host);
});
```

### Using `aqua.nodeMap` (Node Class Instances)
```js
// Get a specific node by name
const myNode = aqua.nodeMap.get("us-node");

// Convert to array for array methods
const nodes = Array.from(aqua.nodeMap.values());

// Calculate total players across all nodes
const totalPlayers = nodes.reduce((sum, node) => sum + node.stats.players, 0);

// Find nodes in a specific region
const euNodes = nodes.filter(node => node.regions.includes("eu"));

// Find least used node
const leastUsedNode = nodes.sort((a, b) => a.stats.players - b.stats.players)[0];
```

## Events

Nodes emit the following events:

### nodeConnect
Emitted when a node successfully connects.
```js
aqua.on('nodeConnect', (node) => {
    console.log(`Node ${node.name} connected`);
});
```

### nodeDisconnect
Emitted when a node disconnects.
```js
aqua.on('nodeDisconnect', (node, { code, reason }) => {
    console.log(`Node ${node.name} disconnected: ${reason}`);
});
```

### nodeError
Emitted when a node encounters an error.
```js
aqua.on('nodeError', (node, error) => {
    console.error(`Node ${node.name} error:`, error);
});
```

### nodeReconnect
Emitted when a node attempts to reconnect.
```js
aqua.on('nodeReconnect', (node, info) => {
    console.log(`Node ${node.name} reconnecting, attempt: ${info.attempt}`);
});
```

### nodeDestroy
Emitted when a node is destroyed.
```js
aqua.on('nodeDestroy', (node) => {
    console.log(`Node ${node.name} destroyed`);
});
```

## Examples

### Setting Up Multiple Nodes
```js
const { Aqua } = require('aqualink');

const aqua = new Aqua(client, [
    {
        name: "us-node",
        host: "us-lavalink.example.com",
        port: 2333,
        password: "password123",
        regions: ["us"]
    },
    {
        name: "eu-node",
        host: "eu-lavalink.example.com",
        port: 2333,
        password: "password123",
        regions: ["eu"]
    }
]);

client.once('ready', () => {
    aqua.init(client.user.id);
});
```

### Node Load Balancing
```js
function getBestNode(guild) {
    // Get available nodes
    const nodes = Array.from(aqua.nodeMap.values()).filter(node => node.connected);
    if (!nodes.length) return null;
    
    // If guild has a region, try to find a region-specific node
    if (guild.region) {
        const regionNodes = nodes.filter(node => 
            node.regions.includes(guild.region.toLowerCase())
        );
        if (regionNodes.length) {
            // Return the least used node in the region
            return regionNodes.sort((a, b) => 
                (a.stats.players / a.stats.cpu.cores) - 
                (b.stats.players / b.stats.cpu.cores)
            )[0];
        }
    }
    
    // Otherwise return the least used node overall
    return nodes.sort((a, b) => 
        (a.stats.players / a.stats.cpu.cores) - 
        (b.stats.players / b.stats.cpu.cores)
    )[0];
}

// Usage
const bestNode = getBestNode(interaction.guild);
const player = aqua.createPlayer(bestNode, {
    guildId: interaction.guildId,
    voiceChannel: interaction.member.voice.channel.id
});
```

### Monitoring Node Health
```js
// Set up interval to check node health
setInterval(() => {
    const nodes = Array.from(aqua.nodeMap.values());
    
    // Log node statistics
    console.log("=== Node Status ===");
    nodes.forEach(node => {
        const { stats } = node;
        console.log(`${node.name}: ${stats.players} players, CPU: ${stats.cpu.lavalinkLoadPercentage.toFixed(1)}%, Memory: ${(stats.memory.used / 1024 / 1024).toFixed(0)}MB`);
    });
    
    // Alert on high load
    const overloadedNodes = nodes.filter(node => 
        node.stats.cpu.lavalinkLoadPercentage > 80
    );
    
    if (overloadedNodes.length) {
        console.warn(`Warning: ${overloadedNodes.length} nodes are experiencing high load!`);
    }
}, 60000);
```