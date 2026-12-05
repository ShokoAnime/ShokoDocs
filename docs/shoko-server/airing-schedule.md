---
title: Airing Schedule
description: "The Airing Schedule in Shoko's Web UI: the anime of each season, and when their episodes air, by month, week or day."
---

# Airing Schedule

The Airing Schedule shows what's airing: the anime of each season, and when their episodes air. Open it with
**Schedule** in the top bar, next to **Collection**. It requires Web UI 2.6.1 or later.

The anime and their AniDB air dates come from the AniDB data Shoko already has. Broadcast and streaming times come
from airing schedule providers, which plugins add, and which you set up under
**Settings** → [**Airing Schedule**](/shoko-server/settings/airing-schedule). Shoko Server doesn't ship a provider of
its own, so without one, the views show the AniDB air dates only, by day and without a time.

## Views

The toolbar switches between four views:

- **Season**, the default: the season's anime, split into [sections](#schedule-settings), each as a card with its
  studios, source, episode count and length, overview, tags and the countdown to its next episode. **Missing Files**
  marks a series you have without any files, and with **All Series** picked in the [filters](#filters),
  **In Collection** marks the ones you have. Click the season at the top to open the season browser, every year with
  anime, newest first, and pick another season from it.
- **Month**, **Week** and **Agenda**: the airings of a month, a week, or a list of the days with airings. Each one
  shows its time, poster, series and episode. Badges mark an airing that is on **Now**, one that was **Delayed** or
  **Moved**, an **Advance** screening, a **Rerun** and an **Estimated** time, worked out from a schedule's regular
  slot rather than reported by the provider. **Not on AniDB yet** marks an episode AniDB doesn't list yet.

The arrows step to the previous or next season, month or week, and the button between them goes back to the current
season or today. The season under way is the one the server says it is.

## Filters

**Filters** narrows down what the views show:

| Option | What it does | Default |
| --- | --- | --- |
| **Show** | **My Collection** shows only the series you have; **All Series** every anime Shoko has AniDB data for. | My Collection |
| **Release Type** | Original broadcasts, subtitled or dubbed releases. Only shown when your providers give more than one. | All Releases |
| **Provider** | One provider's airings. Only shown when more than one provider is enabled. | All Providers |
| **Estimates** | Show the airings estimated from a schedule's regular slot. | On |
| **Reruns** | Show the reruns, whether the provider marked them or Shoko detected them. | Off |

The view, the period and the filters are kept in the page's address, so a bookmark opens the same view. **Refresh**,
or <kbd>R</kbd>, reads the schedule again; it also updates by itself when a provider finishes a sweep or an episode
airs.

## Schedule Settings

The cog at the end of the toolbar opens **Schedule Settings**, saved with your Web UI settings:

| Option | What it does | Default |
| --- | --- | --- |
| **Oldest Year** | Seasons of earlier years are left out of the season view. Leave it empty for every year. | Empty |
| **Show Recently Aired** | In the current and previous seasons, a card keeps the episode that just aired for these **Hours**, from 1 to 24, before it moves on to the next one. | Off, 12 hours |
| **Episode Types** | The views show only the airings of these AniDB episode types. | All |
| **Sections** | The season view's sections. Each anime goes to the first section it fits, by **Types**, **Continuing** and **Half Length**. Drag to reorder, add a section, and **Reset to Default** to go back to the server's layout. | The server's layout |

## Related

- [Airing Schedule Settings](/shoko-server/settings/airing-schedule)
- [Collection](/shoko-server/collection)
