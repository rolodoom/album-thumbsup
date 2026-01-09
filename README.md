# Photo Album Generator (Thumbsup + Docker)

This repository generates a **static photo album website** using **Thumbsup**
executed via **Docker Compose**.

---

## Requirements

- Linux
- Docker
- Docker Compose v2 (`docker compose`)
- A user with permission to run Docker
- nodejs for live-server

---

## Project Structure

```text
album/
├── bin/                # Shell script for docker compose
├── photos/             # Source photos (input)
│   ├── 2023-trip/
│   ├── 2024-christmas/
│   └── family/
├── dist/               # Generated static site (output)
├── docker-compose.yml
├── package-lock.json
├── package.json
├── .env
└── README.md
```

### Albums logic

- **Each folder inside `photos/` is an album**
- Subfolders become sub-albums
- Folder names are used as album titles by default

---

## Environment variables (UID/GID)

Docker containers run as `root` by default.  
To ensure generated files are owned by your local user, UID and GID are passed explicitly.

Create a `.env` file:

```env
UID=1000
GID=1000
```

Adjust values if your user ID is different:

```bash
id -u
id -g
```

Docker Compose automatically loads this file.

---

## docker-compose.yml

This project uses **Docker Compose v2** and does **not** use the deprecated `version:` field.

```yaml
services:
  thumbsup:
    image: ghcr.io/thumbsup/thumbsup
    container_name: thumbsup-build
    user: '${UID}:${GID}'
    volumes:
      - ./photos:/input:ro
      - ./dist:/output
      - ./bin/run.sh:/run.sh:ro
    command: ['sh', '/run.sh']
```

---

## Build the album

### 1. Create the output directory (IMPORTANT)

Thumbsup uses an internal SQLite database during the build process.
The output directory **must exist and be writable** before running the container.

Run this **once** on the host:

```bash
mkdir -p dist
```

Make sure it is owned by your user:

```bash
ls -ld dist
```

---

### 2. Run the build

This is **not a service**, so **do NOT use** `docker compose up`.

Run:

```bash
docker compose run --rm thumbsup
```

### What happens

1. A temporary container is created
2. Thumbsup scans `photos/`
3. A static site is generated into `dist/`
4. A local SQLite DB (`thumbsup.db`) is created in `dist/`
5. The container exits and is removed

---

## Deploy

The `dist/` directory contains a complete static website.

Upload it to your web server or local deploy on http://127.0.0.1:8080/ using:

```sh
npm i
npm run serve
```

---

## Notes

- `photos/` is mounted read-only
- `dist/` is safe to delete and regenerate
- No data is stored inside containers
- Ideal for CI/CD pipelines
