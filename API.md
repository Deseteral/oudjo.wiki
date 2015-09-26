# REST API

| HTTP method | Endpoint | Description |
|-------------|----------|-------------|
| `GET` | `/api/settings` | Returns JSON with app settings. See [example](https://github.com/Deseteral/oudjo/wiki/API#settings). |
| `GET` | `/api/library` | Returns a collection of all songs in the library, sorted alphabetically. See [example](https://github.com/Deseteral/oudjo/wiki/API#collection-of-songs). |
| `GET` | `/api/library/:id/art` | Returns an image with album art for a song that's specified by the `id` parameter. |
| `GET` | `/api/library/shuffle-all` | Clears the queue and adds every song in the library in random order. |
| `GET` | `/api/player/play` | Starts or resumes the player. |
| `GET` | `/api/player/previous` | Plays previous song. |
| `GET` | `/api/player/next` | Plays next song. |
| `GET` | `/api/player/mute` | Toggles player volume. |
| `GET` | `/api/player/stop` | Stops the player. |
| `GET` | `/api/player/repeat` | Toggles player repeat function. |
| `GET` | `/api/player/status` | Returns player status. See [example](https://github.com/Deseteral/oudjo/wiki/API#player-status). |
| `GET` | `/api/player/queue` | Returns collection of songs that are currently in player queue. See [example](https://github.com/Deseteral/oudjo/wiki/API#collection-of-songs). |
| `POST` | `/api/player/volume` | Sets new volume, send in request body. e.g. `volume=55` sets the volume to 55%. |

# socket.io API

## Server API
Send this events to the server.

| Event | Action | Description |
|-------|--------|-------------|
| `core` | `get-settings` | Requests settings to be sent to the client. See [example](https://github.com/Deseteral/oudjo/wiki/API#settings). |
| `library` | `shuffle-all` | Clears the queue and adds every songs in the library in random order. |
| `library` | `get-database` | Request collection of songs that are in library |
| `player` | `play` | Starts or resumes the player. |
| `player` | `previous` | Plays previous song. |
| `player` | `next` | Plays next song. |
| `player` | `mute` | Toggles player volume. |
| `player` | `stop` | Stops the player. |
| `player` | `repeat` | Toggles player repeat function. |
| `player` | `volume-change` | Sets players volume where `details.volume` is integer between 0 and 100 (percentage). |
| `player` | `get-status` | Sends player status to the client. See [example](https://github.com/Deseteral/oudjo/wiki/API#player-status). |
| `player` | `get-queue` | Sends collection of songs in player queue. See [example](https://github.com/Deseteral/oudjo/wiki/API#collection-of-songs). |

## Client API
Listen to this events.

| Event | Action | Description |
|-------|--------|-------------|
| `core` | `get-settings` | Delivers current app settings in `details.settings`. See [example](https://github.com/Deseteral/oudjo/wiki/API#settings). |
| `player` | `get-status` | Sends player status in `details.status` object. See [example](https://github.com/Deseteral/oudjo/wiki/API#player-status). |
| `player` | `get-queue` | Sends collection of songs in player queue. See [example](https://github.com/Deseteral/oudjo/wiki/API#collection-of-songs). |
| `library` | `scanning-progress` | Sends information about library scanning progress. See [example](https://github.com/Deseteral/oudjo/wiki/API#scanning-progress). |
| `library` | `get-database` | Returns a collection of all songs in the library, sorted alphabetically. See [example](https://github.com/Deseteral/oudjo/wiki/API#collection-of-songs). |

# API examples

## Collection of songs
```json
[
  {
    "title": "1009",
    "artistId": "yn45onRLG6h6Pxom",
    "artist": "Bonobo",
    "albumId": "BcUlAd7f6IN2rp8t",
    "album": "Black Sands",
    "year": "2010",
    "trackNo": 7,
    "length": 271,
    "path": "/Bonobo - Black Sands (2010)/07 - 1009.mp3",
    "_id":"YPJzwIeMd3IPYvOI"
  },
  {
    "title": "Addicted to a Memory",
    "artistId": "7DSGwVgfjUTzAXgi",
    "artist": "Zedd feat. Bahari",
    "albumId": "R5DmdRSxxexaJEhH",
    "album": "True Colors",
    "year": "2015",
    "trackNo": 1,
    "length": 303,
    "path": "/Zedd - True Colors (2015)/Zedd feat. Bahari - Addicted to a Memory.mp3",
    "_id": "to0fQwkat23D6xDx"},
  {
    "title": "All In Forms",
    "artistId": "yn45onRLG6h6Pxom",
    "artist": "Bonobo",
    "albumId": "BcUlAd7f6IN2rp8t",
    "album": "Black Sands",
    "year": "2010",
    "trackNo": 8,
    "length": 292,
    "path": "/Bonobo - Black Sands (2010)/08 - All In Forms.mp3",
    "_id": "xNVGHx2wKJW6RNZf"
  }
]
```

## Player status
If there's no song loaded, `song` will be `undefined`.
```json
{
  "song": {
    "title": "Prelude",
    "artistId": "yn45onRLG6h6Pxom",
    "artist": "Bonobo",
    "albumId": "BcUlAd7f6IN2rp8t",
    "album": "Black Sands",
    "year": "2010",
    "trackNo": 1,
    "length": 78,
    "path": "/Bonobo - Black Sands (2010)/01 - Prelude.mp3",
    "_id": "ssg8hbUQ57uL7MpW"
  },
  "isMuted": false,
  "isPaused": false,
  "repeat": false,
  "playbackProgress": "0.47"
}
```

## Scanning progress
```json
{
  "isScanning": true,
  "filesToScan": 265,
  "currentFile": 184,
  "progress": 69
}
```

## Settings
```json
{
  "window-width": 1280,
  "window-height": 854,
  "port": 5470,
  "database-path": "/home/username/Music"
}
```
