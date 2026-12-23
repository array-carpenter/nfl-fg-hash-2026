# nfl-fg-hash-2026

The hash mark for every NFL field goal try in 2026, Weeks 1-15: 931 kicks, labeled from NFL Pro film.
nflfastR play-by-play has no hash column, so this fills it in. Made for
[Merry Data Viz-Mas](https://thespade.substack.com/p/merry-data-viz-mas) on The Spade.

```r
hash <- read.csv("https://raw.githubusercontent.com/array-carpenter/nfl-fg-hash-2026/main/fg_hash_2026.csv")
pbp <- nflreadr::load_pbp(2026) |>
  dplyr::left_join(hash[c("game_id", "play_id", "hash")], by = c("game_id", "play_id"))
```

```python
import pandas as pd
hash_marks = pd.read_csv("https://raw.githubusercontent.com/array-carpenter/nfl-fg-hash-2026/main/fg_hash_2026.csv")
```

## Columns

| column | notes |
|---|---|
| `game_id`, `play_id` | nflverse ids, join straight to nflfastR |
| `old_game_id` | NFL game id |
| `season`, `week` | regular season |
| `posteam`, `defteam` | kicking team and defense, nflverse abbreviations |
| `kicker_player_id`, `kicker_player_name` | gsis id and short name |
| `kick_distance` | yards |
| `field_goal_result` | `made`, `missed` or `blocked` |
| `fair_catch_kick` | 1 for Will Reichard's 71-yard fair catch kick in Week 11, which has no snap |
| `hash` | `L`, `M` or `R`, from the kicker's point of view |

## Totals

Blocks and the fair catch kick left out, 914 kicks:

| hash | made | missed |
|---|---|---|
| L | 358 | 49 |
| M | 89 | 13 |
| R | 344 | 61 |

## Notes

- `M` is any spot between the two rows of hash marks.
- The post was written before the Week 15 Monday night game (NE at KC) was labeled. Those six kicks are
  in here, so left-hash misses are 49 instead of the 48 in the post.
- Everything except `hash` and `fair_catch_kick` comes from nflverse play-by-play.
