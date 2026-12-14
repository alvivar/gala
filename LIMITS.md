# Gala Scalability Limits

Analysis of how gala handles large file counts, covering both the Python server and JS client.

---

## At a Glance

Historical example measurements on one machine (Windows, NVMe), taken on an earlier version and not re-measured since. Actual times vary with disk speed, filename lengths, and browser.

|   Scale | Server (scan + gen) | Response Size | Browser Experience           |
| ------: | ------------------: | ------------: | :--------------------------- |
|   1,000 |               ~17ms |       ~200 KB | Fast                         |
|   5,000 |               ~50ms |         ~1 MB | Slight load delay            |
|  10,000 |              ~185ms |       ~1.8 MB | Noticeable load time         |
|  50,000 |                 ~1s |         ~9 MB | Sluggish, approaching limits |
| 100,000 |                ~2s+ |        ~18 MB | Likely unusable              |

Server-side optimizations alone will not make very large galleries scale well, because browser startup and DOM size become the limiting factors first.

---

## The Fundamental Limit

The architecture is **fully-rendered, single-document**: every gallery item is embedded in one HTML response, parsed into the DOM, observed, and indexed at startup. The media windowing system (LOAD_RADIUS/KEEP_RADIUS) solves media memory well, but does not address the O(n) costs of the document itself.

This means the ceiling is **not** media loading — it's **document size + DOM size + whole-page bookkeeping**.

---

## Server Side (Python)

### 1. Full directory rescan on every page load

`_serve_gallery` calls `list_media_files` + `generate_gallery_html` on every `GET /`. There is no file-list caching.

Historical measurements (same machine as above):

|  Files | `os.walk` scan | HTML generation |
| -----: | -------------: | --------------: |
|  1,000 |           14ms |             3ms |
| 10,000 |          152ms |            33ms |
| 50,000 |          881ms |           170ms |

At 50K files, each page load costs ~1 second before the response even starts sending.

### 2. Monolithic HTML response

All items are embedded in a single HTML document via string replacement. The full response is materialized in memory before sending — no streaming, no pagination.

- 10K files → 1.8 MB response (historical)
- 50K files → 9.0 MB response (historical)
- 100K files → 18 MB response (historical)

Nothing is sent until the scan and the whole page are complete. Once bytes arrive, the browser can parse the document progressively, but the gallery script only runs after every item has been parsed.

### 3. Thread-per-request media serving

`ThreadingHTTPServer` spawns a thread per request. The client's LOAD_RADIUS/KEEP_RADIUS decide which items get a media source, not how many requests run at once: fast navigation can start loads for many items in a row, and concurrency is bounded by the browser's connection limits. Not a primary bottleneck for scalability.

---

## Client Side (JavaScript)

### 4. All items in DOM upfront

Each item creates 2–3 DOM nodes plus metadata. Even though media is lazy-loaded, the browser must:

1. Download the full HTML response
2. Parse all nodes into the DOM
3. Build `items` array via `querySelectorAll`
4. Build `itemMeta` (cached DOM refs + paths)
5. Build `itemIndexMap` (WeakMap)
6. Register every item with `IntersectionObserver`

Steps 2–6 (DOM construction and script setup) are O(n) work on the main thread. The browser may paint parsed items before the script runs, so not all of this blocks first paint, but no media appears until the script has run: items only carry `data-src`, and the script sets `src`.

### 5. Chromium scroll-height ceiling

Each `.item` is `height: 100vh`. Total scroll height = `item_count × viewport_height`.

Chromium caps layout at ~33 million pixels:

|    Viewport | Max items before ceiling |
| ----------: | -----------------------: |
|      1080px |                  ~31,000 |
|      1440px |                  ~23,000 |
| 2160px (4K) |                  ~15,000 |

This is a **hard limit** — items beyond it become unreachable by scrolling.

### 6. IntersectionObserver at scale

Observing thousands of elements adds browser bookkeeping. The callback does constant work per entry (WeakMap lookup + cached metadata), so its cost scales with the number of entries in a batch; registration and internal tracking remain O(n). Fast scrolling through large galleries can produce large callback batches.

### 7. Linear operations on user actions (secondary bottleneck)

| Operation                                                         | Complexity                    | Trigger            |
| :---------------------------------------------------------------- | :---------------------------- | :----------------- |
| Path navigation (`navigateToNextPath`, etc.)                      | O(n)                          | Keypress           |
| Random nav: filter current out of `randomPool`                    | O(pool size)                  | Random nav         |
| Random nav: refill `randomPool` at a new cycle                    | O(n)                          | Random nav         |
| Folder random nav: bounds + filter/refill `folderRandomPool`      | O(folder size)                | Folder random nav  |
| Deletion: splice arrays + rebuild WeakMap + remap random pools    | O(n)                          | Delete             |
| Deletion: remap `navigationHistory`                               | O(history length)             | Delete             |
| `navigationHistory`                                               | No size cap                   | Recorded jumps     |

These are cold-path (user-triggered) and secondary to the DOM/startup costs above. Acceptable for thousands but increasingly sluggish at scale. The history has no size cap: every keyboard jump to a different item except `b` adds an entry, `b` removes entries up to and including the first one that differs from the current item, and a delete drops the deleted item's entries. Deletion cost therefore depends on the current history length as well as on gallery size.

### 8. Media windowing is well-designed

The LOAD_RADIUS=2 / KEEP_RADIUS=5 system is the strongest part of the architecture:

- Up to 5 items (current ±2) get a media source, up to 11 (current ±5) keep it before unload
- Unloading removes the `src` attribute; for videos, reloading without a source also stops playback and frees the buffer

During normal navigation, the number of items with an assigned media source does not depend on gallery size. How much decoded media the browser actually keeps in memory is up to the browser. It is **not** the bottleneck.

The window is not a hard bound: a delete shifts indices, so the window bookkeeping is reset, and items that were loaded before the delete outside the new window keep their media until a later window passes over them and unloads them.

---

## Practical Limits

Rough estimates based on the historical measurements above.

| Range       | Verdict                                                                             |
| :---------- | :---------------------------------------------------------------------------------- |
| **< 1K**    | No issues — fast load, smooth browsing                                              |
| **1K–5K**   | Good — slight load delay, fully usable                                              |
| **5K–10K**  | Usable — 1-2s load, DOM starts to matter                                            |
| **10K–30K** | Strained — multi-second load, possible jank, approaching scroll ceiling at high DPI |
| **> 30K**   | Likely broken — scroll ceiling hit, large response, sluggish interactions           |

---

## What Would Fix It

None of these are needed today, but they represent the architectural steps for scaling beyond the current ceiling:

1. **Directory-based pagination** — simplest option: one page per subdirectory. No architectural change needed, just a different entry point. Keeps total item count manageable per page.

2. **Server-side pagination API** — `/api/items?offset=0&limit=100` JSON endpoint instead of embedding all items in HTML. Server sends metadata; client requests items incrementally.

3. **DOM virtualization** — only render items near the viewport, recycle DOM nodes on scroll. Eliminates DOM/observer/parse costs for off-screen items. It does not solve the scroll-height ceiling by itself if spacers keep the total height at `item_count × viewport_height`; that also needs a shorter scroll range (e.g. paging or a virtual scroll position).

4. **Precomputed path indexes** — server emits a path→index mapping so navigation can be O(1) instead of O(n) linear scans.

5. **Streaming HTML** — send items as chunked transfer encoding so the browser can start parsing before the full response is ready. Improves perceived start time but does not solve DOM size, observer count, or scroll-height limits.
