# Sitcom Shuffle — Stremio Addon

A self-hosted [Stremio](https://www.stremio.com/) addon that serves a continuously
re-shuffled catalog of episodes from your favorite sitcoms. Point it at a
[Trakt](https://trakt.tv/) list of shows and it builds a "fair shuffle" catalog —
one episode from each show in rotation (round-robin), re-mixed every time you open
it so you keep discovering different episodes instead of seeing the same few.

## How it works

1. **Data fetch (slow, scheduled).** A cron job (`fetchAndShuffle`) reads the shows
   from your Trakt list, pulls every episode via the Trakt API, enriches them with
   poster/background art and per-episode stills/overview/runtime/rating from TMDB (Hebrew names/overviews
   are preferred for Israeli shows and only fill gaps for the rest), and stores the result in `~/data/episodes.json`.
   Runs every 6 hours by default.
2. **Shuffle (fast, on demand).** The shuffle is **decoupled** from the fetch. Every
   time the catalog is opened (`skip=0`), a new order is dealt from per-show decks
   (see below), so the top of the list shows episodes you haven't seen yet. Scrolling further (`skip>0`) reads
   from a cached order so pagination stays consistent during a single scroll.

### Two ways to watch

The addon ships **two catalogs**:

- **Shuffled Sitcom Episodes** — the original view. Each episode is its own tile;
  pick one at a time. Re-shuffles on every open.
- **Sitcom Shuffle (Binge / Autoplay)** — a single `series` (`scs:binge`) containing
  every shuffled episode as a sequential `S01E01..N` video. Open it once and Stremio
  plays through them with **autoplay** ("next episode" after each). The binge order is
  re-shuffled each time you open the binge catalog, so a fresh mix is a re-open away.
  Binge videos use a `scs:`-prefixed id, so their streams come from this addon's own
  aggregator: it queries the upstream addons listed in `UPSTREAM_ADDONS` (priority
  order) and tags every stream with one `bingeGroup`, so with Stremio's *Play next
  episode* setting on, playback continues hands-free — the top stream of each next
  episode is auto-selected, no source-selection screen between episodes. While one episode plays, the server prefetches
  the next episode's streams and subtitles so slow first lookups don't stall autoplay.

### Fair shuffle algorithm

Episodes are emitted round-robin: each round takes the next episode of every show
(in a randomized show order), so consecutive items come from different shows.

Each show's next episodes come from a **deck** persisted in `~/data/decks.json`
(`dealOrder`): a queue of episodes not yet dealt. Every catalog open deals the
episodes that land on the first page and moves them to the back, so a show repeats
an episode only after all of its episodes were shown. Requests within 2 minutes
(home row, "see all", binge tile) share one deal. Delete `decks.json` to reset.

## Setup

### Requirements

- Node.js >= 18
- A Trakt API app (only its Client ID is used) — https://developer.trakt.tv/apps
- A **public** Trakt list of shows (no OAuth: the Client ID alone reads public lists)
- (Optional) A TMDB API key for poster/background art — https://www.themoviedb.org/settings/api

### Install

```bash
npm install
```

### Environment variables

Create a `.env` file in the project root (or in the home directory — the app checks
the project dir first, then `~/.env`, so config survives redeploys):

| Variable               | Required | Description                                              |
|------------------------|----------|----------------------------------------------------------|
| `TRAKT_USERNAME`       | yes      | Your Trakt username                                       |
| `TRAKT_LIST_SLUG`      | yes      | Slug of the Trakt list of shows to pull from             |
| `TRAKT_CLIENT_ID`      | yes      | Trakt API app Client ID                                  |
| `TMDB_API_KEY`         | no       | TMDB key for poster/background art and episode stills    |
| `CRON_SCHEDULE`        | no       | Cron expression for the data refresh (default `0 */6 * * *`) |
| `PORT`                 | no       | HTTP port (default `3020`)                               |
| `UPSTREAM_ADDONS`      | no       | Comma-separated stream addon base URLs, priority order (default `https://torrentio.strem.fun`; production uses Hebrew Sources + the self-hosted AIOStreams/TorBox manifest) |
| `SUBTITLE_ADDONS`      | no       | Comma-separated subtitle addon base URLs (default OpenSubtitles v3, Wizdom, Ktuvit, K&W-Hub) |
| `MYTRAKT_URL`          | no       | Personal MyTrakt Sync addon URL; enables a catalog-only wrapper at `/mt-<hash>/manifest.json` |


### Run

```bash
npm start
```

On first start, if `~/data/episodes.json` doesn't exist, an initial fetch runs
automatically. After that the cron handles periodic refreshes.

## Install in Stremio

Add the addon by URL:

```
http://<your-host>:<port>/manifest.json
```

## Endpoints

| Path                  | Purpose                                                        |
|-----------------------|---------------------------------------------------------------|
| `/manifest.json`      | Stremio addon manifest                                         |
| `/catalog/...`        | Shuffled episode catalog (re-shuffles on each fresh open)      |
| `/meta/...`           | Episode metadata                                               |
| `/stream/...`         | Streams for binge episodes (aggregated from `UPSTREAM_ADDONS`); empty otherwise |
| `/subtitles/...`      | Subtitles for this addon's items (aggregated from `SUBTITLE_ADDONS`) |
| `/`                   | Health check (used by TV clients)                              |
| `/reshuffle`          | Manually trigger a full Trakt fetch + shuffle (returns count)  |

## Deployment

Deployed on **xCloud** (not Vercel). The app runs under PM2 and serves over HTTP.
Pushing to the `main` branch triggers auto-deploy.

> **Note on persistence:** xCloud/PM2 can drop processes after a server reboot. If
> the catalog stops refreshing with new shows/episodes, verify the cron is actually
> running — see the `xcloud-nodejs-persistence` guidance (PM2 `@reboot` cron +
> ecosystem config). The on-open shuffle works regardless of the cron, but new Trakt
> data only arrives when the fetch runs.

## Project layout

| File / dir       | Role                                                              |
|------------------|------------------------------------------------------------------|
| `server.js`      | **Active app** — Express + stremio-addon-sdk, fetch, shuffle, serve |
| `api/`           | Legacy Vercel serverless implementation (not used on xCloud)     |
| `~/data/`        | Runtime data (`episodes.json`) — outside the repo  |

## License

MIT
