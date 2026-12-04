# MIPster

> Guides on tagging, library upkeep and designing filters, recipes and moods: the [MIPster Wiki](https://github.com/gupta-as/MIPster/wiki).

A Lyrion Music Server plugin for MusicIP. It is designed to reach MusicIP's advanced features from within Lyrion. In addition to exporting play history and ratings to MusicIP, it can add custom fields to MusicIP. Playlist steering is based on filters and recipes driven by tags, play history and ratings. Power searches from within Lyrion create instant filters to the user's liking.

## Install

1. Lyrion **Settings > Plugins > Additional repositories**: add `https://raw.githubusercontent.com/gupta-as/MIPster/main/repo.xml`, Apply, tick **MIPster**, Apply, restart.
2. MIPster settings (Basic): MusicIP host and port (default `localhost:10002`). If Lyrion and MusicIP see the music under different paths, set both (e.g. `/music` and `Z:\music`).

## MusicIP server

MusicIP 1.9 Mixer (windowed) API provides the full set of features MIPster can use and is recommended. Feature limitations come from the server, e.g. MIP v1.8 keeps only the first value of a multi-value FLAC tag. A headless MIP server is easier for auto rescanning but misses out on some fun features.

| | Headless server | Mixer (windowed, registered) |
|---|---|---|
| Chain, batches, filters, recipes, moods, export | yes | yes |
| Power Search, Relay, clearing custom tags | no (hidden) | yes |
| Largest mix | 75 tracks | no limit |

Recommended Docker images of MIP servers: [`saysaar/musicip-1.9-headless`](https://hub.docker.com/r/saysaar/musicip-1.9-headless), [`saysaar/musicip-1.9-gui`](https://hub.docker.com/r/saysaar/musicip-1.9-gui).

## Queuing

**Automatic queuing** per player: Off, Chain or Relay. Both add tracks when the player reaches the last one queued; Lyrion's DSTM leaves the player alone while either is on.

* **Chain** — From the end of whatever the player is playing, a chain takes over. Each track is the top pick from a MusicIP match to the previous track.
* **Relay** — packets of 3–10 tracks utilizing a set rotation of power searches sharing one value with the seed (a genre, composer, artist, decade…). This creates very interesting playlists with short "themes" in a well tagged library.
* **Trimming** — The plugin is designed to control repetitions and suppression of low ratings through MIP filters and recipes. Hard blocks are, however, provided in the plugin. Tracks played since the last export of play data to MIP can only be blocked here. Hard blocks here can also supplement modifier suppression in MIP recipes.
* **Failures** — if MusicIP returns nothing, is busy or unreachable, the playing track is queued again as an audible warning and Live View says why. A refused seed is retried once with a random pick.
* **Batches** — one-off lists from a song or album (context menus) or a MusicIP mood.

## Pages

Full access to all pages in Classic and Material interfaces. iPeng and hardware players only get the player menu.

* **MIP Controls** (Extras, per player) — queuing mode, Filter, Recipe, Start New Chain/Relay, Refresh Pick, Mood, Auto Sleep, Mix Settings, Copy to Selected Players.
* **MIP Live View** — current and next track, and every track MusicIP last offered with MIPster's verdict; Use as Next Track replaces the queued pick.
* **MIP Power Search** — builds an inline filter (fields, include/exclude, all/any). MusicIP is asked how many tracks it leaves before it is saved; it then appears as **(Power Search)** in the Filter list.
* **MIP Relay** — the Relay lines and packet length.

## Export

Play counts, last-played dates and ratings, after each Lyrion scan, at a set time or on demand; the cache is saved at the end and the Basic page shows the outcome. Lyrion's 0–100 ratings map to MusicIP's 1–5 stars through five bands (Advanced).

**Custom tags** (Advanced) — Lyrion's genres, contributor roles and CustomTagImporter tags are written to MusicIP's cache as `mip` + tag (`mipgenre`, `mipmood`), each value one CamelCase word, so recipes and Power Search match whole values: `overlap(seed field "mipgenre", field "mipgenre") > 0` keeps Country Pop (`CountryPop`) apart from Pop. Removing a row clears the tag at the next export. Cache only; files untouched.

**Baseline rating** (Advanced, optional) — unrated library tracks get a set rating when they start playing, before APC adjusts it. Needs Ratings Light.

## Other

* **Auto Sleep** — between set hours, lowers the volume a step per track and sets Lyrion's sleep timer; per player.
* **Alarms** — MIPster can be an alarm source; it starts from the queue, or a random track.

## Credits and licence

Descends from **SugarCube** by Charles Parker (Spicefly), continued by **AF-1**. Thanks to **HB64**. GNU GPL v3, see [LICENSE](LICENSE).
