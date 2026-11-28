# BookOrbit

**BookOrbit** is an open-source, self-hosted digital library and reading platform for managing and syncing ebooks, audiobooks, comics, and PDFs across devices.

## Features

- **Multi-format Web Readers:** Built-in readers for EPUB, PDF, CBR/CBZ comics, and M4B/MP3 audiobooks.
- **Device Sync:** Two-way reading progress synchronization with Kobo and KOReader, plus OPDS catalog support.
- **Multi-user & SSO:** User management, permissions, reading analytics, and OIDC/SSO support.
- **Book Requests & Automation:** Integrated workflows for book requests, indexers, and download clients.

## Configuration

- **Books Library Host Path:** Set to the host directory containing your books (default: `/mnt/storage_bulk/media/books`), mounted at `/books` inside the container.
- **PUID / PGID:** Set to match the owner UID/GID of your books directory on the host (default: `1000` / `1000`).
- **Library Browse Root:** Defaults to `/books` so the library creation picker starts at your mounted books folder.
