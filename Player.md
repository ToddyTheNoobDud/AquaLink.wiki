<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Player Class Documentation</h1>
<p>The <code>Player</code> class is a core component of the audio player system, responsible for managing audio playback, queue handling, voice connections, and event dispatching within a Discord guild context.</p>
<h2>Overview</h2>
<p>The <code>Player</code> class extends Node.js's <code>EventEmitter</code>, providing a robust event-based system for managing audio playback within a Discord guild. It handles connections to voice channels, track queuing, playback control, and dispatches various events during the playback lifecycle.</p>
<h2>Constructor</h2>
<pre><code class="language-javascript">new Player(aqua, nodes, options = {})
</code></pre>
<h3>Parameters</h3>

Parameter | Type | Description
-- | -- | --
aqua | Object | The main Aqua client instance
nodes | Object | The audio nodes configuration
options | Object | Configuration options for the player


<h2>Methods</h2>
<h3>Connection Methods</h3>
<h4><code>connect({ guildId, voiceChannel, deaf, mute })</code></h4>
<p>Connects to a voice channel.</p>
<p><strong>Parameters:</strong></p>
<ul>
<li><code>guildId</code> (String): Guild ID</li>
<li><code>voiceChannel</code> (String): Voice channel ID</li>
<li><code>deaf</code> (Boolean, optional): Whether to join as deafened (default: true)</li>
<li><code>mute</code> (Boolean, optional): Whether to join as muted (default: false)</li>
</ul>
<p><strong>Returns:</strong> The player instance for chaining.</p>
<h4><code>disconnect()</code></h4>
<p>Disconnects from the voice channel.</p>
<p><strong>Returns:</strong> The player instance for chaining.</p>
<h4><code>setTextChannel(channel)</code></h4>
<p>Sets the text channel ID.</p>
<p><strong>Parameters:</strong></p>
<ul>
<li><code>channel</code> (String): Text channel ID</li>
</ul>
<p><strong>Returns:</strong> The player instance for chaining.</p>
<h4><code>setVoiceChannel(channel)</code></h4>
<p>Sets and connects to a voice channel.</p>
<p><strong>Parameters:</strong></p>
<ul>
<li><code>channel</code> (String): Voice channel ID</li>
</ul>
<p><strong>Returns:</strong> The player instance for chaining.</p>
<h3>Playback Control Methods</h3>
<h4><code>play()</code></h4>
<p>Plays the next track in the queue.</p>
<p><strong>Returns:</strong> Promise that resolves to the player update result.</p>
<h4><code>pause(paused)</code></h4>
<p>Toggles the pause state of the player.</p>
<p><strong>Parameters:</strong></p>
<ul>
<li><code>paused</code> (Boolean): Whether to pause or unpause</li>
</ul>
<p><strong>Returns:</strong> The player instance for chaining.</p>
<h4><code>stop()</code></h4>
<p>Stops the current track and resets position.</p>
<p><strong>Returns:</strong> The player instance for chaining.</p>
<h4><code>seek(position)</code></h4>
<p>Seeks to a position in the current track.</p>
<p><strong>Parameters:</strong></p>
<ul>
<li><code>position</code> (Number): Position in milliseconds to seek to</li>
</ul>
<p><strong>Returns:</strong> The player instance for chaining.</p>
<h4><code>setVolume(volume)</code></h4>
<p>Sets the playback volume.</p>
<p><strong>Parameters:</strong></p>
<ul>
<li><code>volume</code> (Number): Volume level (0-200)</li>
</ul>
<p><strong>Returns:</strong> The player instance for chaining.</p>
<h4><code>replay()</code></h4>
<p>Restarts the current track.</p>
<p><strong>Returns:</strong> The player instance for chaining.</p>
<h4><code>skip()</code></h4>
<p>Skips the current track and plays the next one.</p>
<p><strong>Returns:</strong> The player instance for chaining or undefined.</p>
<h3>Queue Management Methods</h3>
<h4><code>getQueue()</code></h4>
<p>Gets the current queue.</p>
<p><strong>Returns:</strong> The Queue instance.</p>
<h4><code>shuffle()</code></h4>
<p>Shuffles the tracks in the queue.</p>
<p><strong>Returns:</strong> The player instance for chaining.</p>
<h4><code>setLoop(mode)</code></h4>
<p>Sets the loop mode.</p>
<p><strong>Parameters:</strong></p>
<ul>
<li><code>mode</code> (String): Loop mode ("none", "track", or "queue")</li>
</ul>
<p><strong>Returns:</strong> The player instance for chaining.</p>
<h4><code>setAutoplay(enabled)</code></h4>
<p>Enables or disables autoplay functionality. When enabled, the player will automatically play similar tracks when the queue is empty.</p>
<p><strong>Parameters:</strong></p>
<ul>
<li><code>enabled</code> (Boolean): Whether to enable or disable autoplay</li>
</ul>
<p><strong>Returns:</strong> The player instance for chaining.</p>
<h3>Track Information Methods</h3>
<h4><code>lyrics()</code></h4>
<p>Retrieves lyrics for the current track.</p>
<p><strong>Returns:</strong> Promise that resolves to lyrics object or null.</p>
<h4><code>searchLyrics(query)</code></h4>
<p>Searches for lyrics by query.</p>
<p><strong>Parameters:</strong></p>
<ul>
<li><code>query</code> (String): Search query</li>
</ul>
<p><strong>Returns:</strong> Promise that resolves to lyrics object or null.</p>
<h3>Data Management Methods</h3>
<h4><code>set(key, value)</code></h4>
<p>Stores a value with a specified key.</p>
<p><strong>Parameters:</strong></p>
<ul>
<li><code>key</code> (Any): The key to store the value under</li>
<li><code>value</code> (Any): The value to store</li>
</ul>
<p><strong>Returns:</strong> Nothing.</p>
<h4><code>get(key)</code></h4>
<p>Retrieves a stored value by key.</p>
<p><strong>Parameters:</strong></p>
<ul>
<li><code>key</code> (Any): The key to retrieve</li>
</ul>
<p><strong>Returns:</strong> The stored value or undefined.</p>
<h4><code>clearData()</code></h4>
<p>Clears all stored data and previous tracks.</p>
<p><strong>Returns:</strong> The player instance for chaining.</p>
<h4><code>addToPreviousTrack(track)</code></h4>
<p>Adds a track to the previous tracks history.</p>
<p><strong>Parameters:</strong></p>
<ul>
<li><code>track</code> (Object): The track to add</li>
</ul>
<p><strong>Returns:</strong> Nothing.</p>
<h3>System Methods</h3>
<h4><code>updatePlayer(data)</code></h4>
<p>Sends an update to the audio node.</p>
<p><strong>Parameters:</strong></p>
<ul>
<li><code>data</code> (Object): Update data</li>
</ul>
<p><strong>Returns:</strong> Promise that resolves when the update is complete.</p>
<h4><code>destroy()</code></h4>
<p>Completely destroys the player instance, disconnecting and cleaning up resources.</p>
<p><strong>Returns:</strong> The player instance for chaining.</p>
<h4><code>_handlePlayerUpdate({ state })</code></h4>
<p>Internal method that handles player update events.</p>
<h4><code>_handleEvent(payload)</code></h4>
<p>Internal method that delegates events to their appropriate handlers.</p>
<h2>Examples</h2>
<h3>Creating a Player</h3>
<pre><code class="language-javascript">const player = client.aqua.createConnection({
  guildId: "123456789012345678",
  textChannel: "123456789012345678",
  voiceChannel: "123456789012345678",
  shouldDeleteMessage: true,
  leaveOnEnd: true
});
</code></pre>
<h3>Basic Playback Control</h3>
<pre><code class="language-javascript">// Connect to a voice channel
player.connect({
  guildId: "123456789012345678",
  voiceChannel: "123456789012345678"
});

// Add a track to the queue (assuming track object)
player.queue.add(track);

// Start playback
player.play();

// Adjust volume
player.setVolume(75);

// Pause playback
player.pause(true);

// Resume playback
player.pause(false);

// Skip to next track
player.skip();
</code></pre>
<h3>Queue Management</h3>
<pre><code class="language-javascript">// Shuffle the queue
player.shuffle();

// Track loop
player.setLoop('track');

// Queue loop
player.setLoop('queue');

// Disable loop
player.setLoop('none');

// Enable autoplay
player.setAutoplay(true);

// Disable autoplay
player.setAutoplay(false);
</code></pre></body></html><!--EndFragment-->
</body>
</html>