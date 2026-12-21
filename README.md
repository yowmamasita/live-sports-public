# Live Sports M3U Server

Multi-source live sports streaming server that aggregates channels from multiple providers, health-checks them, and serves an M3U playlist with a streaming HLS proxy — designed for Apple TV (UHF app) and Stremio.

![Dashboard](https://raw.githubusercontent.com/yowmamasita/live-sports-public/main/screenshot.png)

## How it works

1. **Fetches channels** from all sources on startup and every 30 minutes
2. **Gets DaddyLive tickets** — since December 2026 DaddyLive's player only plays after a Cloudflare Turnstile check, so each channel needs a ticket redeemed with a Turnstile token (see `DL_TURNSTILE_URL` below). A ticket lasts 12 hours and is kept across restarts. DaddyLive channels are listed without a health check and fetched only when you start one, because its edge refuses an IP that pulls tokens for many channels at once
3. **Health-checks** every channel — DaddyLive channels get a lightweight playlist validation; other sources have the first 512 KB of a live segment probed with `ffprobe` to verify video + audio
4. **Serves an M3U playlist** with only working channels at `/playlist.m3u`
5. **Streams HLS** through a proxy that rewrites playlist URLs to relative paths, forwards byte-range requests, and preserves upstream `Content-Type` — works behind reverse proxies and tunnels without configuration

## Docker

Pre-built multi-arch images (`amd64`, `arm64`, `arm/v7`) are available on GHCR:

```bash
docker run -d -p 8765:8765 ghcr.io/yowmamasita/live-sports:latest
```

Or with Docker Compose:

```yaml
services:
  live-sports:
    image: ghcr.io/yowmamasita/live-sports:latest
    ports:
      - "8765:8765"
    environment:
      # Address your players will use to reach this server
      - BASE_URL=http://192.168.1.10:8765
    restart: unless-stopped
```

> **Set `BASE_URL` when running in Docker.** Auto-detection finds the
> container's own address (e.g. `172.17.0.2`), so without it `/playlist.m3u`
> hands your player URLs it cannot connect to.

Images are automatically built and pushed on every commit to `main`.

### Environment Variables

| Variable | Description |
|----------|-------------|
| `BASE_URL` | Override the base URL used in M3U playlist entries (e.g. `http://myserver:8765`). Without this, the server auto-detects its LAN IP. Set this when running in Docker, behind a reverse proxy, or when accessing via a hostname. No trailing slash. |
| `DL_TURNSTILE_URL` | A Cloudflare Turnstile solver for DaddyLive. The server POSTs `{"url", "sitekey", "action"}` as JSON and expects `{"token": "..."}` back. Without it DaddyLive channels are left out of the playlist (every other source works as before) and `/healthz` says why. The solver has to answer within about two minutes; a headless browser that renders the widget, as in the [Turnstile docs](https://developers.cloudflare.com/turnstile/get-started/client-side-rendering/), is enough. |
| `DL_STARTS_PER_WINDOW` | How many new DaddyLive channels may start within 10 minutes (default 4). Starting more gets a 429 with `Retry-After`, so a script walking the playlist cannot get your IP refused by DaddyLive. A channel already playing is unaffected. |

DaddyLive needs the `curl_cffi` and `cryptography` packages, which the `amd64` and `arm64`
images include. The `arm/v7` image has no DaddyLive.

Only the playlist entries need this. Segment and key URLs are rewritten as
relative paths, so once a player has loaded a channel the rest of the stream
follows whatever hostname, port, or scheme it arrived on — a tunnel, a LAN IP,
and a public domain all work against the same server without reconfiguration.

## Local Setup

### Requirements

- Python 3.10+
- `aiohttp`
- `ffprobe` (part of ffmpeg)

### Run

```bash
pip install -r requirements.txt
python3 server.py
```

### Options

```
--port PORT              Server port (default: 8765)
--host HOST              Bind address (default: 0.0.0.0)
--check-interval SECS    Health check interval (default: 180)
```

## Endpoints

| Endpoint | Description |
|----------|-------------|
| `/` | Web UI with status dashboard |
| `/playlist.m3u` | M3U playlist (only alive channels) |
| `/stream/{channel_id}` | HLS proxy for a specific channel |
| `/proxy/seg.m3u8` | Proxied playlist segments |
| `/proxy/seg.ts` | Proxied video segments |
| `/api/channels` | JSON API with all channels and status |
| `/manifest.json` | Stremio addon manifest |
| `/catalog/tv/all.json` | Stremio catalog (all alive channels) |
| `/catalog/tv/all/genre={Genre}.json` | Stremio catalog filtered by genre |
| `/meta/tv/{id}.json` | Stremio channel metadata |
| `/stream/tv/{id}.json` | Stremio stream info |
| `/poster/{name}.svg` | Dynamic SVG poster for Stremio catalog |

The `/proxy/*` endpoints are referenced by rewritten playlists — you don't call
them directly, but they must be reachable by your player.

## Player compatibility

The proxy is transparent about what it passes through, which matters for
players built on ffmpeg (mpv, VLC, Kodi, Stremio) and for Apple's native HLS
stack:

- **Range requests** are forwarded and `206 Partial Content` is returned
  intact, so byte-range playlists (`#EXT-X-BYTERANGE`) and fMP4/CMAF sources
  play. ffmpeg-based players send `Range` on essentially every request.
- **Content types** are preserved end to end — AES-128 keys, fMP4 init
  segments, and WebVTT subtitles keep their own types instead of being
  mislabelled as MPEG-TS.
- **AES-128 encrypted streams** work; `#EXT-X-KEY` URIs are rewritten through
  the proxy along with the segments.
- **Slow upstreams** are tolerated. Segment transfers are bounded by how long
  the source stays silent, not by total duration, so a large segment arriving
  over a slow link is not aborted part-way.

## Performance

Segments are relayed to the player as they arrive rather than being downloaded
in full first. Measured with mpv against a rate-limited origin serving real
H.264/AAC HLS, against the previous buffering implementation:

| | before | after |
|---|---|---|
| Time to first frame | 2429 ms | 371 ms |
| Buffer held during playback (floor) | 8.2 s | 15.2 s |
| Dropped frames / stalls | 0 | 0 |

Because segments are relayed in small chunks, memory use no longer scales with
segment size, and the server stops blocking itself while relaying — which is
what keeps playback smooth when several people are watching at once.

Health checking is the other source of load. Each cycle probes only the first
512 KB of a segment per channel instead of downloading it whole, which keeps
scanning a few hundred channels from competing with live viewers for bandwidth.
Raise `--check-interval` to reduce it further.

## Categories

Channels are organized into groups for IPTV player navigation:

- `Live: Soccer`, `Live: Baseball`, etc. — active event streams
- `Sports: Tennis`, `Sports: Basketball`, etc. — sport-specific 24/7 networks
- `Sports` — general sports networks (ESPN, Sky Sports, beIN, DAZN, etc.)
- `TV: United States`, `TV: Germany`, etc. — TV channels by country

## Stremio

Install as a Stremio addon from the dashboard or manually:

```
http://<server-ip>:8765/manifest.json
```

Each channel gets a dynamically generated SVG poster in the Stremio catalog.

## Apple TV

Use the [UHF](https://apps.apple.com/app/uhf-iptv-player/id6502846354) app. Add the playlist URL:

```
http://<server-ip>:8765/playlist.m3u
```
