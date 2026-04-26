# Playlist Generation

## Table of Contents
- [pre requisits:](#pre-requisits)
- [1. using playlist page in dashboard](#1-using-playlist-page-in-dashboard)
  - [Terms](#terms)
    - [Song Intreaction :](#song-intreaction-)
    - [Slot Ratio :](#slot-ratio-)
    - [Slot weight :](#slot-weight-)
  - [Tweaks](#tweaks)
  - [Other Settings](#other-settings)
- [Auto Generate :](#auto-generate-)
- [Other settings in the config](#other-settings-in-the-config)
  - [General :](#general-)
  - [Signal Weights:](#signal-weights)
  - [Slot Ratio :](#slot-ratio--1)
  - [Injection breakdown:](#injection-breakdown)

---
> Note : Playlist generatation entirely depend on Listen history, if there is no history then you will get only unheard/random sons 

**Counter**
- you can counter this by importing history from listen brainz , wiki [ListenBrainz](https://github.com/adiiverma40/tunelog/wiki/ListenBrainz)

- By import csv from exportify for spotify playlist

## pre requisits:
- Atlest done library sync once, may it be fast sync or slow sync

To generate playlist there are two ways you can do it
1. Using playlist page in dashboard
2. Automate generation in a specific time


## 1. using playlist page in dashboard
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


2. ## Auto Generate : 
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