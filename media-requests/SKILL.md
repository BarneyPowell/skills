---
name: media-requests
description: Request movies through Radarr using Barney's quality brackets, with safe search/add/download workflow for Hermes profiles.
version: 0.1.0
author: Barney Powell + Grace
license: MIT
platforms: [linux]
metadata:
  hermes:
    tags: [media, radarr, movies, downloads, plex]
    related_skills: [clawarr-suite]
---

# Media Requests

Use this skill when Barney, Ellen, or another trusted user asks a Hermes profile to find, add, download, or check the status of a movie.

The goal is a low-friction conversational workflow:

> “Ada, download The Fabelmans.”

The agent should choose the right Radarr profile, add the movie, trigger a search when clearly requested, then report back in plain English.

## Safety model

Default to careful, not timid.

Allowed when the user explicitly asks to “download”, “get”, “add”, or “grab” a specific movie:

1. Search Radarr/TMDB.
2. Check whether the movie is already in Radarr.
3. Add one unambiguous movie to Radarr.
4. Trigger a Radarr search for that movie.
5. Check Radarr queue/history for progress.

Ask before acting when:

- the title is ambiguous;
- there are multiple plausible remakes/versions;
- the chosen profile is uncertain;
- the request would use the 4K showcase profile and the user did not imply spectacle/remaster quality;
- the user asks for a specific torrent/release rather than normal Radarr selection;
- Radarr would need profile, root-folder, indexer, download-client, import, or quality-definition changes.

Never do without explicit operator approval:

- delete movies or files;
- remove downloads/torrents;
- alter Radarr/Sonarr/Prowlarr profiles, indexers, custom formats, root folders, tags, download clients, or import lists;
- restart containers/services;
- expose API keys, Plex tokens, cookies, `.env` files, or VPN credentials.

## Service configuration

Current Barney media-stack defaults:

```text
Radarr: http://192.168.1.21:7878
Root folder: /mnt/storage/media/movies
```

When possible, read overrides from environment variables first:

```text
RADARR_URL
RADARR_API_KEY
RADARR_ROOT_FOLDER
```

If `RADARR_API_KEY` is not set and the agent is on Barney’s LAN, Radarr commonly exposes `/initialize.json`. It may contain the API key. Use the key only in memory; never print it, write it to files, or include it in chat.

```python
GET {RADARR_URL}/initialize.json
# take apiKey from JSON if present; keep it in memory only
```

For API calls use:

```text
X-Api-Key: <radarr api key>
```

## Barney's movie quality brackets

Prefer profile lookup by **name** rather than hard-coding IDs. Current IDs are included only as hints.

| Intent | Radarr profile | Current ID | Use for |
|---|---|---:|---|
| Nostalgia / low-stakes | `Grace 720p Nostalgia 0.7-5GB` | 9 | Pre-1990, cult, old comfort watches, “quality not critical” |
| Standard | `Grace 1080p Standard 1.5-12GB` | 10 | Default for most films, dramas, thrillers, comedies, older non-spectacle films |
| 4K showcase | `Grace 4K Showcase Encoded 6-35GB` | 11 | Big visually impressive blockbusters, spectacle films, classic 4K remasters |
| Compact 1080p | `Grace 1080p Compact 0.7-3GB` | 12 | Only when the user explicitly asks for a small file |

Default profile:

```text
Grace 1080p Standard 1.5-12GB
```

The Grace profiles intentionally exclude:

- CAM / TELESYNC / TELECINE / WORKPRINT / DVDSCR;
- HDTV variants;
- Remux-1080p;
- Remux-2160p;
- BR-DISK / raw Blu-ray.

## Profile choice rules

Use `Grace 1080p Standard 1.5-12GB` unless there is a clear reason not to.

Examples:

- `The Fabelmans` → `Grace 1080p Standard 1.5-12GB`
- `Split Second`, `Dark City`, old nostalgia picks → `Grace 720p Nostalgia 0.7-5GB`
- `Dune`, `Blade Runner 2049`, visually rich remasters → ask or choose `Grace 4K Showcase Encoded 6-35GB` if the user’s wording implies spectacle/4K quality
- “small copy of X” → `Grace 1080p Compact 0.7-3GB`

If unsure between 1080p and 4K, ask one short question.

## Movie workflow

### 1. Check existing Radarr library

```text
GET /api/v3/movie
```

Look for matching `title`, `year`, or `tmdbId`.

If already present:

- if it has a file, report that it is already available;
- if it is missing, optionally trigger a search if the user asked to download/get it;
- do not create duplicates.

### 2. Lookup movie candidates

```text
GET /api/v3/movie/lookup?term=<query>
```

Return only compact candidate details to the user/model:

```json
{
  "title": "The Fabelmans",
  "year": 2022,
  "tmdbId": 804095,
  "imdbId": "tt14208870",
  "runtime": 151,
  "genres": ["Drama"],
  "overview": "short excerpt"
}
```

If the title has common misspellings, try both. Example: users may say `The Fablemans`; Radarr/TMDB title is `The Fabelmans`.

### 3. Resolve profile and root folder

```text
GET /api/v3/qualityprofile
GET /api/v3/rootfolder
```

Find the quality profile by exact name. Use the configured/default root folder unless the user asks otherwise.

### 4. Add movie

Only after the movie is unambiguous.

Payload pattern:

```json
{
  "qualityProfileId": 10,
  "rootFolderPath": "/mnt/storage/media/movies",
  "monitored": true,
  "minimumAvailability": "released",
  "tags": [],
  "addOptions": {
    "searchForMovie": true
  }
}
```

Use the full object returned by `/api/v3/movie/lookup`, add/override the fields above, then:

```text
POST /api/v3/movie
```

If the user asked to “add only”, set `searchForMovie` to `false`. If they asked to “download/get/grab”, set it to `true`.

### 5. Verify queue/history

After add/search, wait a few seconds, then check:

```text
GET /api/v3/queue?page=1&pageSize=100&includeMovie=true&includeUnknownMovieItems=true
GET /api/v3/history/movie?movieId=<id>&page=1&pageSize=10&sortKey=date&sortDirection=descending
```

Report compactly:

- title/year;
- profile used;
- whether a download was queued;
- selected release quality and approximate size when available;
- download client/status;
- any clear rejection or failure reason.

Do not dump full release lists unless the user asks for diagnostics.

## Release-search diagnostics

If Radarr adds the movie but does not queue a download, inspect releases read-only:

```text
GET /api/v3/release?movieId=<id>
```

Summarize:

- how many releases were found;
- top acceptable releases;
- common rejection reasons, e.g. wrong quality, wrong language, too large, not enough seeders, custom-format score below minimum.

Do not manually grab a specific release unless the user explicitly approves that exact release.

## Communication style

For Ellen or casual use, keep it simple:

```text
Found it: The Fabelmans (2022). I’ve added it in standard 1080p and Radarr has queued a BluRay 1080p download in Transmission. I’ll check again if you want progress.
```

If nothing queues:

```text
I added it, but Radarr didn’t queue a download. It found 12 releases, but they were rejected because they were too large or had no seeders. Want me to look for a lower-quality/compact profile?
```

## Current limitations

This skill currently covers **movies via Radarr**. For TV via Sonarr, use the same safety principles but inspect Sonarr profiles before enabling one-step “download show” behaviour.
