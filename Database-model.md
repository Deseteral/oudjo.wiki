oudjo database consists of three tables: `library`, `albums` and `artists`.

`library` table is collection of `song` objects, described as such:

| Field | Description |
|-------|-------------|
| `_id` | id of this song. |
| `title` | Title of the song. |
| `artist` | Artist of the song. |
| `artistId` | id of this song's artist in the `artists` table. |
| `album` | Album of the song |
| `albumId` | id of this song's album in the `albums` table. |
| `year` | The year in which the song was released. |
| `trackNo` | Position of track in which it appears on the album. |
| `length` | Length of the song in seconds. |
| `path` | File path relative to database directory. |

Both `albums` and `artists` tables are very similar. They have only two fields:

| Field | Description |
|-------|-------------|
| `_id` | id of this album |
| `name` | Name of this album |

| Field | Description |
|-------|-------------|
| `_id` | id of this artist. |
| `name` | Name of this artist. |
