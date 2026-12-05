---
title: Airing Schedule Settings
description: "The Airing Schedule settings tab in Shoko's Web UI: the providers broadcast and streaming times come from, and the airing schedule's options."
---

# Airing Schedule

![Shoko Server - Settings - Airing Schedule](/images/shoko-server/shoko-server-settings-airing-schedule.jpg)

The **Airing Schedule** tab chooses the providers Shoko gets broadcast and streaming times from, for the
[Airing Schedule](/shoko-server/airing-schedule). It requires Web UI 2.6.1 or later.

Providers come from plugins: Shoko Server doesn't ship one of its own, so until you install a plugin that brings one,
the tab says *"No airing schedule provider is installed."*

Everything here waits for **Save** at the bottom of the page, except a provider's own settings, which are saved with
their own button.

## Providers

Each provider is listed with its description and whether it's **Active** or **Inactive**:

- **The kinds of airings it fetches:** **Original Broadcasts**, **Subtitled Releases** and **Dubbed Releases**, as far
  as the provider offers them. A provider is active while any of its kinds is on, so turning them all off switches
  it off.
- **Sweep Every (Hours):** for a provider that sweeps through every series it covers, how long after one sweep it
  starts the next.
- **The provider's own settings,** when it has any.

With more than one provider, **Provider Priority** sets their order: drag to reorder. When several providers know an
episode, the first one listed is trusted first.

## General Options

The airing schedule's own options follow under **General Options**, each with its description: how long a chunk of a
sweep may run, whether and after how many months the schedules of finished runs are removed, and how far ahead
(**Airing Soon Window (hours)**) and with which airings the **Refresh Anime Airing Soon** scheduled action looks for
anime to refresh from AniDB.

## Related

- [Airing Schedule](/shoko-server/airing-schedule)
- [Plugin Management](/shoko-server/settings/plugin-management)
- [Scheduled Actions](/shoko-server/settings/scheduled-actions)
