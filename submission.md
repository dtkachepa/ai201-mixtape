# AI 201 Week 5 Show Project: Mixtape Debugging

## Milestone 1: Codebase Orientation

### App overview

Mixtape is a Flask and SQLAlchemy social music API. Users can share and search for songs, rate songs, record listens and maintain listening streaks, create collaborative playlists, see friends' listening activity, and receive notifications. The application returns JSON.

### Main files and responsibilities

- `app.py`: Defines the shared SQLAlchemy object and the `create_app()` Flask application factory. It applies configuration, initializes the database, registers the four blueprints, and creates database tables.
- `main.py`: A minimal uv-generated placeholder that prints a greeting. It is not part of the Flask application startup path; the app is started through `app:create_app`.
- `models.py`: Defines the database entities, relationships, association tables, UUID generation, and JSON serialization helpers.
- `seed_data.py`: Recreates the local database and inserts users, friendships, tags, songs, listening events, playlists, playlist entries, and a sample notification.
- `routes/songs.py`: JSON endpoints for song search, song details, ratings, and listening events.
- `routes/playlists.py`: JSON endpoints for playlist creation, metadata, song retrieval, and adding songs.
- `routes/users.py`: JSON endpoints for user details, streaks, notifications, and marking notifications read.
- `routes/feed.py`: JSON endpoints for friends-listening-now and general friend activity.
- `services/streak_service.py`: Records listening events and calculates listening streaks.
- `services/feed_service.py`: Queries friend listening events for the listening-now and activity feeds.
- `services/search_service.py`: Finds songs by title or artist and retrieves song details.
- `services/notification_service.py`: Handles ratings, playlist additions, and notification creation/retrieval.
- `services/playlist_service.py`: Creates playlists and retrieves playlist metadata and ordered songs.
- `tests/`: Contains focused service tests for streak, search, and playlist behavior. There are no existing feed or notification test files.

### Data model summary

- `User`: Identity, streak state, last-listened timestamp, and relationships to songs, ratings, events, notifications, playlists, and friends.
- `Song`: Shared music metadata, its sharing user, ratings, listens, and tags.
- `Tag`: Unique song labels connected to songs through the `song_tags` many-to-many table.
- `ListeningEvent`: A user's timestamped listen to a song.
- `Rating`: A 1-5 score with a uniqueness constraint for each user/song pair.
- `Playlist`: Playlist metadata and songs connected through `playlist_entries`, which also stores position, adding user, and timestamp.
- `Notification`: A typed, timestamped, readable/unread message for a user.
- `friendships`: A self-referential user association table. Seed data inserts both directions for each friendship.

### Route/service/template pattern

`app.create_app()` registers blueprints under `/songs`, `/playlists`, `/users`, and `/feed`. A route validates HTTP input, calls a service function, and serializes its result with Flask's `jsonify()`. Services contain database queries and business rules using models from `models.py`. Model `to_dict()` methods provide JSON-ready records. There is no template layer in this repository, so browser requests display JSON or Flask's default error pages rather than rendered HTML.

No route is registered for `/`. Registered GET routes include:

- `/songs/search?q=Midnight`
- `/songs/<song_id>`
- `/playlists/<playlist_id>`
- `/playlists/<playlist_id>/songs`
- `/users/<user_id>`
- `/users/<user_id>/streak`
- `/users/<user_id>/notifications`
- `/feed/<user_id>/listening-now`
- `/feed/<user_id>/activity`

### Example data flow

A song search begins with `GET /songs/search?q=Midnight`. Flask dispatches it to `search()` in `routes/songs.py`. That route validates the `q` query parameter and calls `search_songs()` in `services/search_service.py`. The service queries the `Song` model and `song_tags` association table from `models.py`, then calls `Song.to_dict()` for each result. Finally, `search()` returns a JSON object containing `results` and `count`.

### README notes about the five bugs

1. **Listening streak keeps resetting**: The affected file is `services/streak_service.py`. The related route is `routes/songs.py` for recording a listen and `routes/users.py` for reading the streak; expectations are covered by `tests/test_streaks.py`.
2. **Friends Listening Now shows people from yesterday**: The affected file is `services/feed_service.py`. The related endpoint is in `routes/feed.py`; there is no existing dedicated feed test file.
3. **The same song appears twice in search**: The affected file is `services/search_service.py`. The related endpoint is in `routes/songs.py`, seed data deliberately includes multi-tag songs, and expectations are covered by `tests/test_search.py`.
4. **Playlist-add notification works but rating notification is missing**: The affected file is `services/notification_service.py`. Rating and playlist-add requests enter through `routes/songs.py` and `routes/playlists.py`; notification retrieval is in `routes/users.py`. There is no existing dedicated notification test file.
5. **The last song in a playlist never appears**: The affected file is `services/playlist_service.py`. The related endpoint is in `routes/playlists.py`, and expectations are covered by `tests/test_playlists.py`.

The bugs live in the service layer.

## Milestone 2

### Bug #1: My listening streak keeps resetting

**How I reproduced it:**  
I reproduced the bug by directly calling the streak update function with a controlled Saturday-to-Sunday listening scenario.

The route for checking a user’s streak is:

```text
GET /users/<user_id>/streak

The route function is:

routes/users.py → streak()

The service function involved is:

services/streak_service.py → get_streak()
```
The streak update logic is handled by:

services/streak_service.py → update_listening_streak()

I created a temporary user object with:

listening_streak = 3
last_listened_at = Saturday, 2024-06-15

Then I called update_listening_streak() with a current listen time of:
Sunday, 2024-06-16

Expected behavior:
If a user listened on Saturday and then listened again on Sunday, the streak should continue. The streak should increase from 3 to 4.

Actual behavior:
The streak reset to 1.

State/conditions required:
The previous listening event must be exactly one day before the current listening event, and the current listening day must be Sunday.

Initial files/functions involved:

routes/users.py → streak()
services/streak_service.py → get_streak()
services/streak_service.py → update_listening_streak()
services/streak_service.py → record_listening_event()
models.py → User

Reproduction output:

Previous streak: 3
Last listened: 2024-06-15 Saturday
Current listen: 2024-06-16 Sunday
Expected streak: 4
Actual streak: 1

### Bug #2: Friends Listening Now shows stale listeners

**How I reproduced it:**  
1. Reset the database with:

   ```powershell
   uv run python seed_data.py

2. Started the app with:

uv run flask --app app:create_app run

3. Queried the seeded users and confirmed:

Kenji UUID: e0d765b4-a1aa-49d5-a5e5-ebbe44c5b5d1
Nova UUID: b93d9973-d228-4698-9c80-8d393abc26f9

4. Confirmed Nova had a listening event for Midnight Drive at:

2026-07-07 18:17:17.275893

5. Called Kenji’s listening-now endpoint:

Invoke-RestMethod "http://127.0.0.1:5000/feed/e0d765b4-a1aa-49d5-a5e5-ebbe44c5b5d1/listening-now" | ConvertTo-Json -Depth 10

6. The response included Nova listening to Midnight Drive.
Whereas the Expected behavior is for the endpoint to only include friends whose latest listening event is within the intended “Listening Now” window. The current app uses a RECENT_THRESHOLD of 24 hours in services/feed_service.py, so stale listening events are included in “Friends Listening Now.” The expected behavior appears to be a much shorter recent window, likely 30 minutes based on the seed data comments/setup. Based on this, Nova’s older listening event should not appear.

### Bug #4: Rating a friend’s song does not create a notification

**How I reproduced it:**  
1. Reset the database and restarted the app.

2. Looked up the seeded IDs for:

Recipient / song owner: nova
Acting friend / rater: darius
Song: Midnight Drive
Playlist: Late Night Vibes

The IDs used in this reproduction were:

{
  "nova_user_id": "e776fe1f-ea6f-4880-8810-f735f7ba1f74",
  "darius_user_id": "49fd7568-cc77-4831-bc8f-753b35d0b643",
  "song_id": "a545a4c1-4a6b-4939-a3ba-7e1046587638",
  "playlist_id": "ce90c964-41b0-4a4c-af2c-a9ba00055063"
}

Added Nova’s song, Midnight Drive, to the playlist Late Night Vibes as Darius:

$addBody = @{
    song_id = "a545a4c1-4a6b-4939-a3ba-7e1046587638"
    added_by = "49fd7568-cc77-4831-bc8f-753b35d0b643"
} | ConvertTo-Json

Invoke-RestMethod `
    -Method Post `
    -Uri "http://127.0.0.1:5000/playlists/ce90c964-41b0-4a4c-af2c-a9ba00055063/songs" `
    -ContentType "application/json" `
    -Body $addBody |
    ConvertTo-Json -Depth 10
Checked Nova’s notifications and confirmed the playlist-add notification was created.

Rated the same song, Midnight Drive, as Darius:

$ratingBody = @{
    user_id = "49fd7568-cc77-4831-bc8f-753b35d0b643"
    score = 5
} | ConvertTo-Json

Invoke-RestMethod `
    -Method Post `
    -Uri "http://127.0.0.1:5000/songs/a545a4c1-4a6b-4939-a3ba-7e1046587638/rate" `
    -ContentType "application/json" `
    -Body $ratingBody |
    ConvertTo-Json -Depth 10

Checked Nova’s notifications again for a rating notification:

$afterRating = Invoke-RestMethod `
    "http://127.0.0.1:5000/users/e776fe1f-ea6f-4880-8810-f735f7ba1f74/notifications"

$ratingNotifications = @(
    $afterRating.notifications |
    Where-Object { $_.type -eq "song_rated" }
)

@{
    total_notifications = $afterRating.count
    rating_notifications = $ratingNotifications.Count
} | ConvertTo-Json

Expected behavior:
When Darius rates Nova’s song, Nova should receive a song_rated notification, similar to how she receives a notification when Darius adds her song to a playlist.

Actual behavior:
The rating was saved successfully, but Nova did not receive a rating notification. The rating notification count was:

{
  "rating_notifications": 0
}

State/conditions required:
There must be two users: one user who owns/shared the song and another user who performs the action. In this reproduction, Nova owned/shared Midnight Drive, and Darius added/rated the song.

Initial files/functions involved:

routes/playlists.py → add_song()
services/notification_service.py → add_to_playlist()
services/notification_service.py → create_notification()

routes/songs.py → rate()
services/notification_service.py → rate_song()

routes/users.py → notifications()
services/notification_service.py → get_notifications()

models.py → User, Song, Playlist, Rating, Notification

### Bug #5: The last song in a playlist never shows up

**How I reproduced it:**  
In Milestone 2, I reset the seed data and selected the Study Mode playlist. A direct database query found 7 playlist entries, while `GET /playlists/<playlist_id>/songs` returned only 6 songs.

**How I found the root cause:**  
I followed the request from `get_songs()` in `routes/playlists.py` to `get_playlist_songs()` in `services/playlist_service.py`. The service verifies the playlist exists, joins `Song` to `playlist_entries`, filters by the requested playlist ID, orders the rows by ascending `playlist_entries.position`, fetches all matching songs, and transforms them with `Song.to_dict()` from `models.py`.

**The root cause:**  
The return expression in `get_playlist_songs()` iterated over `songs[:-1]`. In Python, that slice contains every element except the last one. The query retrieved all 7 ordered songs, but the slice passed only the first 6 songs to `Song.to_dict()`, so the final song was always omitted from the response.

**My fix and side-effect check:**  
I changed the return expression to iterate over `songs` without slicing it. This preserves the existing query, ordering, and serialization while returning every fetched song. After reseeding, I confirmed that Study Mode had 7 database entries and its songs endpoint returned 7 songs in position order. I also confirmed that `GET /playlists/<playlist_id>` still returned the selected playlist metadata successfully.
