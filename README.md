# HinduCalendar-data

Public data repository for the [HinduCalendar](https://github.com/rajatgoyal1995/HinduCalendar) Android app.

The app ships with the current and next year of Panchang data bundled
into the APK (see the app repo's `panchang_dataset.json`). When a user
navigates to any other covered year, the app downloads that year's
data from this repository over plain HTTPS and merges it into its
local Room database. All year files are content-addressed by SHA-256
in `manifest.json`; the app rejects a download whose bytes hash to
anything other than the manifest entry, so tampering or corruption
never lands in the database.

## Layout

```text
manifest.json           # index of every year available for download
yearly/
    2028.json           # per-year Panchang payload
    2029.json
    2030.json
```

## Which years are available?

The manifest's `years[]` list IS the configuration. To add or remove
a year from the app's download menu, edit `manifest.json` in this
repo (add or remove the matching entry) and commit — the app picks up
the change on its next lazy fetch (24-hour TTL). No app update
required.

Currently published: **2028, 2029, 2030**. The app's own APK bundles
**2026** and **2027**, so the effective user-facing coverage is
**2026 through 2030**. Beyond 2030 the app's Month view shows only
fixed-date national holidays (Republic Day, Independence Day, etc.)
plus a "Data for YEAR hasn't been published yet" banner — no broken
Download button.

## Manifest schema

```json
{
  "schemaVersion": 1,
  "generatedAt": "2026-07-16T21:15:00Z",
  "minAppDatasetVersion": 7,
  "releaseTag": "panchang-v1",
  "years": [
    {
      "year": 2028,
      "url": "https://raw.githubusercontent.com/rajatgoyal1995/HinduCalendar-data/main/yearly/2028.json",
      "sha256": "<64-hex lowercase>",
      "sizeBytes": 238477,
      "generatedAt": "2026-07-16T21:15:00Z"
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
  "generatedAt": "2026-07-16T21:15:00Z",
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
  "events": [
    {
      "id": "diwali-2028-10-18",
      "date": "2028-10-18",
      "type": "FESTIVAL",
      "nameEn": "Diwali (Lakshmi Puja)",
      "nameHi": "दीपावली (लक्ष्मी पूजा)",
      "importance": "MAJOR",
      "region": "ALL",
      "isHoliday": true
    }
  ]
}
```

- `days[]` — one row per civil date in the given calendar year (365
  or 366 rows). Each row carries the tithi at sunrise plus the current
  lunar month (Purnimanta) and nakshatra, computed at the Ujjain
  reference meridian using the JPL DE421 ephemeris via Skyfield.
  Purnima / Amavasya flags reflect astronomical events (moon at 180°
  or 0° elongation from sun) rather than sunrise-tithi, so kshaya
  (skipped) tithis do not misfire.
- `events[]` — festivals, national holidays, Ekadashi rows with
  parana windows, and multi-day festival cluster metadata. Rule-
  derived festivals resolve their Gregorian date by matching
  (masa, paksha, tithi); when a tithi is kshaya the observance
  shifts to the next available tithi in the same paksha (matching
  Drik Panchang convention).
- `year` — matches the year in every row's `date`. The app rejects
  the download if this field disagrees with the manifest.

Non-ASCII (Devanagari) content is preserved verbatim; the file is
UTF-8 encoded with no BOM, LF line endings, and no pretty-printing
whitespace — necessary to keep the SHA-256 reproducible.

## Republishing (from the app repo)

```powershell
cd tools\panchang-generator
.\.venv\Scripts\python.exe generate_skyfield.py `
    --start 2025 --end 2035 `
    --out ..\..\_generated\panchang_2025_2035.json
.\.venv\Scripts\python.exe _build_full.py
.\.venv\Scripts\python.exe derive_events.py `
    --input ..\..\_generated\panchang_full.json `
    --output ..\..\_generated\panchang_full_events.json `
    --derive-years 2027,2028,2029,2030,2031,2032,2033,2034,2035
.\.venv\Scripts\python.exe carve_years.py `
    --input ..\..\_generated\panchang_full_events.json `
    --shipped-years 2026,2027 `
    --downloadable-years 2028,2029,2030 `
    --dataset-version 7 `
    --owner rajatgoyal1995 `
    --repo HinduCalendar-data `
    --release-tag panchang-v1 `
    --url-template raw --branch main
```

Then copy `_generated/yearly/manifest.json` and every
`_generated/yearly/<year>.json` into this repo's `manifest.json` +
`yearly/*.json`, and `git push` to `main`. Republishing under the
same file names in place reuses the same URLs, so the app picks up
new content on the next lazy manifest fetch (24 h TTL) and offers a
"Re-download" action for any year whose `generatedAt` has changed.

## License

Panchang data is derived from public-domain astronomical inputs (JPL
DE421) plus curated festival annotations. Both are released here
under CC0. Do whatever you like with the JSON; the schema is stable
under the `panchang-v1` tag.
