---
title: Controlling Shoko Relay | Plex
description: Control Shoko Relay's Plex automations, scheduled tasks, and dashboard actions.
---

# Controlling Shoko Relay

After [installing Shoko Relay](/plex/installing-shoko-relay), use the plugin dashboard to control automations and quick actions. It is available in Shoko's WebUI under **Settings > Plugins > Shoko Relay > Dashboard**, or directly at `http(s)://{ShokoHost}:{ShokoPort}/api/plugin/ShokoRelay/dashboard`.

## Automation Controls

### Force Partial Scans

- When **Force Partial Scans** is enabled Plex's HTTP API will be used to scan folders modified by the VFS watcher
- On certain setups this is much more reliable than Plex's default "Scan my library automatically" or "Run a partial scan when changes are detected" implementation
- _Requires Plex authentication **and** should not be used if Plex's auto scanning is enabled_

### Auto Scrobble

- When **Auto Scrobble** is enabled Plex's [webhook](https://support.plex.tv/articles/115002267687-webhooks/) will be used to forward scrobble events to shoko
- This can be enabled in the Plex Web/Desktop App under **Settings > Webhooks**
  - Click **Add Webhook** and enter: `http(s)://{ShokoHost}:{ShokoPort}/api/plugin/ShokoRelay/plex/webhook`
  - This can be quickly copied from the **Provider Links** modal by clicking the link button (to the left of the settings help) at the top right of the dashboard's **Provider Settings**
  - Click **Save Changes** to complete the process
- The webhook respects the **Include Ratings**, **Include Progress**, **Ignore Rewatches**, and **Sync Users** settings in the **Sync Watched States Menu**
  - When **Ignore Rewatches** is enabled, `media.scrobble` webhooks are skipped for episodes already marked watched in Shoko so original watch dates are not overwritten
  - **Sync Users** defaults to "None" and must be configured before the webhook will function
  - For clarity "All" users means both the admin and all users configured under **User Mappings**
- Managed and regular Plex users must be added to **User Mappings** if you wish them to be included (available in the "Watch Sync Menu")
  - **User Mappings** allows scrobbling to specific Shoko users when **Sync Users** is set to **All** or **Mapped**
- _Requires Plex authentication **and** a Plex Pass subscription_

### Scheduling

- **UTC Offset** An input which controls the starting time in UTC for scheduled tasks
- **Plex Int.** An input which will schedule [Generate Collections](#collection-generation), [Apply Critic Ratings](#critic-rating-application), and [Sync Plex Images](#plex-image-sync) every `N` hours
  - These tasks will run on individual series automatically when new episodes are added regardless of the configured interval
  - An interval of 24-hours or above is recommended as Shoko rarely updates this information for old series
  - This will also safely empty any trash in the managed Plex libraries if **Empty Plex Trash Threshold** is configured
  - _Requires Plex authentication_
- **Sync Int.** An input which will schedule watched state syncing from Plex to Shoko every `N` hours
  - This includes ratings (votes) and progress if **Include Ratings** or **Include Progress** are enabled respectively in the **Quick Actions > Watch Sync Menu** (Sync Watched States Menu)
    - The scheduled sync runs from Plex to Shoko while manual syncs support both watched states, ratings, and playback progress in either direction
  - To speed up the process the scheduled watched sync only considers things watched during the scheduled interval +1 hour
    - A full sync may need to be run if Shoko or Plex downtime exceeds the considered time period
  - _Requires Plex authentication_
- **Import Int.** An input which will schedule Shoko to import new or unrecognized files every `N` hours
  - Make sure **Settings > Scheduled Actions > Download Missing Linked Metadata** has no triggers (manual only) if you use this
- The scheduled tasks above can be disabled by setting their configured interval to `0`.
  - If triggers are added or modified directly in Shoko's **Settings > Scheduled Actions**, Shoko Relay treats that action's schedule as trumped which will highlight and disable them
  - The trumped actions (which can only apply to `Plex Int.`, `Sync Int.`, or `Import Int.`) will remain that way until the action is set back to **Manual Only** (no triggers) in Shoko's WebUI.

#### Run Plex Automation Now

The button in the top right of the "Automation Controls" panel will run all three Plex automations sequentially without waiting for the scheduled interval.

## Quick Actions

:::tip
Clicking the magic wand icon next to **Quick Actions** toggles Dry Run mode (fading out when active) for **Generate Collections**, **Apply Critic Ratings**, and **Purge Missing**.
:::

### Collection Generation

- While Plex's Provider Framework assigns items to collections, it does not set their summaries or apply custom sort titles/artwork
  - This enhanced metadata must be injected manually via Plex's HTTP API instead
- Click the **Generate Collections** button in the "Quick Actions" section of the dashboard to start this process
- If **Provider Settings > Advanced > Plex Data Path** is configured this action will also clean up old collection images
- The Shoko group description (when set and resolved via `SHOKO`) or the primary series description will be used as the collection's summary
- Any collections matching keywords defined under **Provider Settings > Advanced > Collection Exclusions** will be ignored and protected from removal or item unassignment
- _Requires Plex authentication_

As a bonus this supports using preferred images configured on the Shoko group (or falling back to the primary series images if configured under "Provider Settings") as the collection images. Custom local posters can also be used by placing them in the configured **Collection Images Path** (default `!CollectionImages`) which supports a per-root folder name or an absolute path. These files are simply named after the Shoko group name (or ID) that you wish them to apply to. If the name of a file matches that of a smart collection the images will be applied to it too. Empty collections (excluding smart collections) will also be removed automatically during collection generation.

Applying a hyphenated suffix to the image that matches Plex's naming conventions for logos or backdrops will allow them to be set as well. Examples will be provided below for applying various local collection images to a group named "Zanarkand" in Shoko:

- `Zanarkand.jpg`
- `Zanarkand-logo.png`
- `Zanarkand-square.jpg`
- `Zanarkand-background.jpg`

### Critic Rating Application

- The Provider Framework fully supports TMDB ratings but there is no support for custom rating sources like AniDB
- To mitigate this the **Apply Critic Ratings** button in the "Quick Actions" section of the dashboard is available
  - This will add generic ratings to every series/episode (when available) in Plex which are what is used when sorting by "Critic Rating" in the UI
- The rating source for this can be configured (or disabled) under **Critic Rating Mode** in the Provider Settings (AniDB, TMDB, or AniList)
- _Requires Plex authentication_

### Plex Image Sync

- An optional Plex automation which syncs the following types of local metadata images back to Shoko and marks them as preferred:
  - Collection Posters in the configured **Collection Images Path**
  - Local posters from the VFS Root of a series (`poster.ext`, `folder.ext` or `show.ext`)
  - Local backdrops from the VFS Root of a series (`art.ext`, `backdrop.ext`, `background.ext` or `fanart.ext`)
  - Local logos from the VFS Root of a series (`clearlogo.ext` or `logo.ext`)
  - Local episode thumbnails from the VFS Root of a series (with the same base filename as the corresponding episode)
  - Plex's auto generated episode thumbnails (skipped if "TMDB Thumbnails" is enabled or a local thumbnail is present)
- This allows Shoko and Plex to share the same local image metadata with a single source of truth
- This will not run during the Plex Metadata Fixup or scheduled Plex Automation Interval unless **Provider Settings > Advanced > Plex Image Sync** is enabled
- _Requires Plex authentication_

### Shoko Actions

- **Run Import** A button which will make shoko rescan all managed folders for new or unrecognized files
- **Watch Sync Menu** A button which opens a modal (Sync Watched States Menu) allowing for watched state syncing (`Plex ➡ Shoko`, `Plex ⬅ Shoko`, or `Plex ⬌ Shoko`)
  - When **Ignore Rewatches** is enabled, `Plex ➡ Shoko` syncs resolve the earliest recorded Plex play timestamp from `/status/sessions/history/all`
    - This applies to unwatched Shoko episodes and also causes `media.scrobble` webhooks to ignore episodes already watched in Shoko
  - There is also a **User Mappings** section available in the modal itself, showing per-Shoko-user inputs and a **Detect Plex Users** picker
    - This includes a raw-string toggle for `ShokoUser,PlexUser1;PIN,PlexUser2|ShokoUser2,PlexUser3` formatting
    - The only time a PIN is needed is when a Plex home user has one set. Shared accounts do not require one.
  - When syncing `Plex ➡ Shoko` the **Temporary Library Filter** can also be used to import watched states from non-Shoko Relay libraries via physical filename matching
  - When syncing `Plex ⬅ Shoko` with **Include Ratings** enabled, both watched and unwatched Plex items are queried so ratings on already-watched episodes can also be updated
    - This makes `Plex ⬅ Shoko` syncs significantly slower on large libraries
  - _Requires Plex authentication_
- **Purge Missing** A button which will remove files that are no longer present from Shoko
  - If **Empty Plex Trash Threshold** is configured under **Provider Settings > Advanced**, this will safely empty the trash for your Plex libraries
  - Unlike the "Remove Missing Files" action in Shoko's WebUI this will remove all traces of the files from the Shoko DB
  - This will also remove files that are in folders which the plugin has told Shoko to ignore
  - Entries will also trigger Shoko's configured **AniDB > MyList Options > Delete Action** when removed
