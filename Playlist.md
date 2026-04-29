# Playlist Generation

> **Note:** Playlist generation relies entirely on your listening history. If no history is available, the engine will default to generating playlists featuring only unheard or random songs.

## Building Your History (Workarounds)
If you are starting fresh, you can counter the "empty history" issue by importing data from external sources:
* **ListenBrainz:** Import your existing history. See the [ListenBrainz Wiki Guide](https://github.com/adiiverma40/tunelog/wiki/ListenBrainz) for instructions.
* **Spotify:** Import a CSV of your Spotify playlists using Exportify.

---

## 📋 Prerequisites
Before generating a playlist, you must complete the following:
* **Library Sync:** You must have completed at least one library sync (either a **Fast Sync** or a **Slow Sync**).


##  How to Generate
You can generate playlists in two ways:
1. **Manual Generation:** Trigger it directly from the **Playlist Page** in your dashboard.
2. **Automated Generation:** Set up a schedule to generate playlists automatically at specific times.


##  Playlist Types

### 1. Tunelog Blend
A curated mix of newly discovered tracks and your past favorites. It uses an algorithmic ratio to keep things fresh but familiar:

* **Signal Slot (~55%):** Songs selected by scoring your previously listened history.
* **Genre Injection (~37%):** Unheard songs pulled from your library. These are selected by calculating the genre ratios of your listening history.
* **Wildcard (~8%):** Forgotten tracks that you haven't listened to in over 60 days.

### 2. Discovery Playlist
A playlist designed to help you explore newly added music. 
* **How it works:** It scans tracks added to your library within a specific timeframe (sorted newest to oldest) and selects songs that match the genre ratios of your overall listening history.

---



## 1. Using playlist page in dashboard
**Terms** :
### Song Intreaction :
Playlist generation happens on intreaction with song
Intreactions such as
- Skip : if a song is skipped before 30% completetion
- partial : If a song is skipped after 30% and before 80%
- complete : if a song is skipped after 80%
- repeat : if a song has intreaction tag other then skip and is played twice in a specific `time window`, time window can be changed
<img width="1522" height="448" alt="image" src="https://github.com/user-attachments/assets/69356338-b928-4ba8-a42d-a2982b6ecd77" />

### Slot Ratio :
Slot ratio defines how many songs of the intreaction type will be in the playlist

### Slot weight :
slot weight defines how much an intreaction is weighed during calculation
example :
- song a : skip
- song b : partial
- song b : repeat
- song c : complete
- song c : repeat

In this, if used default configratuion, the scores will be

- song a : skip     : -2
- song b : partial  : 0
- song b : repeat   : +3
- song c : complete : +2
- song c : repeat   : +3

and combine score of
- song a : -2
- song b : +3
- song c : +5

#### while generating song,
There will be high chance of getting `song c` in the playlist then `song a`,
**BUT**
In default config, due to slot ration the change of song with intreaction appearing will be
- skip : 5%
- partial : 25%
- positive : 35%
- Repeat : 35%

### Tweaks
The default config of slot ratio and slot weight can be changed,
There are 3 pre defined
- Default config
- Discovery
- Favraites

And Custom:
The custom preset can be changed by user depending on mood,
- Lets say you dont want skip songs, set skip slot ratio to 0,
- you only want new and unheard song, set a every other intreaction to 0 then repeat , why? the slider auto balance to 1, so you cant set everything to 0, and the changes of repeat song will be less so your playlist will be filled with only unheard song


### Other Settings

- user : which user to generate for
- Playlist size : size of playlist
- Mode : Regenrate : it will regenerate whole playlist,
        Append : it will append new songs to the existing playlist
- Explicit Filter : it determines the explictness of songs in playlist
> Note : if you havent done `itunes Sync` yet, and explict is set to allowed clean then your playlist will not have any song
- Genre injection : genre injection defines, that if you want random songs in your playlist or not, if turned on, your playlist will have random song based on the genre from the listen history


## 2. Auto Generate :
1. Go To Tweaks then config:
2. In config you will see playlist,
3. Expand the playlist, you will see auto generate playlist


Settings :
- Auto generate playlist : Enable or disable auto generate
- Generation time : when to generate playlist
- Generate when complete : upcoming
- completeion percentage : upcoming
- Explict content : which type of song in playlist (all , cleaned, explicit) - only works if done `itunes sync`
- Target Users : playlist generation for which users
- Enable injection : Enable genre injection in playlist

## Other settings in the config
### General :
- Playlist size : size of playlist
- wild card day : The songs that has listened once and havenet listens in define days will re surface again

### Signal Weights:
This affects the default config in the playlist generation page

### Slot Ratio :
This affects the default config in the playlist generation page

### Injection breakdown:
This tells how many slots to give to which type of songs , mainly
- Signal : song scored based on the `intreaction` , default 57%
- Injection : song that have been choosen from `genre injection`, they are random and depenent on your listen history
- wildcard fraction : song that has been not played since the defined days, defaul 60 days
