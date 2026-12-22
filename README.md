# YouTube Withdrawal

A deliberate viewing layer on top of [TubeArchivist](https://github.com/tubearchivist/tubearchivist).

TubeArchivist passively downloads everything from every channel you follow. YouTube Withdrawal sits in front of it and adds a choice: you browse what's waiting in the queue, and decide what you actually want. Videos are only downloaded when you request them.

---

## How it works

TubeArchivist remains the engine. It handles subscriptions, downloading, storage, and indexing. YouTube Withdrawal is a control layer that talks to the TubeArchivist API:

```
Your browser
    │
    ▼
YouTube Withdrawal   ← browse, request, configure
    │  (TA API)
    ▼
TubeArchivist        ← downloads, stores, indexes
    │
    ▼
Your media library   (Jellyfin, Plex, etc.)
```

There is no separate database. No duplicate download logic. The nine JSON files in `data/` store only what TA's API cannot — your favorites, channel categories, requested, deleted and kept videos, auto-download settings, stats, app preferences, and which videos have been marked watched on YouTube.

---

## Features

- **Home feed** — pending videos from favorited channels, newest first, filtered to regular videos only (no shorts or streams)
- **Navigation** — Home, Channels, Categories, Videos, Queue and Downloads are all top-level tabs (a bottom bar on narrow screens), plus a Watch link if one is set
- **Categories** — group channels into your own categories (one per channel); a Categories page shows every channel grouped under its category, and Home and All Videos show a section per category with every video, and a ☰ table of contents to jump between them
- **Channel browser** — all TubeArchivist subscriptions with pending counts, sortable by name, pending count, or favorites-first
- **Channel detail** — tabs for pending, downloaded, and ignored videos; per-channel controls to request all, ignore all, restore ignored, subscribe/unsubscribe, favorite, and enable auto-download
- **Subscribe from the app** — search by channel URL, @handle, or YouTube channel ID; resolves the channel via yt-dlp without leaving the app
- **Video request** — click Request on any pending video to queue it for immediate download in TubeArchivist
- **Video detail** — full info page for any video, whether pending or already downloaded
- **Queue** — what you've requested that hasn't finished downloading yet; paste a link to request a single video from any channel, followed or not
- **Downloads** — your full downloaded library with Jellyfin watch-progress bars
- **Auto-download** — per-channel toggle that automatically requests every new pending video from that channel
- **Settings** — directly controls TubeArchivist configuration via its API: subtitles, SponsorBlock, download format, comments, speed limits, subscription scan schedule, videos indexed per scan, and more
- **Backlog cleanup** — bulk-ignore videos older than a chosen age, or purge all pending shorts and streams
- **Hide watched / downloaded** — switches on Home, Downloads, and channel Downloaded tabs to hide watched videos everywhere, or downloaded videos from Home; saved as a preference, not per visit
- **Light / dark / system theme** — stored in the browser; no server-side account needed

---

## Requirements

- [TubeArchivist](https://github.com/tubearchivist/tubearchivist) running and accessible via HTTP
- Docker and Docker Compose
- Optional: [Jellyfin](https://jellyfin.org/) with the [TubeArchivist Metadata plugin](https://github.com/tubearchivist/tubearchivist-jf) for watch-progress bars

---

## Deployment

### Option A — Same Docker host as TubeArchivist (recommended)

Join TubeArchivist's Docker network so the two containers communicate over the internal hostname `tubearchivist`, with no ports exposed between them.

Create a directory for the app and add a `compose.yaml`:

```yaml
services:
  youtube-withdrawal:
    image: ghcr.io/tbearlarsen/youtube-withdrawal:latest
    container_name: youtube-withdrawal
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      - TA_URL=http://tubearchivist:8000
      - TA_API_KEY=${TA_API_KEY}
    volumes:
      - ./data:/app/data
    networks:
      - tubearchivist_default

networks:
  tubearchivist_default:
    external: true
```

Create a `.env` file alongside it:

```
TA_API_KEY=your_api_key_here
```

Start it:

```bash
docker compose up -d
```

Access the app at `http://your-host:8080`.

> The network name `tubearchivist_default` assumes TubeArchivist was started with Docker Compose from a directory named `tubearchivist`. If it differs, run `docker network ls` to find the correct name and update the `networks` section accordingly.

---

### Option B — TubeArchivist on a different host or network

Set `TA_URL` to TubeArchivist's externally reachable address. The `networks` section is not needed.

```yaml
services:
  youtube-withdrawal:
    image: ghcr.io/tbearlarsen/youtube-withdrawal:latest
    container_name: youtube-withdrawal
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      - TA_URL=http://192.168.1.50:8001
      - TA_API_KEY=${TA_API_KEY}
    volumes:
      - ./data:/app/data
```

---

### Build from source

```bash
git clone https://github.com/tbearlarsen/youtube-withdrawal.git
cd youtube-withdrawal
cp .env.example .env
# Edit .env and set TA_API_KEY (and optionally TA_URL)
docker compose up -d --build
```

---

## Configuration

### Environment variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `TA_API_KEY` | Yes | — | TubeArchivist API key. Find it in TubeArchivist → Settings → User. |
| `TA_URL` | No | `http://tubearchivist:8000` | URL used by the app server to reach TubeArchivist (server-to-server). |
| `HERMES_EVENTS_URL` / `HERMES_EVENTS_TOKEN` | No | — | Hermes webhook and its token for YouTube history sync alerts. Unset = no alerts. |
| `TA_PUBLIC_URL` | No | same as `TA_URL` | Browser-facing URL for the "Open TubeArchivist" link in Settings. Set this when `TA_URL` is a Docker-internal address (e.g. `http://tubearchivist:8000`) that your browser can't reach. |

### In-app settings

Everything else is configured in the app's Settings page. All download and subscription settings are applied directly to TubeArchivist via its API — there is no duplicate configuration layer.

---

## First-time setup

1. Open the app and go to **Settings**.
2. Under **Maintenance → Scan subscriptions**, click **Scan now** to pull in your latest subscriptions and pending videos from TubeArchivist.
3. Go to **Channels** and star the channels you want on your home feed.
4. Optionally set an auto-scan schedule so TubeArchivist picks up new videos on a regular cadence.
5. If you have a large backlog you'd rather ignore, use **Backlog Cleanup → Start Fresh** to bulk-ignore everything older than a chosen age.

---

## Features in depth

### Home feed

Shows pending videos (not yet downloaded) from your favorited channels, sorted by publish date. Capped at 200 videos. Only regular videos are shown — shorts and streams are filtered out so they don't pollute the feed.

Click **Request** on any video to queue it for download. TubeArchivist will pick it up on its next download cycle. **Ignore** dismisses a video immediately; the × on a requested video cancels the request and puts it back to pending (on auto-download channels it ignores it instead, since the auto-download loop would otherwise just request it again). Click a channel name under any video to open that channel.

If you've set up categories, videos are grouped into a section per category, every video shown, with Uncategorized last. The ☰ button (it stays pinned while you scroll) opens a table of contents of the categories with their video counts; pick one to jump to its section. It also switches between **By category** and **One list** (a single newest-first grid). All Videos works the same way.

### Categories

The **Categories** tab shows every subscribed channel grouped under its category (in your category order, Uncategorized last), with channel and pending counts per category. **Manage** on that page is where you add, rename, reorder, and delete categories, and to assign every channel from one list (filter to *Uncategorized only* to sort the rest). A channel's own page also has a category dropdown. Deleting a category leaves its channels uncategorized.

### Channel browser

Lists all channels you're subscribed to in TubeArchivist, with a badge showing how many pending videos each has. Sort options: favorites first, A→Z, Z→A, most pending, fewest pending.

**Subscribing to a new channel**: use the search box at the top of the Channels page. Enter a `@handle`, a full YouTube channel URL, or a raw `UCxxxxxxxx` channel ID. The app resolves the channel via yt-dlp and lets you subscribe without leaving YouTube Withdrawal. The channel appears in TubeArchivist after its next subscription scan.

### Channel detail

Click any channel to see three tabs:

- **Pending** — videos waiting to be downloaded. Request individually or request all at once.
- **Downloaded** — videos already in your library.
- **Ignored** — videos you've dismissed. Restore individually or restore all at once.

Per-channel actions in the header: set category, toggle favorite (shows on home feed), toggle auto-download, ignore all pending, subscribe/unsubscribe.

### Auto-download

When enabled for a channel, YouTube Withdrawal automatically requests every pending video from that channel. This bypasses the manual selection step — useful for channels where you always want everything. Channels with it on show a green download icon next to the favorite star on their card (Channels and Categories pages).

Auto-download is tracked locally in `data/auto_download.json` because TubeArchivist has no per-channel auto-start API. The actual downloading is still done by TubeArchivist; the app just sets each video's status to `priority` in TA's queue.

When you enable auto-download for a channel, all currently pending videos are requested immediately. Every 5 minutes, a background loop also checks for any newly added pending videos.

### Queue

Shows videos you've requested that are still pending or actively downloading. The queue is based on your local `requested.json`, not TubeArchivist's status, to avoid stale reads caused by Elasticsearch indexing lag after a status change.

Videos are removed from the queue automatically once TubeArchivist finishes downloading them (they'll move to **Downloads** instead). You can also remove a video from the queue manually, which restores it to pending status in TubeArchivist.

**Requesting a single video by link**: paste a YouTube video URL (watch, youtu.be, shorts, or live links) at the top of the Queue page. It works for channels you don't follow — TubeArchivist adds it and downloads it with priority. Channel and playlist links are rejected on purpose; this is for one deliberate video at a time. Adding is a background task in TubeArchivist, so the video appears in the queue within a minute rather than instantly.

**Why cancelling a request is a remove-and-re-add:** TubeArchivist marks a requested video with a hidden `auto_start` flag that its API can't clear — setting the status back to `pending` leaves the flag set, and the downloader still picks the video up. So cancelling a request, removing a video from the queue, and restoring an ignored video that had once been requested all delete the queue entry and re-add it as plain pending.

### Downloads

Your full downloaded library, pulled from TubeArchivist's video index. If you use Jellyfin with the TubeArchivist Metadata plugin, watch progress is synced back into TubeArchivist and displayed as a progress bar on each video card.

### Settings

The Settings page is a direct interface to TubeArchivist's configuration API. Changes here take effect in TubeArchivist immediately.

**Download settings** (applied to all channels):

| Setting | Notes |
|---|---|
| SponsorBlock | Fetches and stores segment data alongside each video |
| Auto-delete watched | Removes videos from disk N days after marking watched |
| Subtitles | Language codes (e.g. `en`, `en,de`), source type, and search indexing |
| Comments | Max count to archive and sort order |
| Return YouTube Dislike | Community dislike count via the RYD API |
| Embed metadata | Writes title, channel, date into the video file itself |
| Format string | yt-dlp `-f` value — leave blank for best available |
| Format sort | yt-dlp `--format-sort` value |
| Sleep interval | Seconds between downloads (default: 10) |
| Speed limit | Cap in KB/s |
| Throttle detection | yt-dlp restarts if speed drops below this KB/s |
| Extractor language | Preferred language for metadata extraction |

**Subscription scan** (under Maintenance):

- **Scan now** — triggers an immediate subscription scan in TubeArchivist.
- **Auto-scan schedule** — sets TubeArchivist's native Celery beat schedule for `update_subscribed`. Options from every hour to daily at 3 AM.
- **Videos indexed per scan** — controls how many videos TubeArchivist indexes per channel per scan, separately for videos, shorts, and live streams. Set shorts and streams to 0 to exclude them entirely.

**Backlog cleanup**:

- **Start Fresh** — bulk-ignores all pending videos older than a chosen age (30 days to 1 year). Useful after subscribing to many channels at once.
- **Purge shorts & streams** — ignores all pending shorts and live streams in the queue.

**Watch link**: optionally adds a **Watch** tab to the navigation bar pointing to any URL — useful for linking directly to your Jellyfin or Plex instance.

### YouTube history sync

Optional. Marks every downloaded video as watched in your own YouTube account, so YouTube's history matches what you've archived. TubeArchivist can't do this. Its cookie setting would also run every scan and download as your account, so the cookie stays in this app instead.

1. In a **private** browser window, log into YouTube, open `https://www.youtube.com/robots.txt`, export the youtube.com cookies in Netscape format, then close the window. YouTube rotates cookies in any session that stays open.
2. Save the export as `secrets/youtube-cookies.txt` next to `compose.yaml` (the compose file mounts `./secrets` to `/app/secrets`).

New downloads are marked within about 30 minutes. Videos already in the library are backfilled at about one an hour, 08:00–23:00 (Europe/Copenhagen). This uses `yt-dlp --mark-watched` with a PO token from TubeArchivist's `bgutil-provider`. YouTube's refreshed session cookies are written back into the file after each run. Progress and the last error show under **Settings → YouTube History**. Set `HERMES_EVENTS_*` to get an alert when it starts failing, for example when the cookie expires. Delete the cookie file to turn the feature off.

YouTube doesn't offer this officially: yt-dlp sends the same playback pings as YouTube's player. yt-dlp's docs warn that automating a logged-in account carries some risk of the account being flagged, so the pacing is deliberately slow.

---

## Jellyfin integration

If you use Jellyfin with the [TubeArchivist Metadata plugin](https://github.com/tubearchivist/tubearchivist-jf), watch progress can be synced from Jellyfin back into TubeArchivist. YouTube Withdrawal reads this progress and displays it as a thin bar at the bottom of each video card in the Downloads view.

### Setup

1. Install the TubeArchivist Metadata plugin in Jellyfin (Repositories → TubeArchivist).
2. In Jellyfin → Plugins → TubeArchivist → Configure:
   - Set **TubeArchivist URL** and **API key**.
   - Set **JF Usernames To** to your Jellyfin username.
   - Enable **Sync progress from Jellyfin to TubeArchivist**.
   - Add an interval trigger (e.g. hourly) to the **JF → TubeArchivist Progress Sync** task.
3. Run the sync task once manually to import existing progress.

After that, watch progress updates in Jellyfin will propagate to TubeArchivist and appear in YouTube Withdrawal automatically.

---

## Persistent data

The `data/` volume holds nine small JSON files. They require no migration — missing files are created with safe defaults on first write.

| File | Contents |
|---|---|
| `favorites.json` | Ordered list of channel IDs pinned to the home feed |
| `categories.json` | Ordered list of category names and the channel → category assignments |
| `requested.json` | Set of video IDs you've queued for download |
| `deleted.json` | Video IDs you've deleted, so they don't reappear as pending before TA's index catches up |
| `kept.json` | Video IDs you pressed Keep on; they are kept unwatched in TA so its auto-delete leaves them alone |
| `auto_download.json` | List of channel IDs with auto-download enabled |
| `stats.json` | Weekly request counts (keyed by ISO week, e.g. `"2025-W24": 12`) |
| `settings.json` | App-level preferences (`watch_url`, and the `watched_filter` (all/unwatched/watched) and `hide_downloaded` visibility settings) |
| `yt_history.json` | YouTube history sync: which downloaded videos were already marked watched on YouTube, plus pacing/failure state |

All TubeArchivist configuration (download settings, subscription sizes, scan schedule) lives in TubeArchivist itself and is never duplicated here.

---

## Architecture notes

**Why a local requested tracker?** When YouTube Withdrawal sets a video's status to `priority` in TubeArchivist, the change goes into Elasticsearch with a short indexing delay. Immediately reading the video back via the API may still return `pending`. The local `requested.json` provides optimistic UI state — it's reconciled against TubeArchivist's actual pending queue on startup and during queue page loads.

**Why local auto-download tracking?** TubeArchivist has no per-channel auto-start API. The app tracks which channels have it enabled locally and uses TubeArchivist's priority download mechanism to fulfil it. The actual downloading is entirely TubeArchivist's responsibility.

**yt-dlp in the image**: The Docker image ships yt-dlp (downloaded at build time from the latest GitHub release). It is only used for channel resolution when subscribing — to convert a `@handle` or channel URL into a `UCxxxxxxxxx` channel ID. Downloads are always handled by TubeArchivist.

---

## Contributing

Issues and pull requests are welcome. The stack is intentionally minimal — FastAPI, Jinja2, HTMX, Tailwind via CDN. No build step. No JavaScript framework. Adding features that replicate what TubeArchivist already does natively (scheduling, download management, indexing) is out of scope by design.

To run locally:

```bash
git clone https://github.com/tbearlarsen/youtube-withdrawal.git
cd youtube-withdrawal
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Edit .env — set TA_API_KEY and TA_URL
uvicorn app.main:app --reload
```
