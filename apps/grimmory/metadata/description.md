# Grimmory

A self-hosted digital library for people who take their reading seriously — an independent community fork of BookLore. Keep your ebooks, comics, and audiobooks on your own server, read them in the built-in browser readers, and sync progress with your Kobo, KOReader, or any OPDS-compatible app.

## Features

- **One library for everything** — EPUB, MOBI, AZW/AZW3, FB2, PDF, CBZ/CBR/CB7 comics, and M4B/M4A/MP3/OPUS audiobooks, all in the same place
- **Built-in readers** — Read PDFs, EPUBs, comics, and audiobooks in the browser with annotations, highlights, and reading-progress tracking
- **Smart shelves** — Custom and rule-based dynamic shelves with tagging and full-text search across your collection
- **Metadata lookup** — Covers, descriptions, reviews, and ratings pulled from Google Books, Open Library, and Amazon, all editable by hand
- **Device sync** — Kobo sync, KOReader progress sync, and OPDS feeds for other e-reader apps
- **BookDrop** — Drop files into a watched folder and Grimmory detects, enriches, and queues them for review and import
- **One-click sharing** — Send any book to a Kindle, an email address, or another user straight from the interface
- **Multi-user & SSO** — Separate shelves, progress, and preferences per user, with local or OIDC authentication
- **Format control** — Watch folders, per-library format priority, and allowed-format restrictions

## First-run setup

1. Open the app and create the admin account.
2. When creating a library, use a directory inside `/books` (for example `/books/ebooks`) — every library must live inside a mounted folder.
3. BookDrop already watches `/bookdrop`; anything dropped there shows up for review in the UI.

## Pointing Grimmory at your books

The app ships with `${APP_DATA_DIR}/books` mounted at `/books`, which starts out empty. To use an existing collection on the host, add a user-config override:

`/root/runtipi/user-config/personal-store/grimmory/docker-compose.yml`

```yaml
services:
  grimmory:
    volumes:
      - /mnt/usb-drive/pcloud-backup/Books:/books
```

Adjust the host path to wherever your books live. As with the Photoview override, the override reuses the container path `/books` and Docker Compose merges volume entries by container path, so it **replaces** the app's `${APP_DATA_DIR}/books` mount instead of adding a second one to the same target.

Grimmory runs as uid/gid `1000`, so the files in that host folder need to be readable and writable by `1000` for imports, renames, and metadata sidecars to work.

Unlike Photoview's read-only photo mount, `/books` must stay **writable**: Grimmory moves, renames, and deletes files inside the library as it imports and organises them. If the library sits on NFS or SMB and you do not want the UI touching files, set `DISK_TYPE=NETWORK` on the `grimmory` service in the same override — reading, metadata, and sync keep working, while destructive file operations are disabled.

## Device sync

- **Kobo** — Point the Kobo's sync URL at `/api/kobo/<sync-token>`, using the per-user sync token the app generates for Kobo sync
- **KOReader / other readers** — Use the OPDS feed at `/api/v1/opds` with an OPDS user's credentials (OPDS users are managed in the app and authenticate over HTTP basic auth)
- **Shelfmark** — Shelfmark (also in this store) can auto-import finished downloads straight into Grimmory

## Configuration

| Variable | Default | Description |
|---|---|---|
| `GRIMMORY_DB_PASSWORD` | auto-generated | Password for the bundled MariaDB `grimmory` user |
| `GRIMMORY_DB_ROOT_PASSWORD` | auto-generated | Password for the bundled MariaDB root user |
| `DISK_TYPE` | `LOCAL` | Set to `NETWORK` when `/books` is an NFS/SMB mount — disables delete/move/rename from the UI |
| `API_DOCS_ENABLED` | `false` | Serves the API reference at `/api/docs` and OpenAPI JSON at `/api/openapi.json` |
| `ALLOWED_ORIGINS` | unset (`*`) | Comma-separated list of allowed CORS origins. Left unset here, so the upstream default applies; set it in the override to restrict browser origins |

`TZ` is set to `America/Toronto`, matching the other apps in this store; change it on the `grimmory` service through the user-config override if you ever need to.

## Data locations

| Path | Content |
|---|---|
| `${APP_DATA_DIR}/data` | App config, metadata cache, thumbnails, generated sync tokens |
| `${APP_DATA_DIR}/books` | Library folder (fallback — use the override above for an existing collection) |
| `${APP_DATA_DIR}/bookdrop` | BookDrop staging folder for automatic import |
| `${APP_DATA_DIR}/database` | MariaDB data directory (shelves, users, reading progress) |

## Resource notes

The app is a Java/Spring service sized for roughly 512 MB of heap (the image sets `-XX:MaxRAMPercentage=60.0`, so it scales with the container limit). Upstream recommends 2 GB RAM and 10 GB+ of storage to run the app and MariaDB together, plus an internet connection for metadata fetching. Initial imports are the busiest moments; the bundled MariaDB uses UTF-8 (`utf8mb4`) tables so non-Latin titles and authors are stored correctly.

## Tech stack

Java (Spring Boot), Angular, MariaDB. `ffprobe` and `kepubify` are bundled in the image for audio inspection and Kobo (kepub) conversion. Licensed under AGPL-3.0.
