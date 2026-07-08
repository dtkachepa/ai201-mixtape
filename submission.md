# AI 201 Week 5 Show Project: Mixtape Debugging

## AI Usage

I used AI to inspect the repository’s actual file and function names, trace route-to-service paths, and locate relevant seed-data records and IDs before I ran verification commands.

I also used AI to compare working and broken code paths, especially the working playlist-add notification flow against the rating flow that saved a rating without creating a notification.

I did not blindly accept AI output. Early in the investigation, an assumed model name was wrong, so I corrected the workflow by having AI inspect the actual models and imports before proceeding.

## Debugging Scope and Outcome

I fixed four of the five reported bugs: Bug #1, Bug #2, Bug #4, and Bug #5.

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
In Milestone 2, I created a user with a streak of 3 whose last listen was Saturday, June 15, 2024. Calling `update_listening_streak()` for Sunday, June 16 should have increased the streak to 4, but it reset to 1.

**How I found the root cause:**

I traced `GET /users/<user_id>/streak` from `streak()` in `routes/users.py` to `get_streak()` in `services/streak_service.py`, which reads `User.listening_streak`. I then traced streak updates from `listen()` in `routes/songs.py` through `record_listening_event()` to `update_listening_streak()`, where the elapsed calendar days determine whether the streak remains unchanged, increments, or resets.

**The root cause:**

The consecutive-day branch was `elif days_since_last == 1 and today.weekday() != 6`. Python represents Sunday as weekday 6, so a valid Saturday-to-Sunday interval had `days_since_last == 1` but failed the weekday check. Execution therefore reached the `else` branch and reset the streak to 1.

**My fix and side-effect check:**

I removed the Sunday exclusion so every `days_since_last == 1` interval increments the streak. This directly matches the documented consecutive-calendar-day rule. I reran the Saturday-to-Sunday reproduction and confirmed the streak increased from 3 to 4, then ran the focused streak tests covering new users, ordinary consecutive days, same-day listens, skipped days, and Sunday continuation. I also added a focused regression test for the original 3-to-4 Saturday-to-Sunday case.

### Bug #2: Friends Listening Now shows stale listeners

**How I reproduced it:**  
In Milestone 2, Kenji’s `GET /feed/<user_id>/listening-now` response had a count of 1 and included Nova listening to “Midnight Drive,” even though Nova’s listening event was stale and outside the intended Listening Now window.

**How I found the root cause:**

I traced `listening_now()` in `routes/feed.py` to `get_friends_listening_now()` in `services/feed_service.py`. The service loads the user’s friend IDs, computes a cutoff from `datetime.now(timezone.utc) - RECENT_THRESHOLD`, and queries friend `ListeningEvent` rows whose `listened_at` timestamp is at or after that cutoff. In `seed_data.py`, events within 30 minutes are explicitly marked as Listening Now events, while older events are marked as events that should not appear.

**The root cause:**

`RECENT_THRESHOLD` was `timedelta(hours=24)`. That made the cutoff a full day old, so Nova’s roughly two-hour-old “Midnight Drive” event still satisfied `ListeningEvent.listened_at >= cutoff` and was returned as current activity.

**My fix and side-effect check:**

I changed only `RECENT_THRESHOLD` to `timedelta(minutes=30)`, matching the intended window documented by the seed data. After reseeding, I confirmed Nova’s stale event still existed but Kenji’s listening-now response no longer included Nova. I also checked the separate activity endpoint, which intentionally remains unfiltered by this threshold, and confirmed it still returned friend activity.

### Bug #4: Rating a friend’s song does not create a notification

**How I reproduced it:**  
In Milestone 2, adding Nova’s “Midnight Drive” to “Late Night Vibes” as Darius created a `song_added_to_playlist` notification for Nova. Rating the same song as Darius saved the rating successfully, but Nova had zero `song_rated` notifications.

**How I found the root cause:**

I traced the working request from `add_song()` in `routes/playlists.py` to `add_to_playlist()` in `services/notification_service.py`, then compared it with the broken path from `rate()` in `routes/songs.py` to `rate_song()`. I also followed notification retrieval from `notifications()` in `routes/users.py` to `get_notifications()` and reviewed the `Song.shared_by`, `Rating`, and `Notification` models.

**The root cause:**

The two service flows had different side effects. After adding a song, `add_to_playlist()` checks whether the actor differs from `song.shared_by` and calls `create_notification()` for the owner. In contrast, `rate_song()` validated and committed the rating, then returned it without invoking the notification creation path. The rating persisted correctly, but no `Notification` row was ever created.

**My fix and side-effect check:**

After committing the rating, I added the same owner/actor guard and `create_notification()` pattern used by the working playlist flow. A rating by another user now creates a `song_rated` notification for `song.shared_by`, while rating one’s own song does not. I verified that playlist-add notifications still work, friend ratings still save and retain their existing response format, Nova receives the new rating notification, and Nova’s self-rating creates no notification.

### Bug #5: The last song in a playlist never shows up

**How I reproduced it:**  
In Milestone 2, I reset the seed data and selected the Study Mode playlist. A direct database query found 7 playlist entries, while `GET /playlists/<playlist_id>/songs` returned only 6 songs.

**How I found the root cause:**  
I followed the request from `get_songs()` in `routes/playlists.py` to `get_playlist_songs()` in `services/playlist_service.py`. The service verifies the playlist exists, joins `Song` to `playlist_entries`, filters by the requested playlist ID, orders the rows by ascending `playlist_entries.position`, fetches all matching songs, and transforms them with `Song.to_dict()` from `models.py`.

**The root cause:**  
The return expression in `get_playlist_songs()` iterated over `songs[:-1]`. In Python, that slice contains every element except the last one. The query retrieved all 7 ordered songs, but the slice passed only the first 6 songs to `Song.to_dict()`, so the final song was always omitted from the response.

**My fix and side-effect check:**  
I changed the return expression to iterate over `songs` without slicing it. This preserves the existing query, ordering, and serialization while returning every fetched song. After reseeding, I confirmed that Study Mode had 7 database entries and its songs endpoint returned 7 songs in position order. I also confirmed that `GET /playlists/<playlist_id>` still returned the selected playlist metadata successfully.

## Regression Test

I added a regression test for Bug #1 named `test_saturday_to_sunday_listen_preserves_streak`. It covers the Saturday-to-Sunday boundary with an existing streak of 3 and verifies that the next listen increments it to 4. Before the fix, this test would have failed because the Sunday condition reset the streak to 1 instead.

Test command used: `uv run pytest tests/test_streaks.py -q`
