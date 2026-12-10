---
layout: page
title: Privacy policy
eyebrow: Legal
lead: Komiyomi has no servers of its own and does not collect your data.
permalink: /privacy.html
---

> **DRAFT. This is not legal advice.** The project maintainer must review it before relying on it.

_Last updated: DATE_

Komiyomi is a free, open-source Android app for tracking anime and manga. This policy explains what
happens to your data when you use it. In short: **Komiyomi has no servers of its own and does not collect
your data.** The app keeps everything on your device, except what you choose to send to services you
connect yourself.

## What Komiyomi does not do

- It has no account system and no Komiyomi server.
- It has **no analytics, advertising or tracking SDKs**, and **no automatic crash reporting**.
  If the app crashes, it can make a crash log on your device. That log is only shared if you send it yourself.
- It does not sell or share your data with anyone.

## Data stored on your device

Your library, reading and watching history, categories, settings and downloads are stored in the app's
private storage on your phone. Uninstalling the app or clearing its data deletes them.

**Backups** are files you create (by hand or on a schedule) and save in a place you choose. They contain
your library, history, tracking links and settings. Keep them private. Anyone who has a backup file can read it.

## Trackers you connect

Komiyomi can sync your progress with tracking services such as AniList, MyAnimeList, Kitsu, Shikimori,
Bangumi, MangaUpdates, MangaBaka, Simkl, Hikka, and self-hosted servers (Komga, Kavita, Suwayomi, Jellyfin).
None of these are connected by default. When you log in to one:

- You sign in on the tracker's own page (OAuth) or type your login into the app. The app stores only
  the access token or login it needs, on your device.
- The app sends that tracker your list entries, progress, scores and dates, and reads them back.
  It may also read public data such as titles, covers, recommendations and your friends' activity.
- From then on, that tracker's own privacy policy covers your data there. Log out in the app's tracking
  settings to remove the stored token. To delete data held by the tracker, ask that tracker.

Some features fetch public metadata without logging in, for example AniList (search, discovery,
calendars) or Jikan (an unofficial MyAnimeList API). These requests show the service your IP address
and what you looked up, like visiting their website would.

## Optional sync

If you turn on sync, your library data is uploaded to the service you choose: your own Google Drive
(using Google sign-in) or a SyncYomi server you run or pick. Komiyomi does not see this data. That
service's privacy terms apply.

## Extensions and sources

Komiyomi **comes with no content sources**. If you install third-party extensions, they come from
repositories you add yourself, and they connect to websites run by other people. Those websites
see your IP address and requests and may set cookies. Komiyomi does not control them. Their own
policies apply, and you install extensions at your own risk.

## Other network requests

- **Update check:** the app asks GitHub (`api.github.com`) whether a new Komiyomi release exists.
  GitHub sees your IP address, as with any visit to GitHub. See GitHub's privacy statement.
- **AniSkip** (off by default): if you turn it on in player settings, the app sends the anime's
  MyAnimeList ID and episode number to the AniSkip API to get intro and outro skip times.

## Permissions

The app asks for Android permissions such as storage (downloads and backups), notifications (updates,
downloads) and network access. They are used only for the features above.

## Children

Komiyomi is not made for children under 13 and does not knowingly collect data from them.

## Changes

Changes to this policy are posted on this page, with a new "Last updated" date. Older versions can be
seen in the history of the [website's repository](https://github.com/komiyomi-app/komiyomi-app.github.io).

## Contact

Email [komiyomiapp@gmail.com](mailto:komiyomiapp@gmail.com), or see the [contact page](contact.html).
