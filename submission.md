# Submission

## AI Usage

I used AI tools to help me understand the project structure, trace data flow, and write clearer bug explanations. I asked the AI to explain what `models.py` does, especially the `song_tags` association table, and to summarize how `app.py` connects Flask, SQLAlchemy, and the route blueprints. I also asked it to trace specific functions like `update_listening_streak()`, `get_friends_listening_now()`, `search_songs()`, `rate_song()`, and `get_playlist_songs()` so I could understand which route called each service function and what data each function was supposed to return.

The AI helped me identify likely root causes, such as the Sunday check in the streak logic, the 24-hour threshold in the listening-now feed, duplicate rows from joining songs to tags, missing notification creation after ratings, and the `songs[:-1]` slice that removed the last playlist song. I still verified the changes myself by running the relevant tests and small direct checks in the Python environment. For example, I confirmed the streak tests passed, checked that the feed excluded a 31-minute-old listen but kept a 10-minute-old listen, verified search tests passed after adding `.distinct()`, checked that rating another user's song created a notification while rating your own song did not, and ran the playlist tests after fixing the slice.

The AI was sometimes incomplete or needed correction. For example, it first explained `model.py`, but the actual file was named `models.py`, so I had to confirm the real file names in the repo. It also pointed out playlist test failures before the playlist file had been rechecked later, so I verified the current code and reran the playlist tests instead of relying only on the explanation. I used the AI as a guide for tracing and summarizing, but I checked the actual files and test output before treating a bug as fixed.

## Codebase Map

Written before starting bug work.

Main files and roles:

- `app.py`: creates the Flask app, configures SQLAlchemy, registers the route blueprints, and creates the database tables.
- `models.py`: defines the database models: `User`, `Song`, `Tag`, `ListeningEvent`, `Rating`, `Playlist`, and `Notification`. It also defines association tables like `song_tags`, `playlist_entries`, and `friendships`.
- `routes/`: contains the HTTP endpoints. These files read request data, call service functions, and return JSON responses.
- `services/`: contains the main app logic for streaks, feeds, search, notifications, and playlists. The bugs for this project are in this layer.
- `tests/`: contains focused tests for streak, search, and playlist behavior.
- `seed_data.py`: resets and fills the database with sample users, songs, tags, playlists, listening events, ratings, and notifications.

Example data flow: song search with tags:

`GET /songs/search?q=rap` goes to `routes/songs.py`, which calls `search_service.search_songs()`. That service queries `Song` records and joins through the `song_tags` association table so songs can include their related `Tag` records. Each matching song is converted with `Song.to_dict()`, which reads `self.tags` and returns the tag names in the JSON response.

## Bug Fix Entries

### Issue 1: My listening streak keeps resetting

**How I reproduced it:** I ran `pytest tests/test_streaks.py`. The Sunday streak test failed: Saturday to Sunday should make the streak 2, but it stayed/reset to 1.

**How I found the root cause:** I traced `POST /songs/<song_id>/listen` from `routes/songs.py` to `record_listening_event()` and then `update_listening_streak()` in `services/streak_service.py`. The exact cause was the condition that checked both `days_since_last == 1` and `today.weekday() != 6`.

**The root cause:** The code only incremented the streak for consecutive days if today was not Sunday. In Python, Sunday is `weekday() == 6`, so a Saturday listen followed by a Sunday listen failed the consecutive-day condition and went into the reset branch instead.

**Your fix and side-effect check:** I changed `elif days_since_last == 1 and today.weekday() != 6:` to `elif days_since_last == 1:`. I reran the streak tests and confirmed new users, same-day listens, skipped days, and Sunday streaks still behave correctly.

### Issue 2: Friends Listening Now shows people from yesterday

**How I reproduced it:** I checked `get_friends_listening_now()` with a friend who listened 31 minutes ago and another listen 10 minutes ago. The older listen should not count as "listening now," but the old 24-hour window could still include it.

**How I found the root cause:** I traced `GET /feed/<user_id>/listening-now` from `routes/feed.py` to `get_friends_listening_now()` in `services/feed_service.py`. The cutoff time came from `RECENT_THRESHOLD`, which was set much wider than a "listening now" window.

**The root cause:** `RECENT_THRESHOLD` was set to `timedelta(hours=24)`, so yesterday's listens could appear if they were less than 24 hours old.

**Your fix and side-effect check:** I changed the threshold to `timedelta(minutes=30)`. I verified that a 31-minute-old event is excluded while a 10-minute-old event still appears, and the existing tests still pass except for the separate known playlist bug.

### Issue 3: The same song keeps showing up twice in search

**How I reproduced it:** I ran `pytest tests/test_search.py`. The multi-tag search test used "Crown Heights Anthem," a song with three tags, and expected it to appear once instead of once per tag.

**How I found the root cause:** I traced `GET /songs/search?q=...` from `routes/songs.py` to `search_songs()` in `services/search_service.py`. The suspicious part was the join from `Song` to the `song_tags` table before returning song results.

**The root cause:** Joining songs to `song_tags` can produce multiple database rows for the same song when that song has multiple tags. Without removing duplicates, the same song can appear multiple times in the search response.

**Your fix and side-effect check:** I added `.distinct()` to the search query so each matching song is returned once. I reran `pytest tests/test_search.py` and confirmed songs with no tags, one tag, and multiple tags all appear exactly once when they match.

### Issue 4: I got notified when a friend added my song to a playlist but not when they rated it

**How I reproduced it:** I rated another user's song with `rate_song()` and checked the `Notification` table. The rating was saved, but no notification was created for the song's original sharer.

**How I found the root cause:** I traced `POST /songs/<song_id>/rate` from `routes/songs.py` to `rate_song()` in `services/notification_service.py`. I compared it with the playlist-add flow and saw that only the playlist flow called `create_notification()`.

**The root cause:** `rate_song()` created or updated the `Rating`, then committed and returned. It never called `create_notification()` like the playlist-add flow does.

**Your fix and side-effect check:** I added a `song_rated` notification after a successful rating when the rater is not the original sharer. I verified that rating someone else's song creates one notification, while rating your own song creates none.

### Issue 5: The last song in a playlist never shows up

**How I reproduced it:** I ran `pytest tests/test_playlists.py`. The failing tests showed that a playlist with 5 songs only returned 4, and the missing song was the last one.

**How I found the root cause:** I traced `GET /playlists/<playlist_id>/songs` from `routes/playlists.py` to `get_playlist_songs()` in `services/playlist_service.py`. The query returned all songs, so the problem had to be after the query, in the return value.

**The root cause:** The query fetched all songs, but the return line used `songs[:-1]`, which removes the final song from every non-empty playlist.

**Your fix and side-effect check:** I changed the return line to loop over `songs` instead of `songs[:-1]`. I reran `pytest tests/test_playlists.py` and confirmed all playlist tests pass, including the empty playlist case.
