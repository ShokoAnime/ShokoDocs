---
title: Upgrade Jellyfin | Jellyfin
description: Upgrade Jellyfin with Shokofin installed, for example from 10.11 to 12, without Jellyfin emptying your Shokofin libraries along the way.
---

# Upgrade Jellyfin

Each Shokofin release has a separate build for each Jellyfin version, so upgrading Jellyfin also means upgrading
Shokofin. This guide does both in order and keeps Jellyfin from scanning your libraries until Shokofin is back and
connected.

## Before You Start

- **Check that Shokofin supports the new version.** The
  [compatibility table](/jellyfin/installing-shokofin#taking-the-first-step) lists which Jellyfin versions each release
  works with.
- **You don't need to uninstall Shokofin first.** Jellyfin's release notes may suggest removing third-party plugins
  before a major upgrade. Shokofin can stay installed: the old build may show as **Malfunctioned** on the new version
  until you upgrade it. If the catalog won't offer the new build, uninstall Shokofin, restart, and install it fresh.
  Keep the scan triggers removed until you've reconnected.
- **Have your Shoko username and password at hand.** You'll sign in again at the end.
- **No library scans until the last step.** A scan while Shokofin is still the old build or not yet connected can
  remove items from your Shokofin libraries. That includes scans started by a trigger and by the **Scan All Libraries** button.

## In Jellyfin: Pause Library Scans

1. Open **Dashboard** → **Scheduled Tasks** and open **Scan Media Library**, the task the **Scan All Libraries**
   button starts.
2. Write down its triggers, then remove them all.

## Upgrade Jellyfin and Shokofin

1. **Upgrade Jellyfin** the way you installed it, then restart Jellyfin.
2. **Upgrade Shokofin.** Open **Dashboard** → **Plugins**. The plugin catalog now offers the Shokofin build for the
   new Jellyfin version. Install it, then restart Jellyfin again.

## In Shokofin: Reconnect

1. In the Shokofin settings, under [Connecting to Shoko Server](/jellyfin/configuring-shokofin#connecting-to-shoko-server),
   click **Disconnect**.
2. Enter your Shoko **Username** and **Password** again, then click **Connect**.

## In Jellyfin: Resume Library Scans

1. Open **Dashboard** → **Scheduled Tasks** → **Scan Media Library**.
2. Add back the triggers you wrote down.

## Check That It Worked

- **Dashboard** → **Plugins** lists Shoko as active, with a version that supports your Jellyfin version.
- The Shokofin settings show the connected Shoko Server version.
- Your Shokofin libraries still show their shows and movies after the next scan.

## If It Didn't Work

- A library is empty after the scan →
  [Troubleshooting: the new library is empty](/jellyfin/troubleshooting#the-new-library-is-empty).
- Shokofin's SignalR connection is off →
  [Troubleshooting: SignalR is disabled after a restart](/jellyfin/troubleshooting#signalr-is-disabled-after-a-restart).

## Related

- [Installing Shokofin](/jellyfin/installing-shokofin)
- [Scheduled Tasks](/jellyfin/scheduled-tasks)
