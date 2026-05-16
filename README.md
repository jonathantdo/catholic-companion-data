# Catholic Companion — remote data

Public data feed for the **Catholic Companion** iOS app.

The app fetches `manifest.json` on launch. It can point to a newer calendar /
readings dataset and announce a newer app version — so data updates reach users
**without an App Store release**. GitHub serves these files directly (raw URLs);
the app downloads and caches them and keeps working offline from the cache.

This repository is intentionally **public** so the app can read it anonymously.
It contains only liturgical calendar data — no app source code.

## Files

- **`manifest.json`** — small config the app polls on launch.
- **`liturgicalCalendar.json`** — the full liturgical calendar + Mass reading
  references.

## Manifest fields

```jsonc
{
  "calendar": {
    "dataVersion": 1,        // bump whenever liturgicalCalendar.json changes
    "url": "https://raw.githubusercontent.com/.../liturgicalCalendar.json"
  },
  "app": {
    "latestVersion": "1.0.0",        // newest version in the App Store
    "minSupportedVersion": "1.0.0",  // below this the app shows a hard notice
    "updateUrl": "https://apps.apple.com/app/...",
    "message": "Shown in the in-app update banner."
  }
}
```

## Publishing updated calendar / readings data

1. In the app repo, regenerate: `node scripts/generateCalendar.js`
   (it writes a copy here when this repo is checked out alongside it).
2. Bump `calendar.dataVersion` in `manifest.json` and update `generatedAt`.
3. Commit and push.

Every app picks up the new data on its next launch — no App Store release.

## Announcing a new app version

When a new build ships to the App Store, set `app.latestVersion` (and
`updateUrl`), then commit and push. Older apps then show an "Update available"
banner.
