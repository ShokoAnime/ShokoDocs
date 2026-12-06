---
title: Running Shoko Server
description: Information on how to setup Shoko Server after it has been installed.
editLink: true
---

# Running Shoko Server

With Shoko Server installed, the next step is to configure it. First, you'll need to ensure that Shoko Server is
running.

Windows users, check your system tray for the Shoko icon. If it's not visible, simply launch Shoko Server. Docker
users will need to execute a command to start the container. While the exact command may vary depending on your ]
setup, it should resemble something like this:

```sh [Example Command]
docker run -d --name shokoserver --restart unless-stopped -p 8111:8111 -v "$HOME/.shoko:/home/shoko/.shoko" -v "/path/to/anime:/mnt/anime" -v "/path/to/import:/mnt/import" -e PUID=$UID -e PGID=$GID ghcr.io/shokoanime/server:latest
```

With Shoko Server running, open your browser and navigate to http://localhost:8111/ to access the Web UI. If Shoko
Server is running on a different computer, replace localhost with the IP address of the computer hosting Shoko Server.

:::warning Accessing Shoko Over The Internet
While it is possible to access Shoko over the internet, we strongly advise against it. Shoko Server was not originally
designed with this feature in mind and could expose you to potential security risks. Although we are working on
making this feature safer, we recommend avoiding it for now. If you need to access Shoko outside of your local
network, consider using a VPN.
:::

If you successfully connected to your running instance of Shoko Server and the Web UI was installed correctly, you
should see the following screen. If you encounter an error, please retrace your steps and ensure everything was setup
properly. If you still can't get it to work, feel free to ask for help on our Discord server.

![Shoko Server - First Run - Welcome](/images/shoko-server/shoko-server-first-run-welcome.jpg)

On the first run, a default background image is displayed on the login screen. However, once you start building your
collection, the background image will be pulled from images associated with the series in your collection.

## Local Account

![Shoko Server - First Run - Local Account](/images/shoko-server/shoko-server-first-run-local-account.jpg)

You'll need to create an account to use Shoko. This account allows Shoko to manage links to all supported metadata
sites, enabling synchronization of watch states and collection status.

There are no specific password requirements for your local account. However, we strongly recommend saving your login
information. If you do forget your password, refer to the
[Frequently Asked Questions](/faq#reset-your-password) page for instructions on how to reset it with a
`password-reset.json` file.

## AniDB Account

![Shoko Server - First Run - AniDB Account](/images/shoko-server/shoko-server-first-run-anidb-account.jpg)

Shoko uses AniDB to compare your file hashes with its extensive database, allowing for quick identification and
addition of series to your collection. To set this up, enter your AniDB username and password, then click the
**Next** button to have Shoko perform a login test.

If the login test fails, double-check your credentials, wait a minute, and try again. Attempting to log in too many
times in quick succession can result in a temporary ban from AniDB.

:::warning AniDB Password Issues
AniDB's API has a known issue with passwords containing non-alphanumeric characters. This is an issue on their end
with no estimated time for a fix. To avoid getting your account temporarily banned, please update your password
to exclude these characters before attempting to login.
:::

### What is AniDB?

AniDB is a **free** and comprehensive anime database and file tracker, heavily utilized by Shoko to provide metadata
for the series and files in your collection. Currently, **AniDB is required** to use Shoko, so you'll need to create
an account if you don't already have one. If you're unfamiliar with how AniDB operates, review their
[AniDB Policies](https://anidb.net/policy) page for more information on what they do with the data sent to them.

## Metadata Sites

![Shoko Server - First Run - Start Server](/images/shoko-server/shoko-server-first-run-metadata-sites.jpg)

Shoko uses multiple metadata sites to gather information and images for the series in your collection. While these
options are mostly self-explanatory, we recommend taking a few minutes to review and configure them according to
your preferences.

:::tip Related Depth
**Related Depth** on the **AniDB** tab decides how far Shoko follows an anime's relations (sequels, prequels, side
stories and so on) when it fetches related anime. It only applies while **Always Download Related Anime** or
**Settings** → **Collection** → **Auto Group Series** is on, and every level means more requests to AniDB. If you're
importing a **large collection**, keep it at its default of **1**. See
[Import a Large Collection](/shoko-server/how-to/import-a-large-collection).
:::

## Plugins

![Shoko Server - First Run - Plugins](/images/shoko-server/shoko-server-first-run-plugins.jpg)

Plugins add metadata sources, release providers and other features to Shoko. This step is optional: you can install
plugins here, before the server is started for the first time, or later from
**Settings** → [**Plugin Management**](/shoko-server/settings/plugin-management). It has the same **Installed**,
**Browse**, **Updates** and **Repositories** sections as that tab.

A plugin installed, updated, enabled or disabled here only takes effect once the server is restarted. Click
**Restart Server** on the step, and once the server is back the wizard returns to it, with your setup so far kept.
When the server can't restart itself, the step offers **Shut Down** instead, so you can start it again by hand.

:::info Web UI 2.6.1
The **Plugins** step requires Web UI 2.6.1 or later. With an older Web UI, **Metadata Sources** goes straight on to
**Start Server**, and plugins are installed from **Settings** once the server has started.
:::

## Start Shoko Server

![Shoko Server - First Run - Start Server](/images/shoko-server/shoko-server-first-run-starting-server.jpg)

With the initial configuration complete, it's time to start Shoko Server. Click the **Start Server** button to begin
the process, which should only take a few minutes.

If the start fails, the status line shows why, and the wizard can't go on. Fix the cause, then restart Shoko Server.
**Server Status** opens the status page with the full message and a way to restart, and **Manage Plugins** lets you
disable, update or uninstall a plugin that failed (both require Web UI 2.6.1 or later). See
[Recover from a Failed Start](/shoko-server/how-to/recover-from-a-failed-start) and
[Setup Mode & Failure Mode](/shoko-server/concepts/setup-mode-and-failure-mode) for what to look at. If you're stuck,
we recommend joining our Discord server for assistance in resolving the issue.

## Managed Folders

![Shoko Server - First Run - Start Server](/images/shoko-server/shoko-server-first-run-import-folders.jpg)

:::info Import Folders
Shoko Server 5.x calls managed folders **import folders**, and uses **Add Import Folder** and **Import Folder Type** in
place of **Add Folder** and **Drop Type**. They work the same way.
:::

Managed folders are the physical locations where your files are stored, and they are critical for Shoko's functionality.
These locations must be consistently accessible and remain online to prevent Shoko from mistakenly removing files from
your collection. While you can use removable or cloud-based media, Shoko is not optimized for these storage types.
Operations like automatic imports or file checks might inadvertently remove items from your collection due to the
nature of these storage solutions.

When setting up a managed folder, you have two options. The first option, **Watch For New Files**, instructs Shoko to
monitor the folder for any new files or changes, automatically importing any newly detected files. The second option
involves using **Drop Folders** to move files from a **Drop Source** to a **Drop Destination**, helping with file
management and organization.

:::tip Best of Both Worlds
You can use both options simultaneously, enabling Shoko to monitor your drop source and automatically
move files upon detecting any changes.
:::

:::info Watching doesn't work everywhere
**Watch For New Files** depends on change notifications from the operating system, which often don't arrive for
network shares or some Docker setups. In that case, have your tools notify Shoko through its API instead. See
[Detecting New Files](/shoko-server/settings/import#detecting-new-files).
:::

To create a new managed folder, select **Add Folder**. Enter your preferred name for the folder and specify its
location by choosing from the available options or entering it manually. Next, select the **Drop Type** and whether to
**Watch For New Files** for this folder. Once done, click the **Save** button to finalize its addition. If you need to
add more folders, make sure to do so before moving on to the next steps.

:::info IP Addresses Allowed
You can use an IP Address in place of a hostname when setting up a managed folder.
:::

## Data Collection

![Shoko Server - First Run - Start Server](/images/shoko-server/shoko-server-first-run-data-collection.jpg)

We prioritize improving our software while respecting your privacy. To achieve this, we use [Sentry](https://sentry.io/),
a third-party service that helps us track errors and monitor performance. This approach allows us to enhance
Shoko's functionality based on real-world usage.

We understand concerns around data privacy and want to be transparent about what we collect. An error report holds
the error itself, where in Shoko it happened, and the log lines leading up to it. Those log lines are what make most
errors fixable, and they can include the paths of your video files, the anime titles in them, and the names of your
Shoko users. When the error happened while Shoko was answering a request, the report also includes the address that
was asked for. That address carries the host you connected to Shoko through: an IP address, or a domain name if you
use one.

We use them only to find and fix the problem in front of us. We don't collect your watch history or build a picture of
your collection, and we don't sell or share reports with anyone. If you'd rather not send any of this, you can turn
error reports off, or send them to a Sentry-compatible server of your own; see
[Set Up Error Reporting & Telemetry](/shoko-server/how-to/set-up-error-reporting-and-telemetry).

:::info Additional Information on Data Collection
If you have any questions or need further clarification regarding our data collection practices, please feel free
to reach out to us on our Discord server. We're committed to transparency and are here to address any concerns
or queries you might have.
:::

## Installation & Setup Complete

![Shoko Server - Dashboard](/images/shoko-server/shoko-server-dashboard.jpg)

If you've made it this far, congratulations, Shoko Server is now successfully set up!

This guide covers the basic requirements for setting up Shoko Server. If you want to customize your experience
further, explore the [Settings](/shoko-server/settings) section under Shoko Server. These settings allow you to
personalize Shoko to suit your preferences and make the most of your collection.

While this guide covers the essentials, there's much more to Shoko Server. Feel free to explore the additional
features at your own pace. They’re designed to enhance your experience and provide greater flexibility with your
media collection.
