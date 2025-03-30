# Wow, AquaLink Track Related Stuff

-----

- **identifier**: string;          // Unique identifier for the track
- **isSeekable**: boolean;         // Indicates if the track can be seeked
- **author**: string;              // Author or artist of the track
- **length**: number;              // Length of the track in MS
- **isStream**: boolean;           // Indicates if the track is a live stream
- **position**: number;            // Current playback position in the track
- **title**: string;               // Title of the track
- **uri**: string;                 // URI of the track
- **sourceName**: string;          // Name of the source (e.g., platform)
- **artworkUrl**: string;           // URL of the track's thumbnail image
- **track**: string;               // A specific track's identifier
- **tracks**: Array<Track>;        // Array of related tracks
- **playlist**: {
    - **name**: string;            // Name of the playlist
    - **selectedTrack**: number;   // Index of the currently selected track in the playlist
};

-----

Misc: You can use track.title or track.info.title, you can also use track.thumbnail