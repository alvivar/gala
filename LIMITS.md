# Gala Scalability Limits

Analysis of how gala handles large file counts, covering both the Python server and JS client.

---

## At a Glance

Example measurements on one machine (Windows, NVMe). Actual times vary with disk speed, filename lengths, and browser.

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

|  Files | `os.walk` scan | HTML generation |
| -----: | -------------: | --------------: |
|  1,000 |           14ms |             3ms |
| 10,000 |          152ms |            33ms |
| 50,000 |          881ms |           170ms |

At 50K files, each page load costs ~1 second before the response even starts sending.

### 2. Monolithic HTML response

All items are embedded in a single HTML document via string replacement. The full response is materialized in memory before sending — no streaming, no pagination.

- 10K files → 1.8 MB response
- 50K files → 9.0 MB response
- 100K files → 18 MB response

The browser cannot start parsing until the full response arrives.

### 3. Thread-per-request media serving

`ThreadingHTTPServer` spawns a thread per request. With lazy loading (KEEP_RADIUS=5), only ~11 media files load concurrently per client — manageable. Not a primary bottleneck for scalability.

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

All O(n), all main thread, all blocking before first paint.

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

Observing thousands of elements adds browser bookkeeping. The callback itself is now O(1) (WeakMap lookup + cached metadata), but registration and internal tracking remain O(n). Fast scrolling through large galleries can produce large callback batches.

### 7. Linear operations on user actions (secondary bottleneck)

| Operation                                                 | Complexity              | Trigger          |
| :-------------------------------------------------------- | :---------------------- | :--------------- |
| Path navigation (`navigateToNextPath`, etc.)              | O(n)                    | Keypress         |
| `findClosestToCenter()` (post-delete)                     | O(n) with forced layout | Delete           |
| `randomPool.indexOf` + `splice`                           | O(n)                    | Random nav       |
| Deletion: splice arrays + rebuild WeakMap + remap indices | O(n)                    | Delete           |
| `navigationHistory`                                       | Unbounded growth        | Every navigation |

These are cold-path (user-triggered) and secondary to the DOM/startup costs above. Acceptable for thousands but increasingly sluggish at scale.

`findClosestToCenter()` deserves special mention: it calls `getBoundingClientRect()` on every item after a delete, forcing layout computation across the full DOM. This is the most expensive single per-delete operation.

### 8. Media windowing is well-designed

The LOAD_RADIUS=2 / KEEP_RADIUS=5 system is the strongest part of the architecture:

- Only ~5 items actively loaded, ~11 kept before unload
- Unloads `img.src` / `video.src` and pauses videos outside window
- Prevents thousands of decoded images/videos in memory

This scales well regardless of gallery size. It is **not** the bottleneck.

---

## Practical Limits

| Range       | Verdict                                                                             |
| :---------- | :---------------------------------------------------------------------------------- |
| **< 1K**    | No issues — fast load, smooth browsing                                              |
| **1K–5K**   | Good — slight load delay, fully usable                                              |
| **5K–10K**  | Usable — 1-2s load, DOM starts to matter                                            |
| **10K–30K** | Strained — multi-second load, possible jank, approaching scroll ceiling at high DPI |
| **> 30K**   | Likely broken — scroll ceiling hit, 10MB+ response, sluggish interactions           |

---

## What Would Fix It

None of these are needed today, but they represent the architectural steps for scaling beyond the current ceiling:

1. **Directory-based pagination** — simplest option: one page per subdirectory. No architectural change needed, just a different entry point. Keeps total item count manageable per page.

2. **Server-side pagination API** — `/api/items?offset=0&limit=100` JSON endpoint instead of embedding all items in HTML. Server sends metadata; client requests items incrementally.

3. **DOM virtualization** — only render items near the viewport, recycle DOM nodes on scroll. Eliminates DOM/observer/parse costs for off-screen items. Solves the scroll-height ceiling too.

4. **Precomputed path indexes** — server emits a path→index mapping so navigation can be O(1) instead of O(n) linear scans.

5. **Streaming HTML** — send items as chunked transfer encoding so the browser can start parsing before the full response is ready. Improves perceived start time but does not solve DOM size, observer count, or scroll-height limits.
