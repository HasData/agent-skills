# Local-business / maps reference

Subcommands: `google-maps`, `google-maps-place`, `google-maps-reviews`, `google-maps-contributor-reviews`, `google-maps-photos`, `google-maps-posts`, `yelp-search`, `yelp-place`, `yellowpages-search`, `yellowpages-place`. 5 credits each (10 for `google-maps-posts` and YellowPages).

---

## google-maps

```bash
hasdata google-maps --q "coffee" --ll "@30.2672,-97.7431,14z" --raw | jq '.localResults[]'
```

Required: `--q TEXT`. Other useful flags:
- `--ll "@LAT,LNG,ZOOMz"` — center point + zoom (Google's `ll` parameter)
- `--gl us|gb|...` — country
- `--hl en|es|...` — language
- `--domain google.com|...` — Google domain
- `--start N` — pagination offset (steps of 20)

Per-result: `title`, `placeId`, `dataId`, `rating`, `reviews`, `address`, `phone`, `website`, `types[]`, `gpsCoordinates`.

## google-maps-place

```bash
hasdata google-maps-place --place-id "ChIJ..." --raw | jq .
```

Single place: full details, hours, popular times, attributes.

## google-maps-reviews

```bash
hasdata google-maps-reviews --place-id "ChIJ..." [--sort-by mostRelevant|newestFirst|ratingHigh|ratingLow] --raw \
  | jq '.reviews[] | {user: .user.name, rating, date, snippet}'
```

For pagination, the response includes `pagination.nextPageToken` — pass via `--next-page-token`.

## google-maps-contributor-reviews

Reviews authored by a specific Google contributor (by `--contributor-id`). Useful for local-guide analysis.

## google-maps-photos

```bash
hasdata google-maps-photos --place-id "ChIJ..." --raw
```

Returns photo URLs by category (interior, exterior, food, etc.).

## google-maps-posts (10 credits)

```bash
hasdata google-maps-posts --place-id "ChIJ..." [--hl en] --raw \
  | jq '.posts[] | {postedAt, description, cta, postUrl}'
```

Posts are the business-owner publications shown on a Maps listing: offers, events, holiday hours, announcements. Either `--place-id` **or** `--data-id` is required.

Per-post fields (verified live): `postId`, `locationId`, `title`, `description`, `image`, `cta` (object with `label` + `url`), `createdAt` (ISO), `postedAt` (human-readable), `shareUrl`, `postUrl`.

---

## yelp-search

```bash
hasdata yelp-search --keyword "italian" --location "Brooklyn, NY" [--start 0] --raw \
  | jq '.organicResults[] | {title, placeId, rating, reviews, price, categories}'
```

## yelp-place

```bash
hasdata yelp-place --place-id "evelina-brooklyn-2" --raw | jq '.placeResult'
```

Single business (accepts Yelp `placeId` or `placeAlias`): full details, `operationHours`, `rating`, `reviews` count, `reviewHighlights`, `images`.

## yellowpages-search

```bash
hasdata yellowpages-search --keyword "plumber" --location "Atlanta, GA" --raw
```

## yellowpages-place

```bash
hasdata yellowpages-place --url "https://www.yellowpages.com/atlanta-ga/mip/..." --raw
```

---

## Non-obvious use cases

- **Sales-lead generation** — `google-maps --q "INDUSTRY" --ll "@LAT,LNG,12z"` to enumerate competitors/prospects, then `xargs` into `google-maps-place` for phone/email/website.
- **Reputation monitoring** — `google-maps-reviews --place-id X --sort-by ratingLow` returns the worst reviews first; great for surfacing crisis signals fast. Run weekly to detect new 1-star drops.
- **"Is this business open?"** — `google-maps-place --place-id X --raw | jq '.placeResults | {openState, workingHours}'` for current status and hours.
- **Verify an address user gave you** — `google-maps --q "BUSINESS NAME, CITY" --raw | jq '.localResults[0].address'`. Don't trust user-provided addresses for high-stakes actions (mailing, payments).
- **Phone-number / email lookup** — `google-maps-place` includes phone and website; `web-scraping --url WEBSITE --extract-emails` (default-on) returns emails parsed from the homepage. Combine for full contact detail.
- **Competitive-density mapping** — `google-maps --q "coffee shop" --ll "@LAT,LNG,Zz"` at varying zoom levels; aggregate `.localResults[]` into a CSV with addresses + ratings to find under-served zones.
- **Service-area validation** — chain `yelp-search --location "CITY"` for a few cities to confirm a business with the same name covers them.
- **Find recently opened businesses** — filter `google-maps` by low review counts (`select((.reviews // 0) < 5)`) or check `yearEstablished` in `yelp-place`.
- **Review highlights for product analysis** — `yelp-place --place-id X --raw | jq '.placeResult.reviewHighlights'`; useful as input to a "what do customers mention" summary.
- **Photo-mining for visual docs** — `google-maps-photos --place-id X` returns categorized photo URLs (interior, food, exterior). Useful when the user needs an image and doesn't want to rely on `google-images`.
- **Local-guide credibility** — `google-maps-contributor-reviews --contributor-id X` shows everything a specific reviewer wrote, useful for filtering out shilling/fake reviewers when their pattern is suspicious.
- **YellowPages for B2B niches** — service-business categories (plumbers, electricians, lawyers) are often better indexed by YellowPages than Yelp; try both when one comes up empty.
- **Cross-platform reputation diff** — same business name + city via `yelp-search` and `google-maps` to compare ratings across platforms (gap often signals fake reviews on one).
- **Promo / event surveillance** — `google-maps-posts --place-id X` surfaces current offers, holiday hours, and limited-time events the business is actively pushing. Cheaper signal than scraping the website, and the `cta.url` typically links to the canonical landing page.
- **Detect a business about to relaunch / rebrand** — sudden burst of new `google-maps-posts` after months of silence usually precedes a re-grand-opening or ownership change.

## Common patterns

```bash
# Build a directory: search → fan out to per-place details
hasdata google-maps --q "yoga studios" --ll "@30.27,-97.74,12z" --raw \
  | jq -r '.localResults[].placeId' \
  | head -10 \
  | xargs -I{} hasdata google-maps-place --place-id {} --raw

# Sentiment / review analysis
hasdata google-maps-reviews --place-id "$PID" --sort-by ratingLow --raw \
  | jq '.reviews[] | {rating, snippet}'
```
