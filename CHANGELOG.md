# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **Israeli shows prefer Hebrew episode titles and overviews.** TMDB's Hebrew text used to
  fill gaps only, so an English title from Trakt ("The Big breakthrough") hid the real
  Hebrew one. Shows whose original language is not Hebrew are unchanged.

### Fixed

- **Same few episodes per show kept returning in the first rounds.** Every open drew a
  fresh random order with no memory of what was already shown; with 30 shows the first
  page holds ~3 rounds, so a 10-episode show showed a third of itself on every open and
  repeats were constant. Each show now keeps a persisted deck (`~/data/decks.json`):
  opens deal not-yet-shown episodes first, and a show repeats only after all its
  episodes were dealt. Round-robin is unchanged. Measured on live data over 10 opens:
  page-1 repeats dropped from 244 to 124 (the remainder is small shows cycling, the
  minimum possible) and distinct episodes seen rose from 756 to 876. Requests within
  2 minutes share one deal, so the home row, "see all" and the binge tile agree.

## [26.0.0] - 2026-10-15

**Breaking:** Trakt OAuth is gone. The Trakt list must be public, and only
`TRAKT_CLIENT_ID` (from a new-portal app) is used; `TRAKT_CLIENT_SECRET`,
`TRAKT_ACCESS_TOKEN` and `TRAKT_REFRESH_TOKEN` are ignored.

### Added

- **Binge prefetch.** When a binge episode's streams are requested, the server warms the
  next episode's streams and subtitles in the background (60s timeout). First lookups on
  Telegram/debrid upstreams can take up to ~30s, but upstreams cache them, so autoplay
  finds the next episode's sources instantly.
- **Catalog-only MyTrakt wrapper.** Nuvio cannot disable a single resource of an addon,
  and MyTrakt Sync also registers as a stream/subtitles source (returning nothing). With
  `MYTRAKT_URL` set, the server exposes MyTrakt's manifest with only `catalog`+`meta`
  and 302-redirects every other request to the real addon. The mount path is
  `/mt-<sha256(MYTRAKT_URL)[0..20]>` so the user's Trakt catalogs aren't reachable by
  guessing a fixed path.

### Changed

- Default `SUBTITLE_ADDONS` now also includes K&W-Hub (ktuvit-latest-nuvio), which
  returns Hebrew subtitles from Ktuvit and Wizdom ranked by match to the playing file.
- **Trakt OAuth removed.** Trakt deleted legacy API apps in 2026 and new apps get no
  client secret, so the old access/refresh-token flow died (`session not found`). The
  list is now read as a **public** list with the Client ID only
  (`/users/<TRAKT_USERNAME>/lists/<slug>`). `TRAKT_CLIENT_SECRET`,
  `TRAKT_ACCESS_TOKEN`, `TRAKT_REFRESH_TOKEN` and `~/data/tokens.json` are no longer used.

### Added

- **Subtitles for this addon's items.** Subtitle addons only accept `tt` ids, and Nuvio
  matches them against the item id (`scs:...`), so it never asked them for our episodes
  (Stremio did the same for binge videos) and there were no subtitles at all. The addon
  now declares a `subtitles` resource and aggregates `SUBTITLE_ADDONS` (default
  OpenSubtitles v3, Wizdom, Ktuvit), forwarding `extra` (filename/videoHash) for better
  matching. Streams and subtitles share one upstream fetch helper. Manifest `25.1.0`.
- **Hebrew fallback for Israeli shows.** Where Trakt/TMDB have no English text, episode
  names and overviews come from TMDB in Hebrew (`he-IL`); placeholder names like
  "Episode 5" are replaced by the real title. Shows whose TMDB original language is
  Hebrew are listed under their Hebrew name. English shows are unchanged.
- **Rich episode details (Nuvio / Stremio episode cards).** Episodes now carry a
  thumbnail (TMDB episode still), overview, real air date, runtime and rating, on the
  binge series, the per-episode meta and the catalog tiles (background, description,
  rating). Trakt is queried with `extended=full,episodes` (overviews were always
  empty before) and each season is enriched from TMDB. `runtime`/`rating` are sent
  as strings because Nuvio parses them that way.

- **Hands-free binge: built-in stream aggregation.** Binge episodes now use a
  `scs:`-prefixed video id, so their stream requests route to this addon instead of
  showing every installed addon's list. The addon fetches streams from upstream
  addons itself (`UPSTREAM_ADDONS` env — comma-separated base URLs in priority
  order, default Torrentio), returns them in that order, and tags every stream with
  a constant `behaviorHints.bingeGroup` (`scs-binge`). With Stremio's *Play next
  episode* setting on, the top stream of each next episode is auto-selected — one
  stream click on the first episode, then non-stop playback with no source-selection
  screen. The per-episode catalog still uses raw imdb ids and external addons.

- **Binge / autoplay series.** A second catalog, *Sitcom Shuffle (Binge / Autoplay)*,
  exposes the whole shuffle as a single `series` (`scs:binge`) with every episode as a
  sequential video (`S01E01..N`). Stremio plays them in order and autoplays the next
  episode after each one. Each video keeps its real `imdb:season:episode` id, so
  external stream addons (Torrentio, etc.) resolve playback exactly as before. The
  original per-episode catalog is unchanged and lives alongside it. The binge order is
  re-shuffled every time the binge catalog is opened and cached so the order stays
  stable mid-watch. Addon version bumped to `25.0.0` so Stremio picks up the new catalog.

### Fixed

- Binge streams drop non-playable upstream entries (no `url`/`infoHash`/`ytId`), e.g.
  AIOStreams error rows, so autoplay never picks a message row as the first stream.
- A data fetch that returns 0 episodes (Trakt outage / API change) no longer
  overwrites the stored catalog with an empty one.
- **Haverot (חברות) never appeared in the catalog.** Trakt and TMDB have no IMDB id
  for the show even though IMDB lists it (`tt3046098`), and the catalog filters out
  episodes without an IMDB id. Added a local `IMDB_OVERRIDES` map that fills in
  missing IMDB ids at fetch time; Haverot's 51 episodes now enter the shuffle.
  Same treatment for Prudim (פרודים, `tt4792146`), which was also added to the
  Trakt list via API since its Hebrew-only title makes it hard to find in search.

- **Shuffle felt static — same few episodes always at the top.** The shuffle was
  coupled to the Trakt data fetch, which only runs every 6 hours (and may not run at
  all if the cron isn't persisted), so the stored list stayed frozen between fetches.
  Since Stremio always shows the head of the list, users saw the same 4-5 episodes
  per show on every open. The shuffle is now **decoupled** from the fetch and runs on
  every fresh catalog open (`skip=0`), re-mixing the stored episodes each time.
  Pagination within a single scroll (`skip>0`) reads from a cached order to stay
  consistent. The round-robin "fair shuffle" behavior is unchanged.

### Added

- `README.md` documenting setup, environment variables, endpoints, the shuffle
  algorithm, and xCloud deployment notes.
- `CHANGELOG.md` (this file).

## Notes

This changelog was introduced partway through the project's life. Earlier history is
available in the git log — recent milestones include migrating to `stremio-addon-sdk`
for TV compatibility, catalog pagination via the `skip` extra, and Trakt private-list
support via the `/users/me/` endpoint.
