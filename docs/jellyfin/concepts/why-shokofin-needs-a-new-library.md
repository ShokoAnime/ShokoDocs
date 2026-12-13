---
title: Why Shokofin Needs a New Library | Jellyfin
description: What Shokofin does to a Jellyfin library it takes over, what Jellyfin throws away when it does, and why you should create a new library for it instead of enabling it on one you already have.
---

# Why Shokofin Needs a New Library

Create a new library for Shokofin, even if you already have a Jellyfin library for the same anime folders. Enabling
Shokofin on an existing library doesn't add Shoko's metadata to it. Shokofin takes the library over, and with the
[Virtual File System (VFS)](/jellyfin/concepts/virtual-file-system), the default, Jellyfin deletes every entry the
library had and builds it again from scratch.

## When Shokofin Takes Over a Library

Shokofin manages every **Shows**, **Movies** or **Mixed Movies and Shows** library that has **Shoko** enabled under
**Metadata Downloaders**. Ticking that box on an existing library is enough: on the next scan, Shokofin sets the
library up as its own.

From then on:

- Shokofin decides what each file is, using what Shoko Server knows, not the file and folder names.
- Files Shoko hasn't recognized are left out of the library.
- Titles, descriptions, images, tags and the rest come from Shoko, replacing what the library had.

## What the VFS Does to the Library

With the VFS, Shokofin removes the library's media folders and puts the library's VFS folder in their place (see
[How a VFS Library Works](/jellyfin/concepts/virtual-file-system#how-a-vfs-library-works)). To Jellyfin, every file
the library had is now gone, and a different set of files has appeared. It deletes every existing entry and adds the
files from the VFS as new ones.

Everything Jellyfin kept for the old entries is deleted with them:

- **Trickplay images**, unless they were saved next to your media. Trickplay that Jellyfin kept in its own data
  directory and database is gone.
- **Media segments**, such as intros, credits and recaps that a media segment provider detected. Jellyfin stores them
  in its database for each entry.
- **Chapters and chapter images** that Jellyfin extracted from the files.
- **Watch state, favourites and ratings** that are tied to the old entries rather than to the IDs Shokofin gives them.
- **Anything you edited by hand** on the old entries, such as titles or images.

Jellyfin then has to extract trickplay, chapters and media segments again for every file, and on a large collection
that reads every file in full and can take a very long time.

Without the VFS (the **Legacy Filtering** modes), the media folders stay in the library, so fewer entries are
replaced. Shokofin still hides every file Shoko hasn't recognized and replaces the metadata of the rest, so the
library won't look like it did either.

## Create a New Library Instead

1. Leave your existing library as it is, with **Shoko** disabled under **Metadata Downloaders**.
2. Create a new library for the same folders, as described in [Creating a Library](/jellyfin/quick-start#creating-a-library).
   Enable **Saving Trickplay Images Next to Media** in it, so its trickplay survives a later rebuild.
3. Once the new library looks right, delete the old one if you no longer need it.

Jellyfin allows two libraries to share folders, so both can exist while you compare them.

## See Also

- [Quick Start: Creating a Library](/jellyfin/quick-start#creating-a-library)
- [The Virtual File System](/jellyfin/concepts/virtual-file-system)
- [Re-create a Library Safely](/jellyfin/how-to/re-create-a-library-safely)
