# ytm-dlp

A Python script for downloading YouTube Music albums and playlists as high-quality audio (AAC in M4A, or Opus) with embedded square artwork. Built on top of [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [ffmpeg](https://ffmpeg.org/).

---

## Features

- Downloads **AAC 256 kbps** (format 141) by default, the highest tier on YouTube Music. AAC 128 kbps (140) and **Opus** (251) are one setting away
- Permanent preferences live in a human-readable **TOML config file**; any setting can be overridden per run with a CLI flag
- Detects whether the URL is an **album** or a **mixed playlist** and handles artwork accordingly
  - **Albums**: one square cover, embedded into every track
  - **Playlists**: each track is matched to its own artwork (see [How artwork works](#how-artwork-works))
- Artwork is always square (never a 16:9 thumbnail), 600×600 by default
- Embeds artwork into `.m4a` with ffmpeg, and into `.opus` with mutagen
- Sets `date` to a four-digit year only (release year, else release date, else upload date) — never a full `20261210`-style date — and `track_number` from the playlist index
- Output names are `03 - Song Title.m4a` for playlists and `Song Title.m4a` for a single video
- **Multi-job** commands: several URLs in one run, each with its own `--dir` / `--ts` / `--cd`
- **Multi-disc** albums via `--cd`
- `--dir` creates nested folders with Yes / No / Modify prompts, and strips characters Windows cannot use
- Skips files that already exist, and re-embeds artwork into any existing file that lacks it
- Thumbnails are downloaded concurrently, with progress shown as each one finishes
- A failure on one file never stops the rest of the album
- Locked files (Windows Defender, the Search indexer) are retried rather than crashing the run
- Ends with a per-file list of any track that did not get artwork and why, and exits non-zero so a retry is easy to spot
- `--dry-run`, `--log`, `--ts`, and `-h` / `--help`

---

## Requirements

### 1. Python 3.10 or later

Download from [python.org](https://www.python.org/downloads/). During installation, check **"Add Python to PATH"**.

```
python --version
```

### 2. yt-dlp (pip package)

Even if you already have the standalone `yt-dlp.exe`, the Python package is required for the script to use the API directly.

```
pip install yt-dlp
```

To update later:
```
pip install -U yt-dlp
```

> Keep this in sync with your standalone exe. Both should report the same version:
> ```
> yt-dlp --version
> python -c "import yt_dlp; print(yt_dlp.version.__version__)"
> ```

### 3. ffmpeg and ffprobe

Both must be in your PATH.

```
winget install Gyan.FFmpeg
```

Verify:
```
ffmpeg -version
ffprobe -version
```

### 4. colorama

```
pip install colorama
```

### 5. mutagen (only for Opus)

Ogg/Opus cannot carry an attached picture the way M4A can, so the script writes the artwork with mutagen instead. Without it, Opus downloads still work but artwork is skipped (with a warning).

```
pip install mutagen
```

### 6. tomli (only on Python 3.10)

Python 3.11 and later read TOML natively. On 3.10, the config file needs:

```
pip install tomli
```

### 7. Deno

yt-dlp uses Deno as a JavaScript runtime to solve YouTube's challenge-based URL encryption. Without it, most audio formats are reported as unavailable.

```
winget install DenoLand.Deno
```

Close and reopen your terminal afterwards, then verify:
```
deno --version
```

### 8. yt-dlp remote challenge solver

Even with Deno installed, yt-dlp needs a solver script downloaded from GitHub. This is done **once** and cached.

Run both commands (they download a short video as a side effect; delete it afterwards):

```
yt-dlp --remote-components ejs:github "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
python -m yt_dlp --remote-components ejs:github "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
```

The first caches the solver for the standalone exe, the second for the pip package. **Both are required.**

### 9. Browser cookies

The script passes your browser's cookies to yt-dlp to authenticate with YouTube Music. You must be logged in to YouTube Music in that browser. Firefox is the default; change it with `browser` in the config or `--browser`.

---

## Installation

1. Place `ytm-dlp.py` somewhere permanent, e.g. `C:\Users\YourName\Scripts\ytm-dlp.py`

2. Add a stub to your PowerShell `$PROFILE`:
   ```powershell
   function ytm-dlp { python "$HOME\Scripts\ytm-dlp.py" @args }
   ```
   Open the profile with:
   ```powershell
   notepad $PROFILE
   ```

3. Open a new terminal, or reload the profile.

4. (Recommended) Create your config file:
   ```
   ytm-dlp --init-config
   ```

---

## Configuration file

Run once to create a fully commented template:

```
ytm-dlp --init-config
```

It is written to `~/.ytm-dlp/config.toml` (on Windows, `C:\Users\YourName\.ytm-dlp\config.toml`). If the file already exists you are asked before it is overwritten. If there is no config file, the script uses built-in defaults and prints a one-line tip.

### Precedence

**CLI flag > config file > built-in default.** A flag only affects that one run.

### Settings

```toml
[download]
browser = "firefox"      # firefox, chrome, chromium, edge, brave, opera, safari, vivaldi, whale
codec = "aac"            # "aac" or "opus"
quality = "premium"      # AAC only: "premium" = format 141 (256k), "standard" = format 140 (128k)
container = ""           # "" = default for the codec; or "m4a", "ogg", "webm"
format_override = ""     # raw yt-dlp format code; bypasses codec/quality
retries = 10

[artwork]
size = 600               # square artwork size in pixels
max_workers = 8          # concurrent thumbnail downloads
per_track = false        # true = crop a distinct square from each track's own frame

[behavior]
log = "off"              # "off", "auto" (timestamped file), or a fixed path
```

| Setting | CLI override | Notes |
|---|---|---|
| `browser` | `--browser NAME` | A name outside the known list triggers a warning and is passed to yt-dlp as-is. |
| `codec` | `--codec aac\|opus` | |
| `quality` | `--quality premium\|standard` | Opus always uses format 251 regardless of this setting. |
| `container` | `--container m4a\|ogg\|webm` | See the table below. |
| `format_override` | `--format CODE` | Advanced. The output container is inferred from known format IDs. |
| `retries` | `--retries N` | |
| `size` | `--size N` | |
| `max_workers` | `--max-workers N` | |
| `per_track` | `--per-track-art` | |
| `log` | `--log [FILE]` | |

Invalid numeric values in the config (for example `max_workers = 0`) produce a warning and fall back to the default instead of crashing.

### Codecs and containers

| Codec | Default container | File | Artwork |
|---|---|---|---|
| `aac` | `m4a` | `.m4a` | Embedded with ffmpeg |
| `opus` | `ogg` | `.opus` | Embedded with mutagen (needs `pip install mutagen`) |
| `opus` | `webm` (set explicitly) | `.webm` | **Skipped.** The WebM delivery container is not supported for artwork |

Choosing a container that does not match the codec (for example AAC in `ogg`) prints a warning and falls back to the codec's default container.

---

## Usage

Run it from any folder, or point it at one with `--dir`:

```
ytm-dlp <URL>
```

### Supported URL formats

| Type | Example URL pattern |
|---|---|
| Album (browse) | `https://music.youtube.com/browse/MPREb_...` |
| Album (playlist) | `https://music.youtube.com/playlist?list=OLAK5uy_...` |
| Mixed playlist | `https://music.youtube.com/playlist?list=PLxxxxx...` |

Albums are detected by the `OLAK5uy_` prefix or `browse/MPRE` in the URL. Everything else is treated as a mixed playlist.

### Global options

Global options go **before the first URL** and apply to every job.

| Option | Default | Description |
|---|---|---|
| `--codec aac\|opus` | `aac` | Audio codec. |
| `--quality premium\|standard` | `premium` | AAC tier: 141 (256k) or 140 (128k). |
| `--container m4a\|ogg\|webm` | per codec | Container override. |
| `--format CODE`, `-f` | none | Raw yt-dlp format; bypasses codec/quality. |
| `--browser NAME` | `firefox` | Browser to take cookies from. |
| `--size N` | `600` | Artwork size in px. YouTube Music natively serves up to 544; larger values request a slight server-side upscale. |
| `--max-workers N` | `8` | Concurrent thumbnail downloads. |
| `--per-track-art` | off | Crop a distinct square per track rather than sharing the playlist cover. |
| `--retries N` | `10` | Download retry attempts. |
| `--dry-run` | off | Show what would happen without downloading or modifying anything. |
| `--log [FILE]` | off | Write a log file. Bare `--log` generates `ytm-dlp_YYYYMMDD_HHMMSS.log`. |
| `--init-config` | | Write the config template and exit. |
| `-h`, `--help` | | Show help. |

### Per-job options

These go after each URL.

| Option | Description |
|---|---|
| `--dir PATH` | Output folder, relative or absolute. Missing folders prompt **Y**es / **N**o / **M**odify name. Illegal Windows characters (backslash, slash, colon, asterisk, question mark, quotes, angle brackets, pipe) are removed with a notice. |
| `--ts SPEC` | Only these tracks, e.g. `"1, 3-6, 8-13"`. Applies to artwork, download, and muxing. |
| `--cd FOLDER:SPEC` | Multi-disc. Repeat per disc, e.g. `--cd "CD1:1-17" --cd "CD2:18-30"`. Cannot be combined with `--ts`. |

### Examples

```powershell
# Download an album into the current folder
ytm-dlp "https://music.youtube.com/playlist?list=OLAK5uy_..."

# Into a specific folder (prompts to create missing ones)
ytm-dlp "https://music.youtube.com/playlist?list=OLAK5uy_..." --dir "Artist/Album"

# Opus instead of AAC, just this once
ytm-dlp --codec opus "https://music.youtube.com/playlist?list=OLAK5uy_..."

# AAC 128 kbps, cookies from Chrome
ytm-dlp --quality standard --browser chrome "https://music.youtube.com/playlist?list=OLAK5uy_..."

# Several albums in one go (PowerShell: a comma separates jobs)
ytm-dlp "URL1" --dir "Artist/Album1", "URL2" --dir "Artist/Album2"

# Two-disc album split into CD folders
ytm-dlp "URL" --dir "Artist/Album" --cd "CD1:1-17" --cd "CD2:18-30"

# Only tracks 1, 3 through 6, and 8 through 13
ytm-dlp "https://music.youtube.com/playlist?list=PLxxxxx..." --ts "1, 3-6, 8-13"

# Distinct cropped artwork per track on a mixed playlist
ytm-dlp --per-track-art "https://music.youtube.com/playlist?list=PLxxxxx..."

# Preview only
ytm-dlp "URL" --dry-run

# Save a log
ytm-dlp "URL" --log "run.log"
```

When a run has several jobs with `--dir`, **all folders are checked and any prompts answered up front**, before anything downloads.

---

## How artwork works

**Albums** get one square cover that is embedded into every track.

**Playlists** try three tiers for each track:

1. The track's own square thumbnail, if YouTube publishes one
2. The shared playlist/album cover
3. With `--per-track-art` (or `per_track = true`), a square cropped from the track's largest frame. This is tried *before* the shared cover. Note it is a video still, not real cover art

Artwork is matched to each downloaded file by the **source URL stored in its tags**, falling back to a case-insensitive **title** match. This means the right image is attached even if the playlist is reordered mid-download, or two tracks have similar names.

Thumbnails download concurrently and each completed one is reported as `[ART]`, with `(reused)` when several tracks share an image. All scratch thumbnails are deleted when the run ends, including after Ctrl+C.

---

## Re-running on an existing folder

It is safe to run the script again in a folder that already has files. It will:

1. Skip tracks that are already downloaded
2. Check each existing file with ffprobe for embedded artwork
3. Mux artwork only into files that are missing it
4. Print `All files already have artwork — nothing to mux.` if everything is complete

This repairs partial downloads, failed embeds, and files from older versions of the script.

---

## Updating yt-dlp

Update both installations:

```
yt-dlp -U
pip install -U yt-dlp
```

The remote solver does **not** need re-downloading on each update.

---

## Troubleshooting

### `Requested format is not available`
The JS challenge solver is usually not working. Check that Deno is installed (`deno --version`) and that the remote solver was cached for **both** the exe and the pip package (setup step 8).

### `HTTP Error 429: Too Many Requests`
YouTube is rate-limiting your IP. Wait a few minutes and retry.

### A track fails with `Could not write header (incorrect codec parameters)`
Some downloads carry an extra data stream (`codec_name=bin_data` in ffprobe) that the MP4 muxer cannot write. The script now copies only the audio and the new picture (`-map 0:a -map 1`), so this no longer happens. If you see it from an older version, update the script and re-run in the same folder; the affected files are detected as missing artwork and fixed.

### `Permission denied` / `[WinError 32] The process cannot access the file`
Windows Defender or the Search indexer is briefly holding a freshly written file. The script handles this by:
- retrying ffmpeg up to 4 times with increasing delays, using a fresh temp file each time
- retrying every file delete up to 10 times
- continuing with the next track if one still fails, and printing a warning naming any file it could not delete

If files are still affected, re-run the same command; leftover `ytmmux_*.temp.m4a` / `*.temp.m4a` files are cleaned up automatically. To prevent it altogether, add your music folder as an exclusion in Windows Security → Virus & threat protection → Manage settings → Exclusions.

### `UnicodeDecodeError: 'charmap' codec can't decode byte ...` and an artwork failure
Older versions read ffmpeg/ffprobe output with Windows' default codec (cp1252), which cannot decode some characters that are valid UTF-8, such as the curly closing quote `”` in a title. The file was then wrongly reported as having no artwork. Current versions read that output as UTF-8, so update the script and re-run in the same folder. Until then, `$env:PYTHONUTF8=1` before the command works around it.

### The failure summary and exit code
If any file does not end up with artwork, the run ends with a list of each file and the specific reason (for example a failed ffmpeg step, a verification check, or no artwork match), then `Run the same command again to retry`. The script also exits with code 1 in that case, so `$LASTEXITCODE` in PowerShell is non-zero. A fully successful run exits 0.

### Where do I find the full ffmpeg error?
The console shows only the last line. Run with `--log` and the **complete** ffmpeg output for any failed file is written to the log.

### `[SKIP]` on a track
No artwork could be matched to that file. Re-run the command, or try `--per-track-art`.

### `ytmmux_*.temp.*` or `tmp_*.m4a` left in the folder
These are interrupted-run leftovers. Delete them, or re-run: `*.temp.*` files are removed automatically. Any `thumb_*.jpg` leftovers can be deleted too.

### `Config file found but TOML support is unavailable`
You are on Python 3.10. Run `pip install tomli`.

### Opus artwork skipped
Run `pip install mutagen`. WebM containers never get artwork.

### Artwork is 16:9 instead of square
The script only downloads square (`width == height`) thumbnails. If none is available for a track, that track is skipped rather than given a letterboxed image.
