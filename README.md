# WordPress Blog Quickstart

## Table of Contents
- [Overview](#overview)
- [Architecture](#architecture)
- [Quickstart](#quickstart)
- [Usage](#usage)
- [Configuration Reference](#configuration-reference)
- [Testing & Validation](#testing--validation)
- [Troubleshooting](#troubleshooting)

## Overview
This repository hosts a reproducible setup for running a personal WordPress blog without any manual installation. It uses Docker to provision both the WordPress application and its MariaDB database, so you can bootstrap a new blog, back it up, or migrate it to another host with only a few commands. The repo intentionally contains only infrastructure and documentation; the actual WordPress content lives in Docker volumes.

## Architecture
- `compose.yml` orchestrates two services:
  - `wordpress`: the official WordPress Apache image, exposed on port `8080`
  - `db`: a MariaDB instance that stores WordPress data
- Named volumes (`wp_data`, `db_data`) persist uploads, plugins, and database records across restarts.
- A shared Docker bridge network (`wp_net`) keeps both services isolated but reachable.
- Runtime secrets and credentials are injected via an `.env` file that never leaves your machine (see `env.example` for defaults).

## Quickstart
Prerequisites:
- Docker Engine 24+ and Docker Compose plugin (or Docker Desktop) installed
- Port `8080` available on the host machine

Steps:
1. Duplicate `env.example` to `.env` and update the values to match your desired admin user, passwords, and site metadata.
2. Start the stack:
   ```bash
   docker compose -f compose.yml up -d
   ```
3. Visit `http://localhost:8080` (or your server’s IP) and finish the WordPress web installer using the credentials from your `.env`.

To stop the stack without losing data, run:
```bash
docker compose -f compose.yml down
```
The volumes keep your content intact until you explicitly remove them.

## Usage
### Environment management
- Never commit `.env`; store your production credentials locally or in a secrets manager.
- For new environments, copy `env.example`, adjust values, and rerun `docker compose up -d`. The compose file uses `${VAR:-default}` fallbacks so missing keys still boot with safe defaults.
- Recommended variables for customization:
  - `WP_DB_NAME`, `WP_DB_USER`, `WP_DB_PASSWORD` for database credentials
  - `WP_ADMIN_USER`, `WP_ADMIN_PASSWORD`, `WP_ADMIN_EMAIL` for first admin login
  - `WP_SITE_URL`, `WP_HOME_URL` to match a custom domain
  - `WP_DEBUG` to toggle debug mode (`true` or `false`)

### Reproducing the setup elsewhere
1. Clone this repository on the new host.
2. Copy your trusted `.env` (or create a new one) and move any backups of `wp_data` / `db_data` if needed.
3. Run `docker compose -f compose.yml up -d`.
4. Update DNS or firewall rules so the new host’s port 8080 is reachable.

### Maintenance tasks
- **Upgrades**: Pull newer images (`docker compose -f compose.yml pull`) and recreate (`docker compose -f compose.yml up -d`).
- **Backups**: Snapshot the volumes (`docker run --rm -v wp_blog_db_data:/var/lib/mysql ...`) or use your preferred backup tooling.
- **Plugin/theme management**: Install plugins through the WordPress dashboard; they are persisted in `wp_data`.

## Configuration Reference
| Variable | Purpose | Default |
| --- | --- | --- |
| `WP_DB_NAME` | Database schema used by WordPress | `wordpress` |
| `WP_DB_USER` | Database user for WordPress | `wp_user` |
| `WP_DB_PASSWORD` | Password for the database user | `wp_password` |
| `WP_ADMIN_USER` | Initial WP admin username | `admin` |
| `WP_ADMIN_PASSWORD` | Initial WP admin password | `change_me_admin` |
| `WP_ADMIN_EMAIL` | Admin email for notifications | `admin@example.com` |
| `WP_SITE_URL` | Public URL used for WordPress site URL | `http://localhost:8080` |
| `WP_HOME_URL` | Home URL (front-end) | `http://localhost:8080` |
| `WP_DEBUG` | Enables WP debug mode (`true/false`) | `false` |

Critical secrets (passwords, tokens) belong only in your `.env` file or a secrets manager. All environment variables follow `UPPER_CASE_WITH_UNDERSCORE` naming, and the compose file references them using `${VAR}` syntax per the checklist guidelines.

## Testing & Validation
Before submitting or deploying, verify:
1. `http://<server-ip>:8080` serves the WordPress setup wizard.
2. Login with the configured admin credentials works.
3. Restart the stack (`docker compose down && docker compose up -d`) and confirm posts/uploads remain.
4. Containers restart automatically on failure (`restart: unless-stopped`).

## Troubleshooting
- **Port already in use**: Change the `8080:80` mapping inside `compose.yml` to a free port (`9090:80`, etc.).
- **Database connection errors**: Ensure `WP_DB_*` values are consistent and the `db` service is healthy (`docker compose ps`).
- **File permission issues on Linux**: Run `sudo chown -R $USER:$USER ./` before starting or adjust volume permissions to match your UID.

