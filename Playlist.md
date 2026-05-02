# Playlist Generation

> **Note:** Playlist generation relies entirely on your listening history. If no history is available, the engine defaults to generating playlists with only unheard or random songs.

---

## Prerequisites

Before generating a playlist, complete at least one library sync — either a **Fast Sync** or a **Slow Sync**.

---

## Building Your History

If you're starting fresh, import data from external sources to bootstrap your history:

- **ListenBrainz:** See the [ListenBrainz Wiki Guide](https://github.com/adiiverma40/tunelog/wiki/ListenBrainz).
- **Spotify:** Export a CSV of your playlists using Exportify, then import it.

---

## How to Generate

- **Manual:** Trigger from the **Playlist Page** in your dashboard.
- **Automated:** Set a schedule to generate playlists at a defined time. See [Auto Generate](https://claude.ai/chat/c9076ea7-c372-4499-8b0d-c01111306eb7#auto-generate).

---

## Playlist Types

| Type | Purpose |
|---|---|
| **TuneLog Blend** | A curated mix of scored favorites, unheard tracks, and forgotten songs |
| **Discovery Playlist** | Surfaces recently added, unheard songs matched to your genre taste |

---

## TuneLog Blend

### How Songs Are Scored

Every time you intreact with a song, TuneLog classifies that intreaction:

| Intreaction | Condition |
|---|---|
| **Skip** | Stopped before 30% completion |
| **Partial** | Stopped between 30%–80% completion |
| **Complete** | Stopped after 80% completion |
| **Repeat** | Non-skip intreaction, then played again within the time window |

Each intreaction carries a **weight** that builds a song's cumulative score:

| Intreaction | Default Weight |
|---|---|
| Skip | -2 |
| Partial | 0 |
| Complete | +2 |
| Repeat | +3 |

**Example:**

| Song | Intreactions | Score |
|---|---|---|
| Song A | Skip | -2 |
| Song B | Partial + Repeat | +3 |
| Song C | Complete + Repeat | +5 |

Song C has the highest score and is most likely to appear in the playlist.

---

### Slot Ratio

Score alone doesn't determine what fills the playlist. The **slot ratio** enforces how much of the playlist each intreaction type can occupy:

| Intreaction | Default Ratio |
|---|---|
| Skip | 5% |
| Partial | 25% |
| Complete (Positive) | 35% |
| Repeat | 35% |

Even if Song C scores highest, it's still subject to the Repeat cap of 35%.

The remaining ~37% of the playlist is filled via **Genre Injection** (unheard songs matched to your genre history) and ~8% via **Wildcard** (songs not played in over 60 days).

---

### Full Slot Breakdown (Default)

| Slot | Default % | Source |
|---|---|---|
| Signal | ~55% | Songs scored from your intreaction history |
| Genre Injection | ~37% | Unheard songs matched to your genre ratios |
| Wildcard | ~8% | Tracks not listened to in 60+ days |

---

### Presets (Tweaks)

You can override the default slot ratio and weights using presets:

| Preset | Behavior |
|---|---|
| **Default Config** | Balanced mix |
| **Discovery** | Biased toward unheard songs |
| **Favourites** | Biased toward high-scoring songs |
| **Custom** | Fully user-defined |

**Custom preset tips:**
- Set Skip slot ratio to `0` to exclude skipped songs entirely.
- To fill the playlist with only unheard songs — set all intreaction slots to `0` except Repeat. The slider auto-balances to 1, so at least one slot must remain. Since Repeat songs are rare, remaining slots get filled by genre injection.

---

### Generation Settings

| Setting | Description |
|---|---|
| User | Which user to generate for |
| Playlist Size | Number of songs |
| Mode: Regenerate | Clears and rebuilds the entire playlist |
| Mode: Append | Adds new songs to the existing playlist |
| Explicit Filter | All / Clean / Explicit |
| Genre Injection | Enables unheard songs matched to your genre history |

> **Note:** If you haven't completed an **iTunes Sync** and Explicit Filter is set to "Clean Only," no songs will appear in the playlist.

---

## Auto Generate

1. Go to **Tweaks → Config**
2. Expand the **Playlist** section

| Setting | Description |
|---|---|
| Auto Generate Playlist | Enable or disable scheduled generation |
| Generation Time | When to run generation |
| Generate When Complete | *Upcoming* |
| Completion Percentage | *Upcoming* |
| Explicit Content | All / Clean / Explicit — requires iTunes Sync |
| Target Users | Which users to generate for |
| Enable Injection | Enable genre injection |

---

## Discovery Playlist

This playlist surfaces songs **recently added to your library** (by date added, not release date) that you haven't heard yet.

### Why Not Just Use "Recently Added"?

The standard "Recently Added" view shows everything regardless of listen status and doesn't adapt to your taste.

### How It Works

Discovery picks **only unheard songs**, then selects them proportionally based on your **genre breakdown** from listen history.

**Example:**

| Genre | Listen % | Songs in 100-track playlist |
|---|---|---|
| Rap | 5% | 5 |
| Pop | 10% | 10 |
| Desi | 15% | 15 |
| Hip-Hop, Rap | 20% | 20 |

Songs tagged with **multiple matching genres** (e.g., both Hip-Hop and Rap) are prioritized over single-genre matches.

> **Note:** Discovery Playlist does not have a separate auto-generate schedule — it generates at the same time as the Blend if auto-generate is enabled.

---

## Config Reference

### General

| Setting | Description |
|---|---|
| Playlist Size | Default playlist size |
| Wildcard Day | Songs not played since this many days will re-surface |

### Signal Weights

Sets the default intreaction weights used during playlist generation.

### Slot Ratio

Sets the default slot ratios used during playlist generation.

### Injection Breakdown

Controls how the injection portion of the playlist is distributed:

| Slot | Default | Description |
|---|---|---|
| Signal | 57% | Songs scored by intreaction history |
| Injection | Variable | Unheard songs matched by genre |
| Wildcard Fraction | 60 days | Songs not played since the defined threshold |