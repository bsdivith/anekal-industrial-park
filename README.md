# Anekal Industrial & Logistics Park

An investment dashboard for an industrial and logistics park near Anekal, south Bengaluru, with an interactive plot-availability map of the land parcels.

**Live site:** https://bsdivith.github.io/anekal-industrial-park/
**Plot sketch (direct link):** https://bsdivith.github.io/anekal-industrial-park/#sketch

## What is on the site

1. **Site overview** – key facts, site photographs, walkthrough video and the estimated land utilisation.
2. **Plot availability sketch** – a map of the Samanduru joint plat (Samanduru village, Kasaba hobli, Anekal taluk, Bengaluru Urban district). Hover (desktop) or tap (mobile) any parcel to see its survey number, extent and whether it is available. Green parcels are available, yellow are not. Roads are highlighted, and you can filter, zoom and pan.
3. **Investment dashboard** – an interactive financial model with sliders for development, rent, debt and growth assumptions, plus cash flows and sensitivity tables.

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | The whole site, including the plot sketch (opens at `#sketch`). No build step. |
| `1.jpeg`, `2.jpeg`, `3.jpeg` | Site photographs |
| `approach road.jpeg`, `approach-road.jpeg` | Approach road photographs |
| `land-vid.mp4` | Site walkthrough video |

Keep the photos and video in the same folder as `index.html`. File names are case-sensitive on GitHub Pages, so they must match exactly.

## Updating the plot sketch

Open `index.html` and search for `NOT_AVAILABLE`. You will find three things near the top of the sketch script:

- **`NOT_AVAILABLE`** – every survey number in this list shows as *Not available* (yellow). All other parcels show as *Available* (green). To mark a plot as sold, add its survey number to the list. To release it, remove it.
- **`EXTENT`** – the extent of each survey number, as `[acres, guntas]` (40 guntas = 1 acre) or as a decimal number of acres. Parcels without an entry show "Extent to be confirmed".
- **`NOTE`** – an optional note shown on a parcel's card.

Example:

```js
const NOT_AVAILABLE=['446/2','446/3','432', '386'];   // 386 is now marked not available
```

## Deploying changes

The site is served by GitHub Pages straight from this repository.

1. Edit the file on GitHub (pencil icon) or locally.
2. Commit and push to the branch that Pages publishes from.
3. Wait a minute or two and refresh the site.

## Notes

- The sketch is a schematic redraw of the joint plat. Parcel boundaries are approximate and not a legal survey. Please refer to the official survey documents for exact boundaries.
- Parts of survey numbers 429, 430 and 431 that lie to the right of the internal road are not included. The map marks them with hatching.
- Extents for 388, 389 and 390 are known only as a combined 5 acres.
- This is preliminary investment discussion material. It is not a valuation, lender commitment or binding offer.
