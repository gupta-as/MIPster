# MIPster

> Guides on tagging, library upkeep and designing filters, recipes and moods: the
> [MIPster Wiki](https://github.com/gupta-as/MIPster/wiki).

A Lyrion Music Server plugin for MusicIP. It exports Lyrion's play history and ratings (and Alternative Play
Count's, if installed) to MusicIP, and keeps Lyrion players queued from MusicIP mixes shaped by filters, recipes,
moods and Power Search.

## Install

1. Lyrion **Settings > Plugins > Additional repositories**: add
   `https://raw.githubusercontent.com/gupta-as/MIPster/main/repo.xml`, Apply, tick **MIPster**, Apply, restart.
2. MIPster settings (Basic): MusicIP host and port (default `localhost:10002`). If Lyrion and MusicIP see the
   music under different paths, set both (e.g. `/music` and `Z:\music`).

## MusicIP server

Tested on MusicIP 1.9 (1.96b); 1.8 offers the same API.

| | Headless server | Mixer (windowed, registered) |
|---|---|---|
| Chain, batches, filters, recipes, moods, export | yes | yes |
| Power Search, Relay, clearing custom tags | no (hidden) | yes |
| Largest mix | 75 tracks | no limit |

MIPster asks the host what it can do and hides what it can't. On 1.8, FLAC keeps only the first value of a
repeated tag. Docker images: [`saysaar/musicip-1.9-headless`](https://hub.docker.com/r/saysaar/musicip-1.9-headless),
[`saysaar/musicip-1.9-gui`](https://hub.docker.com/r/saysaar/musicip-1.9-gui).

Works in Classic, Material and Lyrplay. iPeng and hardware players get the player menu; Power Search is built
in the web pages only.

## Queuing

**Automatic queuing** per player: Off, Chain or Relay. Both add tracks when the player reaches the last one queued;
Lyrion's Don't Stop The Music leaves the player alone while either is on.

* **Chain** — each track comes from a MusicIP mix seeded from the one before, using the player's Filter, Recipe,
  Size, Style, Variety and Reject Size. Style and Variety are sent only without a recipe (MusicIP ignores them
  with one).
* **Relay** — a packet of 3–10 tracks sharing one value with the seed (a genre, composer, artist, decade…), then
  the next line on the player's MIP Relay page. A line that fails is owed and tried first next time; a dead end
  gets one Chain pick. Repeat a line to weight it. Mixer only.
* **Trimming** — every mix is checked against Lyrion: tracks queued, played since the last export, played
  recently, played often or rated low are dropped (each a setting). Chain queues the first survivor, Relay the
  first N, in MusicIP's order.
* **Failures** — if MusicIP returns nothing, is busy or unreachable, the playing track is queued again as an
  audible warning and Live View says why. A refused seed is retried once without it (a random pick from the
  Filter).
* **Batches** — one-off lists from a song or album (context menus) or a MusicIP mood.

## Pages

* **MIP Controls** (Extras, per player) — queuing mode, Filter, Recipe, Start New Chain/Relay, Refresh Pick,
  Mood, Auto Sleep, Mix Settings, Copy to Selected Players.
* **MIP Live View** — current and next track, and every track MusicIP last offered with MIPster's verdict;
  Use as Next Track replaces the queued pick.
* **MIP Power Search** — builds an inline filter (fields, include/exclude, all/any). MusicIP is asked how many
  tracks it leaves before it is saved; it then appears as **(Power Search)** in the Filter list.
* **MIP Relay** — the Relay lines and packet length.

## Export

Play counts, last-played dates and ratings, after each Lyrion scan, at a set time or on demand; the cache is
saved at the end and the Basic page shows the outcome. Lyrion's 0–100 ratings map to MusicIP's 1–5 stars
through five bands (Advanced).

**Custom tags** (Advanced) — Lyrion's genres, contributor roles and CustomTagImporter tags are written to
MusicIP's cache as `mip` + tag (`mipgenre`, `mipmood`), each value one CamelCase word, so recipes and Power
Search match whole values: `overlap(seed field "mipgenre", field "mipgenre") > 0` keeps Country Pop
(`CountryPop`) apart from Pop. Removing a row clears the tag at the next export. Cache only; files untouched.

**Baseline rating** (Advanced, optional) — unrated library tracks get a set rating when they start playing,
before APC adjusts it. Needs Ratings Light.

## Other

* **Auto Sleep** — between set hours, lowers the volume a step per track and sets Lyrion's sleep timer; per
  player.
* **Alarms** — MIPster can be an alarm source; it starts from the queue, or a random track.

## Credits and licence

Descends from **SugarCube** by Charles Parker (Spicefly), continued by **AF-1**. Thanks to **HB64**. GNU GPL v3,
see [LICENSE](LICENSE).
