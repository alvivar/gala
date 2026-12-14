# Gala

A simple, dependency-free Python server that creates a fullscreen web gallery for images and videos in any folder (recursively).

## Features

- **Recursive gallery** for supported media under the selected directory
- **Fullscreen viewer** with vertical scroll-snap (one item per screen)
- **Lazy loading + unloading** for better memory/performance on large galleries
- **Autoplay video in view** and pause when out of view
- **Keyboard-first navigation** (next/prev, random across the gallery or within the current folder, back, path navigation)
- **Audio mode toggle** with `s` (unmuted mode keeps only the current/visible video audible)
- **Favorites flow**: copy current media file into a local `favorites/` folder (original kept untouched)
- **Safe delete flow**: moving files into a local `deleted/` folder (not immediate permanent removal)

## Requirements

- **Python 3.10+**
- Standard library only (no external dependencies)

## Usage

```bash
python gala.py [DIRECTORY] [--host HOST] [--port PORT] [--no-open]
```

- `DIRECTORY`: folder to serve (default: `.`)
- `--host`: bind host (default: `127.0.0.1`)
- `--port`: bind port (default: `8000`)
- `--no-open`: do not auto-open browser on start

### Examples

```bash
# Serve current folder and open browser
python gala.py

# Serve a specific folder
python gala.py "D:\Photos"      # Windows
python gala.py ~/Pictures         # macOS/Linux

# Serve on all interfaces without opening browser
python gala.py . --host 0.0.0.0 --port 8080 --no-open
```

When started, Gala prints:

```text
Serving /absolute/path/to/DIRECTORY at http://127.0.0.1:8000/
```

Stop with `Ctrl+C`.

---

## Supported media types

Defined in `gala.py`:

- Images: `.jpg`, `.jpeg`, `.png`, `.gif`
- Videos: `.webm`, `.mp4`

You can customize these via:

- `IMAGE_EXTENSIONS`
- `VIDEO_EXTENSIONS`
- `ALLOWED_EXTENSIONS`

---

## Keyboard shortcuts (browser)

### Item navigation

- `j` → next item
- `k` → previous item
- `n` → random item not yet visited in the current cycle (see below)
- `m` → random item in the current folder group not yet visited in the folder cycle (see below)
- `b` → back to previous visited item

### Folder group navigation

- `h` or `PageDown` → first item of the next folder group (wraps around)
- `l` or `PageUp` → first item of the previous folder group (wraps around)
- `u` or `Home` → first item in the current folder group
- `i` or `End` → last item in the current folder group

### Playback, favorites, and delete

- `Space` → play/pause current video
- `s` → toggle audio mode for the current video (unmuted/muted)
- `f` → copy current media file to `favorites/` (overwrites existing favorite copy)
- `x` → move current file to `deleted/`

Notes:

- Clicking an image opens it in a new tab.
- In unmuted mode, only the current/visible video has sound; other videos remain muted.
- Browsers may still block unmuted autoplay depending on autoplay policy.
- A failed favorite or delete shows an alert with the reason; a failed delete keeps the item in the gallery.

### Order and folder groups

Items are sorted by folder, then by filename. Files directly in the served directory come first, and each subfolder follows its parent folder's own files. Names are compared by character code, so the order is case-sensitive (uppercase before lowercase).

Each folder's files form one contiguous group. Subfolders are separate groups, so group navigation steps from a folder to its subfolders and back out.

### Random navigation

`n` jumps to a random item that has not been visited in the current cycle. An item counts as visited once `n` is pressed on it, however it was reached. When every item has been visited, a new cycle starts that never begins with the current item, so `n` always moves when there are at least two items. With a single item, `n` does nothing.

`m` works the same way within the current folder group: its images and videos, without subfolders (files directly in the served directory form a group too). It keeps its own cycle, separate from the `n` cycle: pressing `m` on an item does not count it as visited for `n`, and the other way round. With a single item in the folder, `m` does nothing.

Only the current folder's cycle is kept. Leaving the folder in any way (scrolling, other keys, or a delete that moves to another folder) discards it, so coming back starts a new folder cycle. Moving within the folder keeps it. Both random keys add to the same back history as other jumps, so `b` returns from either.

### Excluded folders

The gallery leaves out the top-level `deleted/` and `favorites/` folders of the served directory. On Windows the names match case-insensitively (`Favorites/` is excluded too); elsewhere they are case-sensitive. Folders with the same names deeper in the tree are ordinary folders and are listed. The favorite and delete actions reject files in the excluded folders.

---

## API

Available while the server is running (paths are relative to served directory):

- `GET /` → gallery HTML page
- `POST /api/favorite?name=RELATIVE_PATH` → copy supported media to `favorites/` (overwrite if present)
- `DELETE /api/delete?name=RELATIVE_PATH` → move supported media to `deleted/`
- `GET /OTHER_PATH` → any file or directory listing under the served directory (see [Safety and security](#safety-and-security))

### Examples

```bash
# Favorite (copy) supported media
curl -X POST "http://127.0.0.1:8000/api/favorite?name=subdir%2Fphoto.jpg"

# Delete (move) a media file
curl -X DELETE "http://127.0.0.1:8000/api/delete?name=subdir%2Fphoto.jpg"
```

Success response (both actions):

```json
{ "ok": true }
```

Error response shape:

```json
{ "ok": false, "error": "..." }
```

Statuses:

- `400` missing filename, or not a supported media type (e.g. `.txt`)
- `403` path outside the served directory, or inside an excluded top-level `deleted/` or `favorites/` folder
- `404` file not found (missing, or not a regular file)
- `500` the copy or move failed (e.g. permission denied); `error` holds the system message

`POST` or `DELETE` to any other path (including the wrong method for an action) returns a plain HTML `404`, not JSON.

---

## Favorites behavior

Favorites are implemented as a direct file copy (no transcoding/re-encoding):

- Source: `<base_dir>/<relative_path>`
- Destination: `<base_dir>/favorites/<relative_path>`

If destination already exists, it is overwritten.

---

## Delete behavior

Deletes are implemented as a move operation for supported media files (outside the excluded top-level `deleted/` and `favorites/` folders):

- Source: `<base_dir>/<relative_path>`
- Destination: `<base_dir>/deleted/<relative_path>`

If destination exists, a suffix is added:

- `name.jpg` → `name_1.jpg`, `name_2.jpg`, etc.

---

## Safety and security

- **No authentication**: anyone with access to the server can favorite (copy) and delete (move) files.
- **Everything under the served directory is readable**: besides the gallery, the server serves any file by URL, not only supported media. That includes other file types, files in `deleted/` and `favorites/`, and directory listings for folders (e.g. `/deleted/`).
- **Default is local-only** (`127.0.0.1`), which is safer.
- With `--host 0.0.0.0`, anyone who can reach the port can browse, download, favorite and delete. Only do so on trusted networks, and only for directories whose whole content you are willing to share.

---

## Development notes

- Backend logic: `gala.py`
- Frontend template and client behavior: `gala.html`
- When a `DIRECTORY` argument other than `.` is given, its absolute path is saved at the top of `history.txt` next to `gala.py` (most recent first, without duplicates). A failed write prints a warning and the server still starts.
- Warnings go to stderr: folders that cannot be scanned (skipped, the rest is listed), files that fail to read while being served, and a browser that cannot be opened.
