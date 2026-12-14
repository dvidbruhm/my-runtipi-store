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
2. When creating a library, pick `/books` (the mounted ebooks folder) — every library folder must be inside a mounted directory.
3. BookDrop already watches `/bookdrop`; anything dropped there shows up for review in the UI.

## Book library

This app is wired directly to the ebook folder in the host's runtipi media directory:

```yaml
# apps/grimmory/docker-compose.yml
services:
  grimmory:
    volumes:
      - ${APP_DATA_DIR}/data:/app/data
      - /root/runtipi/media/data/books/ebooks:/books
      - ${APP_DATA_DIR}/bookdrop:/bookdrop
```

`/root/runtipi/media/data/books/ebooks` on the host (`~/runtipi/media/data/books/ebooks` for the runtipi user) is mounted at `/books` inside the container, read-write. Unlike Photoview's read-only photo mount, it has to be writable: Grimmory moves, renames, and deletes files inside the library as it imports and organises them. It runs as uid/gid `1000`, so those files need to be readable and writable by `1000`. On startup the container chowns the `/books` directory itself (not its contents) to `1000:1000`, so the host folder's ownership changes once; if imports fail or a scan comes back empty, check the files inside with `ls -ln /root/runtipi/media/data/books/ebooks` on the host.

To point it at a different folder, edit that volume line in `apps/grimmory/docker-compose.yml`, commit it, and bump `tipi_version` in `apps/grimmory/config.json` so Runtipi picks the change up on update. Alternatively, override the mount on the server without touching the repo:

`/root/runtipi/user-config/personal-store/grimmory/docker-compose.yml`

```yaml
services:
  grimmory:
    volumes:
      - /some/other/books:/books
```

Docker Compose merges volume entries by container path, so that **replaces** the `/books` mount rather than adding a second one to the same target.

If the library sits on NFS or SMB and you do not want the UI touching files, set `DISK_TYPE=NETWORK` on the `grimmory` service — reading, metadata, and sync keep working, while destructive file operations are disabled.

## Device sync

- **Kobo** — Point the Kobo's sync URL at `/api/kobo/<sync-token>`, using the per-user sync token the app generates for Kobo sync
- **KOReader / other readers** — Use the OPDS feed at `/api/v1/opds` with an OPDS user's credentials (OPDS users are managed in the app and authenticate over HTTP basic auth)
- **Shelfmark** — Shelfmark (also in this store) can auto-import finished downloads straight into Grimmory

## Configuration

| Variable | Default | Description |
|---|---|---|
| `GRIMMORY_DB_PASSWORD` | auto-generated | Password for the bundled MariaDB `grimmory` user |
| `GRIMMORY_DB_ROOT_PASSWORD` | auto-generated | Password for the bundled MariaDB root user |
| `DISK_TYPE` | `LOCAL` | Set to `NETWORK` when the library folder is an NFS/SMB mount — disables delete/move/rename from the UI |
| `API_DOCS_ENABLED` | `false` | Serves the API reference at `/api/docs` and OpenAPI JSON at `/api/openapi.json` |
| `ALLOWED_ORIGINS` | unset (`*`) | Comma-separated list of allowed CORS origins. Left unset here, so the upstream default applies; set it in the override to restrict browser origins |

`TZ` is set to `America/Toronto`, matching the other apps in this store; change it on the `grimmory` service through the user-config override if you ever need to.

## Data locations

| Path | Content |
|---|---|
| `${APP_DATA_DIR}/data` | App config, metadata cache, thumbnails, generated sync tokens |
| `/root/runtipi/media/data/books/ebooks` (host) | Your ebook library, mounted read-write at `/books` |
| `${APP_DATA_DIR}/bookdrop` | BookDrop staging folder for automatic import |
| `${APP_DATA_DIR}/database` | MariaDB data directory (shelves, users, reading progress) |

## Resource notes

The app is a Java/Spring service sized for roughly 512 MB of heap (the image sets `-XX:MaxRAMPercentage=60.0`, so it scales with the container limit). Upstream recommends 2 GB RAM and 10 GB+ of storage to run the app and MariaDB together, plus an internet connection for metadata fetching. Initial imports are the busiest moments; the bundled MariaDB uses UTF-8 (`utf8mb4`) tables so non-Latin titles and authors are stored correctly.

## Tech stack

Java (Spring Boot), Angular, MariaDB. `ffprobe` and `kepubify` are bundled in the image for audio inspection and Kobo (kepub) conversion. Licensed under AGPL-3.0.
