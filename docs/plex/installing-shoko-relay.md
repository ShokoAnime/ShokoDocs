---
title: Installing Shoko Relay | Plex
description: Install the Shoko Relay plugin and connect it to Plex.
---

# Installing Shoko Relay

This is a plugin for [Shoko](https://shokoanime.com/) that acts as a [Custom Metadata Provider](https://forums.plex.tv/t/announcement-custom-metadata-providers/934384) for Plex. It is a successor to the [ShokoRelay.bundle](https://github.com/natyusha/ShokoRelay.bundle) legacy agent/scanner and mirrors all of its functionality (including the automation scripts). Scanning is much faster and there are many new features included as well. Just like the old bundle this is intended to work with series of all types within a single "TV Shows" library but separate movie library support is included as well. All you need to get started is a populated [Shoko Server](https://shokoanime.com/downloads/shoko-server) (_version 6.0 or newer_) and [Plex Media Server](https://www.plex.tv/media-server-downloads/).

Due to the lack of a custom scanner this plugin leverages a VFS (Virtual File System) to ensure that varied folder structures are supported. This means that your anime can be organised with whatever file or folder structure you want. There is one caveat though. A folder cannot contain more than one AniDB series at a time if you want it to fully support every single type of [local media asset](https://support.plex.tv/articles/200220717-local-media-assets-tv-shows/) (posters, theme songs, etc.). The VFS will be automatically updated when any file changes are detected by Shoko.

## Installation

### Shoko

:::warning
The VFS is created inside each of Shoko's managed folders (that aren't marked exclusively as a "Source") under a subfolder named `!ShokoRelayVFS`.
While Shoko Relay includes an internal ignore rule to block scans of VFS folders during manual and scheduled imports, **Shoko's live file watcher ("Watch For New Files") bypasses plugin ignore rules entirely**.
To stop Shoko Server from scanning the generated links and spawning duplicate file entries, it is highly recommended to add a manual exclusion as a safety net. This covers cases where Shoko Relay isn't loaded or a managed "Destination" folder has "Watch for New Files" enabled.

To achieve this, navigate to Shoko's installation directory and add the following regex entry to `settings-server.json` under `Exclude`:

```json
"Exclude": [
  "[\\\\\\/]!ShokoRelayVFS[\\\\\\/]"
],
```

:::

Installation can be completed via Shoko's WebUI (Recommended) or Manually. Both Methods will be detailed below:

- ##### WebUI (Recommended)
  - Open Shoko's WebUI and navigate to: **Settings > Plugin Management > Repositories**
  - Click **Add Repository** and configure the following:
    - Name: `Shoko Relay`
    - Manifest URL: `https://raw.githubusercontent.com/natyusha/ShokoRelay/master/manifest.json`
  - Go to **Settings > Plugin Management > Browse** and find "Shoko Relay"
  - Click **Install**
- ##### Manual
  - Navigate to Shoko Server's `plugins` directory and create a new subfolder called `ShokoRelay`
  - Extract [the latest release](https://github.com/natyusha/ShokoRelay/releases/latest) into the `plugins/ShokoRelay` directory
  - It may be necessary to create the `plugins` (all lowercase) folder in Shoko's root first
- Restart Shoko Server after finishing either of the above installation methods

#### Setup

- Once the Server has loaded navigate to **Settings** in Shoko's WebUI and click the "Dashboard" button under **Plugins > Shoko Relay**
  - Shoko Relay's dashboard is also available at the following URL: `http(s)://{ShokoHost}:{ShokoPort}/api/plugin/ShokoRelay/dashboard`
- ##### Mandatory:
  - Click the **Generate VFS** button in the "Shoko: VFS" section to initialize your collection
    - First time generation may take several minutes to complete with a large library
  - A report of the run will be written to `reports/shoko-vfs-build.report` inside the plugin's cache directory
    - You can download the report via the dashboard's "Task Reports" section or a toast that will appear on task completion
  - Automatic VFS updates run in the background and everything that triggers them is documented under [VFS Updates](/plex/additional-information#vfs-updates)
- ##### Recommended:
  - Link the plugin to your Plex account via the **Start Plex Auth** button in the "Plex Authentication" panel
    - Once clicked it will change to a **Login** link which will redirect you to `app.plex.tv/auth`
    - From there you can login to Plex as normal using your credentials and then close the tab
    - This will enable: Auto Scanning, Scrobbling (via sync or webhook) and enhanced collection/ratings support
    - Separate Plex accounts and servers are also supported, click the **Plex Accounts** icon once linked to add them
      - The icon is located to the left of the Plex Web button at the top right of the dashboard's "Plex Authentication" panel
  - Configure the **Sync Users** under the **Quick Actions > Watch Sync Menu** (Sync Watched States Menu) to enable webhooks and syncing ([more info](/plex/controlling-shoko-relay#shoko-actions))
    - Note that watched state syncing only works with libraries configured to use the Shoko Relay metadata provider (unless the **Temporary Library Filter** is configured)
    - The other settings in the watched sync menu can also be configured now as desired
- There are additional options available in the "Provider Settings" panel which also contains a **Help** button in the top right
  - Once clicked the help button opens a modal containing more information about some of the more complex options

:::tip
When using symbolic links (**VFS Generation Mode** set to **Symbolic Links**, or **Automatic** on Linux/macOS) over an SMB share, they may not appear depending on the [Samba Configuration](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html). An example entry for `smb.conf` that may help to mitigate this is listed below:

```ini
[global]
    follow symlinks = yes
```

:::

:::details Recommended Shoko Server Configuration

Enable the following options in Shoko to ensure that Plex has at least one source of metadata for everything:

- **Settings > AniDB > Download Options**
  - [x] Creator Images
- **Settings > Metadata > TMDB**
  - **Providers**
    - [x] Series
    - [x] Seasons
    - [x] Episodes
    - [x] Movies
    - [x] Creators
    - [x] Studios
    - [x] Networks
  - Auto-Linker: TMDB
  - [x] Auto Link
  - [x] Auto Link Restricted
  - **TMDB Settings**
    - [x] Auto Download Alternate Ordering
  - [x] Use Own Image Options
  - [x] Download Backdrops
  - [x] Download Posters
  - [x] Download Logos
  - [x] Download Staff Images
  - [x] Download Networks (available in `settings-server.json`)
- **Settings > Collection > Relation Options**
  - [x] Auto Group Series
  - [x] Determine Main Series Using Relation Weighing

:::

### Plex

#### Metadata Agent

- Navigate to **Settings > Metadata Agents**
- Click **Add Provider** in the Metadata Providers header and supply the following URL:
  - `http(s)://{ShokoHost}:{ShokoPort}/api/plugin/ShokoRelay`
  - This can be quickly copied from the **Provider Links** modal by clicking the link button (to the left of the settings help) at the top right of the dashboard's "Provider Settings" panel
- Click **Add Agent** in the Metadata Agents header, name it `Shoko Relay` and select it as the primary provider
- Optional: Under **additional providers** select **Plex NFO Series** then click the **+**
- Under **additional providers** select **Plex Local Media** then click the **+**
- Ensure that the additional provider(s) are above the **Shoko Relay** primary entry and **Save**

#### Library

:::tip
If you previously used the legacy `ShokoRelay.bundle` you can convert your existing libraries to the new agent to maintain watched states, loudness analysis, and video preview thumbnails.
Files that end up with different episode assignments will _not_ migrate cleanly and must be cleaned up manually (this is guaranteed for "Other" type episodes that were in `Season -4`).\
_See the **Legacy Library Conversion** section below for step-by-step instructions._
:::

- The standard Shoko Relay agent setup requires a "TV Shows" type library to be created (or an existing one to be used)
- Under **Add Folders** be sure to only enter the path to `!ShokoRelayVFS` as the directory
- Under **Advanced** simply change the Scanner of the library to **Plex TV Series** and the Agent to **Shoko Relay**
  - You can override Provider Settings on a per-library basis by adding an additional Metadata Provider with `/options/` appended
    - The aforementioned **Provider Links** modal allows copying links which show the full format
    - The format is also described in [Shoko Relay API / Metadata Provider](/plex/shoko-relay-api#metadata-provider)
    - _When adding multiple `/options/` providers in Plex, include `CustomName=<name>` in the options so each provider gets a unique identifier (defaults to `options`)_
    - _Overrides apply to live metadata requests as well as per-library Collection Generation and Critic Rating tasks (once Plex has queried the `/options/` provider at least once)_
- Additionally it is highly recommended to set the following Advanced settings:
  - [x] Use season titles
  - [x] Use local assets
  - Collections: **Hide items which are in collections**
  - Seasons: **Hide for single-season series**

Once all of the desired libraries have been created, return to the Shoko Relay dashboard and click the **Refresh Plex Libraries** (**⟳**) button in the "Plex Authentication" panel. This ensures that said libraries are all discovered before running **Watch Sync** or Plex automations.

::::details Legacy Library Conversion

:::warning
Before making any changes to your legacy Plex libraries, make sure your watched states are backed up to Shoko:

1. Link your Plex account via **Start Plex Auth** (if not already linked), open **Quick Actions > Watch Sync Menu**, and set **Sync Direction** to **Plex → Shoko**.
2. Configure **Sync Users** (plus **User Mappings** if applicable) and **Include Ratings** / **Include Progress** / **Ignore Rewatches** as needed ([more info](/plex/controlling-shoko-relay#shoko-actions)).
3. Enter the legacy library's exact name into **Temporary Library Filter** and click **Dry Run** to verify the matches look right.
4. Once confirmed, re-open the **Watch Sync Menu** and click **Start Sync** to import your watched history via filename matching.

While the conversion steps below are confirmed to work, several users have run into a Plex UI issue where the agent cannot be changed on a legacy library (the exact cause is unknown). If you encounter this problem, it is much faster to create a new Shoko Relay library instead of troubleshooting it. Once the new library is scanned, open the **Watch Sync Menu**, clear **Temporary Library Filter**, and set **Sync Direction** to **Plex ← Shoko** to restore your backed-up watched states.
:::

Due to the VFS only containing links to your media, any mismatched negative-season entries (such as `Season -4` / `Other` or other non-standard types) can be cleaned up directly in Plex without touching your source files:

1. Complete the library setup steps above using your original `ShokoRelay.bundle` library as the base
2. Wait for the initial library scan to finish, then run **Refresh All Metadata** on the converted library
3. Once complete, open the library's **Library** tab in Plex and change the view filter at the top from **TV Shows** to **Seasons**
4. Change the sort order from **By Show** to **By Season** so all remaining negative seasons (e.g. `Season -4`, `Other`, `Season -1`, etc.) are grouped together
5. Multi-select the negative seasons using `Shift+Click`, open the `...` menu, and click **Delete**
   - _This requires **Allow media deletion** to be enabled in Plex under **Settings > Library** and only deletes the VFS links, leaving your physical files untouched_
6. In Plex under **Settings > Troubleshooting**, run **Clean Bundles** and **Optimize Database**
7. Return to the Shoko Relay dashboard and click **Shoko: VFS > Generate** to recreate the deleted VFS links
8. Run **Scan Library Files** for the relevant libraries in Plex to re-import the decoupled entries

::::

:::details Legacy Agent Cleanup

Once you are happy with your new libraries you can safely delete all of the old data left behind from any anime related legacy agents you may have used. To do so simply navigate to your [Plex Media Server data directory](https://support.plex.tv/articles/202915258-where-is-the-plex-media-server-data-directory-located/) and search for the full agent name. You can then delete all of the files and folders found that match the search result. Some example search terms are listed below:

```text
com.plexapp.agents.hama
com.plexapp.agents.shoko
com.plexapp.agents.shokorelay
```

:::
