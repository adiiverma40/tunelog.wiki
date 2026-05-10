# ListenBrainz Integration Guide

## Why
Tunelog builds playlist from intraction with songs, It works great when you are listening live from server But it breaks when listening to cached music or listening form some other platform like `spotify`, `youtube`, `itunes` , `local music` or `Cached music from symfonium or other`

**Solution** 
- Use `listenbrainz` App if you are Connected to the internet most of the time
- Use `Pano Scroble` App if you are not connected to internet

**Pano Scroble**
Pano Scroble Caches and stores the music that is being played and report to listenbrainz when connected to online, This solves the problem of lossing the data

> **Note:** Some Subsonic/navidrome client report scrobble data when connected to network and then navidrome reports it to `Listenbrainz`, So dont add these client in pano scroble app list or it will create two list of same song in `listenbrainz`


**setup pano scrobble**
- download [pano scroble](https://play.google.com/store/apps/details?id=com.arn.scrobble&pcampaignid=web_share)
- Link you account to listenBrainz
- Add the music app you want to scroble for
- In the configration of pano scroble, there is a option named `Scrobble tracks longer than` this tells if you have listened a song less then 30 sec then dont report to listenbrainz, it will be usefull later


ListenBrainz acts as a central hub for all your external listening history (scrobbles). By syncing TuneLog with ListenBrainz, TuneLog gets a 

## Setup
The ListenBrainz integration runs as an automated, asynchronous background task. It does not require you to manually trigger syncs. 

To set it up, you simply need a public ListenBrainz account that is receiving your external scrobbles. Once your account is active, you provide your username to TuneLog, define which local users should receive the synced history, and the backend watcher will automatically pull and merge the data at your requested interval.

## Configuration
To activate the integration, update the `listenbrainz` block in your TuneLog configuration from dashboard, under tweaks in config:

* `Enable Listenbrainz`: Set to `true` to turn on the background sync engine.
* `username`: Your public ListenBrainz username.
* `poll interval`: How often the system should pull new data (in hours).
* `Target users`: A list of local TuneLog usernames that should have this external history applied to their profiles.
* `treat_data_as`: The default behavioral signal to apply to incoming scrobbles (usually set to `partial`). change this manually to match your pano scrobble config, if you have set the to longer then 60 then change partial to complete, it is recommened to use partial, as it will nither decrease the score or increase it, 
> Listenbrainz doesnt report how much a song was listened so we can not determine the actual intreaction hence it is good to use partial

# ListenBrainz CF (Collaborative Filtering) Integration

## Why
While standard TuneLog playlists rely purely on your local listening history, ListenBrainz offers powerful **Collaborative Filtering (CF)**. By analyzing the listening habits of users with similar tastes across the entire ListenBrainz network, it can recommend tracks you are highly likely to enjoy. 

However, pulling external recommendations into a local self-hosted server presents a unique challenge: ListenBrainz recommends tracks using global MusicBrainz IDs (MBIDs), but Navidrome requires local file IDs (`nvid`). 

> In My case,I have 9k songs, in the 1st recommendation, only 300 songs were able to match in the library, But in the second run it increased, As Listenbrainz adapt to your taste 

**Solution:** TuneLog features a custom background engine that fetches these global recommendations, "hydrates" them with metadata, maps them to your local files, and intelligently generates dynamic playlists.

## Setup
The CF integration runs automatically as a background task. 

To set it up:
1. Creat Listenbrainz Account if havent already
2. Get User token from Settings of listenbrainz
3. Go to Playlist > Listenbrainz CF In Tunelog Dashboard
4. Enter your Token and save it.
5. Once done, everything will be done in background

> Note : If your Listenbrainz account is New it might not have Collabrative Filltering Recommendation, in that case wait for a while

## Configuration
Configure the CF behavior in the automation configuration dashboard:

* **CF Generation Time:** Set the hour you want the playlist to auto-generate daily.
* **Playlist Size:** Total number of tracks in the playlist.
* **Heard / Unheard Split:** Define how many tracks should be familiar (you've scrobbled them before) vs. completely new recommendations.
* **Genre Injection:** If enabled, the engine will filter the ListenBrainz recommendations to match your local TuneLog genre listening ratios.
* **Backfill / Fallback:** If TuneLog can't match enough ListenBrainz tracks to your local library, it will seamlessly backfill the remaining slots with your local standard Blend recommendations.
## FAQs

### 1. Does it use skip/partial/complete/repeat logic?
**No, it doesn't use the song interaction to build the playlist.** ListenBrainz generates 1,000 song recommendations. Out of those, the chances of the songs actually being physically matched in your local library is lower. If I used strict interaction logic on top of that, the final song count would be far too small. 

* **The Solution:** Instead, I have used **LB scores** as a cursor to cycle through the data and prevent you from being recommended the same listened songs again and again.

---

### 2. What is `MUSICBRAINZ.db`?
The MusicBrainz API server has a hard rate limit of **1 second per request**. ListenBrainz recommendations only return the MusicBrainz IDs (MBIDs) of the songs. If I want to pull the actual metadata (artist/title) to match with your library, it will take 1,000 seconds for 1,000 songs under ideal conditions. 

To counter this bottleneck, I have added `musicbrainz.db` to act as a **caching layer**. It works in this manner:

1. **Week 1:** 1,000 new songs. The background thread fetches them sequentially in ~1,000 seconds.
2. **Week 2:** Many songs from the new 1,000 recommendations are repeats from last week. The system pulls them from the cache, saving massive amounts of fetch time.
3. **Future Weeks:** As the cache increases over time, it will eventually have enough metadata curated towards your taste that very few new MusicBrainz API calls are actually needed.

---

### 3. Why not use "MUSICBRAINZ ID" from song metadata?
In an ideal world, it's safe to assume that every single song file in your local library will have a perfectly tagged MusicBrainz ID. **But it's not an ideal world.** To counter the reality of missing or messy metadata in local music collections, this custom hydration and fuzzy-matching pipeline is implemented instead of relying strictly on ID tags.



---
## Auto Itunes Fuzzy
After an listenbrainz script runs and it has fetched the song from listenbrainz it runs a itunesfuzzy to identify the song that wasnt matched with any song in library.

> **Note:** Songs that are new or the artist is not famous or song is underrated, or its not in itunes, it will be marked as unmatched in data
- counter: In future ui will have option to change the songs

### why? 
- For future feature in which it creates a playlist from listenbrainz discover weekly, Automate downloading of songs thats not in library
- For songs that have listened in diffrent app like spotify and is not in your library

### setup:
No setup needed it will run after an listenbrainz fetching is done, and only if there is any song that is new and not in your library else it will skip it

### config:
- you can change the threshold of the score needed to identify a song, in `config` page under `api and performance` change `Min match score` default 70

---

## How it Works (For Devs)

Integrating external data is challenging because web scrobbles contain notoriously messy metadata (e.g., appended "feat. Artist", missing album tags, or remixed titles) that do not perfectly align with a strictly tagged local Navidrome database.

To solve this without causing severe CPU bottlenecks or database locks, the integration uses a cascading matching pipeline and strict deduplication rules.

### The Matching Pipeline
Instead of running a naive full-library string comparison, the engine passes incoming tracks through a filter of increasing computational weight:

1. **Direct Exact Match:** Uses a composite key (`Artist - Title`) for an instant O(1) dictionary lookup. This handles the majority of tracks with zero CPU penalty.
2. **Targeted Fuzzy Match:** For unmatched tracks, the engine builds temporary Artist, Album, and Title indices. It isolates a small pool of candidates (e.g., just the 12 songs on a specific album) and runs RapidFuzz strictly against that subset.
3. **Double-Fuzzy Search:** To handle tracks with noisy artist data ("Artist A feat. Artist B"), the engine fuzzy-matches the incoming artist against a list of known local artists. Once identified, it fuzzy-matches the song title strictly against that specific artist's discography.
4. **Global Verification & Rejection:** A final global search acts as a safety net. Any track that fails all four stages (falling below an 80-85% confidence threshold) is discarded as non-library data (e.g., YouTube videos, podcasts, or tracks not hosted on the local server).

### Conflict Resolution (Deduplication)
If a user listens to a track via Navidrome, TuneLog logs it. If ListenBrainz also tracks that same stream, it will attempt to send a duplicate record to TuneLog.

* **The 30-Minute Window:** Before saving, the engine queries the database. If the ListenBrainz timestamp is within 30 minutes of an existing local record for the same song, the external scrobble is discarded.
* **In-Flight Deduplication:** The engine caches timestamps dynamically during the loop, preventing identical tracks within the exact same sync batch from duplicating against each other.

### Database Optimizations
The sync engine is designed to run silently while active websocket clients are connected to the Jam feature.
* **Chunking & Window Functions:** To prevent memory bloat and SQLite parameter limits (999 variables), the deduplication query fetches history in chunks of 900. It uses SQL Window Functions (`ROW_NUMBER() OVER (PARTITION BY)`) to pull only the 10 most recent plays per song.
* **Lock Prevention:** Final data is written using a single `executemany` statement. The database connection is configured with `PRAGMA journal_mode=WAL` and a generous timeout, and the execution is wrapped in a `try...except` block to safely rollback and retry later if the database is heavily locked by frontend clients.

The CF pipeline is computationally heavy and involves multiple external APIs. To ensure the TuneLog UI remains snappy, the entire process is wrapped in a FastAPI `BackgroundTasks` thread. The pipeline executes in three distinct phases:

### Phase 1: Fetching & Diff Checking
TuneLog runs a daily trigger (or a forced manual sync) to pull the latest CF payload for the user.
* **Smart I/O:** The engine checks the `cf_last_updated` timestamp from ListenBrainz against the local SQLite database. If the ListenBrainz model hasn't updated since the last sync, TuneLog instantly skips the database writes and API calls, saving disk I/O and network limits.
* **Storage:** Raw tracks are saved to the `LB_CF` table, carrying their global `recording_mbid`, their CF `score`, and whether the user has a `latest_listened_at` timestamp.

### Phase 2: The Hydration Pipeline
ListenBrainz CF payloads only provide MBIDs, not song titles or artists. TuneLog must "hydrate" these IDs.
1. **MusicBrainz Seeding:** Distinct MBIDs are dumped into a `hydration_cache` table with a `PENDING` status.
2. **Metadata Fetch:** A background thread safely polls the MusicBrainz API (`/ws/2/recording/{mbid}`) to fetch the Artist, Title, and Album. This loop features a strict 1.1-second rate limit delay and exponential backoff to respect MusicBrainz guidelines.
3. **Local ID Matching:** Once hydrated, the tracks are run through TuneLog's internal fuzzy-matching pipeline (`match_and_update_nvid`). This attempts to match the newly discovered Artist/Title to a physical file on your Navidrome server.

### Phase 3: The Cursor-Based Playlist Engine
Once the local IDs are mapped, TuneLog builds the playlist using a "Score Cursor" system to ensure you don't get the exact same playlist every day.

* **Heard vs. Unheard Buckets:** The pool is split based on whether ListenBrainz knows you've heard the track before.
* **The Cursor:** TuneLog remembers the `score` of the lowest-ranked track it gave you yesterday. Today, it starts pulling tracks *below* that score. This forces the playlist to constantly cycle through your recommendations.
* **The Wrap-Around:** If the cursor hits the bottom of the CF pool (the bucket runs dry), the engine detects it, logs a wrap-around, and resets the cursor back to the top-scoring tracks.
* **Genre Injection:** Before finalizing, the engine analyzes your local listening history to determine your current genre ratios. It then filters the CF pool so the resulting playlist mathematically reflects your actual mood/tastes.