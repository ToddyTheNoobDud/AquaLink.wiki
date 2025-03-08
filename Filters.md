## Filters
The following audio filters are available for use:

- **volume**: Controls the volume level (default is 1).
- **equalizer**: Adjusts specific frequency bands.
- **karaoke**: Applies karaoke effects (e.g. removing vocals).
- **timescale**: Changes the speed and pitch of playback.
- **tremolo**: Applies a tremolo effect.
- **vibrato**: Applies a vibrato effect.
- **rotation**: Adjusts the stereo rotation of the audio.
- **distortion**: Adds distortion effects to the audio.
- **channelMix**: Mixes audio channels (left/right).
- **lowPass**: Applies a low-pass filter to the audio.
- **bassboost**: Enhances bass frequencies.
- **slowmode**: Slows down the playback speed.
- **nightcore**: Increases the playback speed and pitch.
- **vaporwave**: Applies vaporwave-style effects.
- **8d**: Creates an 8D audio effect.

## Usage
```js
// Equalizer
player.filters.setEqualizer([
  { band: 0, gain: 0.5 },
  { band: 1, gain: 0.25 }
  // ...more bands as needed
]);

// Bassboost (value between 0-5)
player.filters.setBassboost(true, { value: 3 });

// Nightcore effect
player.filters.setNightcore(true);

// Vaporwave effect
player.filters.setVaporwave(true);

// 8D audio effect
player.filters.set8D(true);

// Slowmode effect
player.filters.setSlowmode(true);

// Turn off a specific filter
player.filters.setNightcore(false);

// Clear all filters
player.filters.clearFilters();
```