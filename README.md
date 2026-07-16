# HinduCalendar-data

Public data repository for the [HinduCalendar](https://github.com/rajatgoyal1995/HinduCalendar) Android app.

The app ships with the current + next year of Panchang data bundled
into the APK (see the app repo's `panchang_dataset.json`). When a user
navigates to any other covered year, the app downloads that year's
data from this repository over plain HTTPS and merges it into its
local Room database. All year files are content-addressed by SHA-256
in `manifest.json`; the app rejects a download whose bytes hash to
anything other than the manifest entry, so tampering or corruption
never lands in the database.

## Layout

```
manifest.json           # index of every year available for download
yearly/
    2027.json           # per-year Panchang payload
    2028.json
    ...
    2035.json
```

## Manifest schema

```json
{
  "schemaVersion": 1,
  "generatedAt": "2026-07-16T20:25:22Z",
  "minAppDatasetVersion": 6,
  "releaseTag": "panchang-v1",
  "years": [
    {
      "year": 2028,
      "url": "https://raw.githubusercontent.com/rajatgoyal1995/HinduCalendar-data/main/yearly/2028.json",
      "sha256": "<64-hex lowercase>",
      "sizeBytes": 112024,
      "generatedAt": "2026-07-16T20:25:22Z"
    }
  ]
}
```

- `schemaVersion` — bumped only on a breaking manifest shape change.
- `minAppDatasetVersion` — the lowest app-side `datasetVersion` that
  can parse these yearly files. If a user's app is older than this,
  the app hides the download UI and prompts for an app update.
- `releaseTag` — a schema-version tag. Bumped only on a breaking
  yearly-file shape change; additive changes reuse the tag.
- `years[].url` — where the app fetches the yearly bytes. Currently
  the raw blob URL on this repo's `main` branch; the manifest is
  authoritative, so we can move hosts in a future publish without
  bumping the app.
- `years[].sha256` — SHA-256 of the exact bytes served at
  `years[].url`. Computed at publish time by `carve_years.py`.
- `years[].sizeBytes` — length in bytes of those same exact bytes.
- `years[].generatedAt` — ISO 8601 UTC stamp of the carve run that
  produced this yearly file. Used by the app to detect a republish
  and offer a "Re-download" action.

## Yearly file schema

```json
{
  "schemaVersion": 1,
  "year": 2028,
  "generatedAt": "2026-07-16T20:25:22Z",
  "days": [
    {
      "date": "2028-01-01",
      "tithiNumber": 12,
      "tithiName": "Dwadashi",
      "paksha": "SHUKLA",
      "masa": "Pausha",
      "nakshatra": "Ashwini",
      "sunriseHhmm": "07:12"
    }
  ],
  "events": []
}
```

- `days[]` — one row per civil date in the given calendar year (365
  or 366 rows). Each row carries the tithi at sunrise plus the current
  lunar month (Purnimanta) and nakshatra, computed at the Ujjain
  reference meridian using the JPL DE421 ephemeris via Skyfield.
- `events[]` — curated festivals, national holidays, Ekadashi rows
  with parana windows, cluster metadata for multi-day festivals, and
  regional festivals with region tags. Currently ships as `[]` for
  years past the app's fully-curated baseline; those years are
  promoted to a curated release as their content is authored.
- `year` — matches the year in every row's `date`. The app rejects
  the download if this field disagrees with the manifest.

Non-ASCII (Devanagari) content is preserved verbatim; the file is
UTF-8 encoded with no BOM, LF line endings, and no pretty-printing
whitespace — necessary to keep the SHA-256 reproducible.

## Republishing a year

From the [HinduCalendar](https://github.com/rajatgoyal1995/HinduCalendar) repo:

```
cd tools/panchang-generator
python carve_years.py \
    --input ../../_generated/panchang_full.json \
    --shipped-years 2025,2026 \
    --downloadable-years 2027,2028,2029,2030,2031,2032,2033,2034,2035 \
    --dataset-version 6 \
    --owner rajatgoyal1995 \
    --repo HinduCalendar-data \
    --release-tag panchang-v1 \
    --url-template raw \
    --branch main
```

Then copy `_generated/yearly/manifest.json` and every
`_generated/yearly/*.json` into this repo's `manifest.json` +
`yearly/*.json`, and `git push`. The app picks up the new manifest
on the next lazy fetch (24-hour TTL) and offers a "Re-download"
action for any year whose `generatedAt` has changed.

## License

Panchang data is derived from public-domain astronomical inputs (JPL
DE421) plus curated festival annotations. Both are released here
under CC0. Do whatever you like with the JSON; the schema is stable
under the `panchang-v1` tag.
