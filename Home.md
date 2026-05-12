# TuneLog Wiki 

## This home is written by Gemini. Only the home page

Welcome to the official documentation for TuneLog.

TuneLog is an advanced, self-hosted music recommendation engine and API proxy designed to sit in front of Navidrome. It bypasses the limitations of standard Subsonic clients by calculating precise playback statistics, tracking implicit user behavior, and using a custom mathematical engine to generate highly tailored, autonomous playlists.

## Design Philosophy

TuneLog is built around graceful degradation, background asynchronous processing, and bridging the gap between local self-hosted files and massive global machine learning models. It requires zero manual curation from the user, operating entirely in the background to ensure a continuous listening experience.

## Tech Stack

* **Backend:** FastAPI (Python)
* **Frontend:** Node.js / Vite
* **Database:** SQLite (utilizing WAL mode and Full-Text Search)
* **Deployment:** Docker

## Core Architecture

### 1. The Playback Signal Engine

TuneLog abandons binary "played/unplayed" states in favor of granular tracking:

* **Weighted Signals:** Calculates exact listening percentages to assign states: Noise (<10%, ignored), Skip (10-30%, penalized), Partial (30-80%, neutral), Positive (80-100%, +2), and Repeat (+3).
* **The Ghost Flush:** A custom server-side state manager that combats the Subsonic API's inability to report "paused" states, preventing artificially inflated listening durations.
* **The Long Song Fix:** Intelligently merges fragmented listening sessions (e.g., a false skip followed by a partial listen) into a single accurate completion signal.
* **Interaction Guardrails:** Protects the database from casual skipping by requiring multiple valid listens before altering core song ratings.

### 2. Autonomous Playlist Generation (The Blend)

Playlists are generated using a Quota-First, Score-Second architecture to ensure dynamic variety and prevent echo chambers:

* **Signal Slots & Genre Injection:** Forces a strict ratio of familiar favorites, partial listens, and completely unheard tracks based on historical genre distribution.
* **Score Backfill:** Automatically drafts the highest-scoring remaining tracks if strict quotas leave empty slots to guarantee target sizes are met.
* **Self-Healing Backtrack:** Automatically catches time-gated query failures (e.g., tight "Newly Added" windows), expands parameters, and re-queries to prevent empty playlists.

### 3. ListenBrainz Collaborative Filtering (CF)

Brings enterprise-level "Discover Weekly" recommendations to private, self-hosted libraries:

* **Fast/Slow Cache Architecture:** A background Nightly Worker hydrates ListenBrainz MBID metadata into a local SQLite cache. This allows real-time playlist generation to execute instantly ("Fast Mode") without hitting external API rate limits.
* **SQLite FTS Matching:** Uses Full-Text Search to rapidly match clean ListenBrainz metadata against messy local Navidrome libraries.
* **Mathematical Cursors:** Tracks the exact mathematical confidence score cursors between generations rather than simple track IDs, ensuring the user receives fresh discovery tracks on every run.

### 4. Metadata Sanitization & Sync

* **The iTunes Sanitizer:** Filters garbage metadata from external sources (like YouTube scrobbles via Pano Scrobble) by verifying strings against the iTunes Search API. Unrecognized data is dropped.
* **Asynchronous ListenBrainz Sync:** Imports external listening history back into the local database using a robust 4-stage matching pipeline (Exact Match -> Fuzzy Album -> Strict Artist/Title -> Global Verification).

## Roadmap

### Lidarr Acquisition Pipeline

The ultimate goal of the ListenBrainz CF integration. When the CF engine recommends a track that does not exist in the local Navidrome database, TuneLog captures the parent `release_group_mbid` (Album ID). Future updates will push these missing IDs directly to the Lidarr API, transforming TuneLog into a fully automated music discovery and downloading pipeline.

---

## Documentation Directory

Navigate through the specific modules using the sidebar or the links below:

* [[Playlist](https://www.google.com/search?q=Playlist)](https://www.google.com/search?q=Playlist) - Deep dive into the Quota-First engine, generation logic, and Blend algorithms.
* [[ListenBrainz](https://www.google.com/search?q=ListenBrainz)](https://www.google.com/search?q=ListenBrainz) - Details on the background hydrator, Collaborative Filtering caching, and external scrobble synchronization.# TuneLog Wiki

Welcome to the official documentation for TuneLog.

TuneLog is an advanced, self-hosted music recommendation engine and API proxy designed to sit in front of Navidrome. It bypasses the limitations of standard Subsonic clients by calculating precise playback statistics, tracking implicit user behavior, and using a custom mathematical engine to generate highly tailored, autonomous playlists.

## Design Philosophy

TuneLog is built around graceful degradation, background asynchronous processing, and bridging the gap between local self-hosted files and massive global machine learning models. It requires zero manual curation from the user, operating entirely in the background to ensure a continuous listening experience.

## Tech Stack

* **Backend:** FastAPI (Python)
* **Frontend:** Node.js / Vite
* **Database:** SQLite (utilizing WAL mode and Full-Text Search)
* **Deployment:** Docker

## Core Architecture

### 1. The Playback Signal Engine

TuneLog abandons binary "played/unplayed" states in favor of granular tracking:

* **Weighted Signals:** Calculates exact listening percentages to assign states: Noise (<10%, ignored), Skip (10-30%, penalized), Partial (30-80%, neutral), Positive (80-100%, +2), and Repeat (+3).
* **The Ghost Flush:** A custom server-side state manager that combats the Subsonic API's inability to report "paused" states, preventing artificially inflated listening durations.
* **The Long Song Fix:** Intelligently merges fragmented listening sessions (e.g., a false skip followed by a partial listen) into a single accurate completion signal.
* **Interaction Guardrails:** Protects the database from casual skipping by requiring multiple valid listens before altering core song ratings.

### 2. Autonomous Playlist Generation (The Blend)

Playlists are generated using a Quota-First, Score-Second architecture to ensure dynamic variety and prevent echo chambers:

* **Signal Slots & Genre Injection:** Forces a strict ratio of familiar favorites, partial listens, and completely unheard tracks based on historical genre distribution.
* **Score Backfill:** Automatically drafts the highest-scoring remaining tracks if strict quotas leave empty slots to guarantee target sizes are met.
* **Self-Healing Backtrack:** Automatically catches time-gated query failures (e.g., tight "Newly Added" windows), expands parameters, and re-queries to prevent empty playlists.

### 3. ListenBrainz Collaborative Filtering (CF)

Brings enterprise-level "Discover Weekly" recommendations to private, self-hosted libraries:

* **Fast/Slow Cache Architecture:** A background Nightly Worker hydrates ListenBrainz MBID metadata into a local SQLite cache. This allows real-time playlist generation to execute instantly ("Fast Mode") without hitting external API rate limits.
* **SQLite FTS Matching:** Uses Full-Text Search to rapidly match clean ListenBrainz metadata against messy local Navidrome libraries.
* **Mathematical Cursors:** Tracks the exact mathematical confidence score cursors between generations rather than simple track IDs, ensuring the user receives fresh discovery tracks on every run.

### 4. Metadata Sanitization & Sync

* **The iTunes Sanitizer:** Filters garbage metadata from external sources (like YouTube scrobbles via Pano Scrobble) by verifying strings against the iTunes Search API. Unrecognized data is dropped.
* **Asynchronous ListenBrainz Sync:** Imports external listening history back into the local database using a robust 4-stage matching pipeline (Exact Match -> Fuzzy Album -> Strict Artist/Title -> Global Verification).

## Roadmap

### Lidarr Acquisition Pipeline

The ultimate goal of the ListenBrainz CF integration. When the CF engine recommends a track that does not exist in the local Navidrome database, TuneLog captures the parent `release_group_mbid` (Album ID). Future updates will push these missing IDs directly to the Lidarr API, transforming TuneLog into a fully automated music discovery and downloading pipeline.

---

## Documentation Directory

Navigate through the specific modules using the sidebar or the links below:

* [[Playlist](https://www.google.com/search?q=Playlist)](https://www.google.com/search?q=Playlist) - Deep dive into the Quota-First engine, generation logic, and Blend algorithms.
* [[ListenBrainz](https://www.google.com/search?q=ListenBrainz)](https://www.google.com/search?q=ListenBrainz) - Details on the background hydrator, Collaborative Filtering caching, and external scrobble synchronization.