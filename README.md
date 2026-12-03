# Homelab Scripts

Bash scripts for monitoring, maintaining, and backing up a Debian + Docker Compose server.

## Structure

```text
homelab/
├── .gitignore
├── LICENSE
├── README.md
└── scripts/
    ├── config              # Shared paths, defaults, colors, and helper functions
    ├── config.example.env  # Template for ~/.config/homelab/config.env
    ├── backup.example.env  # Template for ~/.config/homelab/backup.env
    ├── status              # System, SSL, endpoint, container, and storage report
    ├── dps                 # Sorted Docker container and resource table
    ├── maintain            # Package upgrades, Docker/journal cleanup, reboot check
    └── backup              # Encrypted Vaultwarden backup, verification, and pruning
```

Runtime configuration, secrets, logs, and backup archives are stored outside the repository:

| Path | Purpose |
| :--- | :--- |
| `~/.config/homelab/config.env` | Server name, domain, path overrides, and endpoint list |
| `~/.config/homelab/backup.env` | `BACKUP_PASSWORD` for 7-Zip encryption (`chmod 600`) |
| `~/.local/state/homelab/` | Logs for `backup` (`backup.log`) and `maintain` (`maintain.log`) |
| `~/backups/vaultwarden/` | Encrypted `.7z` archives (`chmod 700`) |

## Requirements

- Debian or Ubuntu Linux with `bash` 4.3+
- `docker` (Docker Engine + CLI)
- `sqlite3` (live SQLite snapshots)
- `p7zip-full` or `7zip` (AES-256 encrypted archives)
- `curl` and `openssl` (endpoint and TLS certificate checks)
- `lm-sensors` (optional, for CPU/GPU/NVMe temperatures in `status`)
- `rclone` (optional, for off-site backup sync via `CLOUD_BACKUP_DEST`)

Install on Debian:

```bash
sudo apt update && sudo apt install -y git sqlite3 p7zip-full lm-sensors curl openssl
```

## Installation

1. Clone the repository and make the executable scripts runnable:

```bash
git clone https://github.com/1ofx9/homelab.git ~/homelab
chmod +x ~/homelab/scripts/status ~/homelab/scripts/dps ~/homelab/scripts/maintain ~/homelab/scripts/backup
```

2. Symlink `~/scripts` to `~/homelab/scripts` and add it to `$PATH` in `~/.bashrc` or `~/.zshrc`:

```bash
ln -s ~/homelab/scripts ~/scripts
export PATH="$HOME/scripts:$PATH"
```

3. Create your local config files outside the repo:

```bash
mkdir -p ~/.config/homelab
cp ~/homelab/scripts/config.example.env ~/.config/homelab/config.env
cp ~/homelab/scripts/backup.example.env ~/.config/homelab/backup.env
chmod 600 ~/.config/homelab/backup.env
```

4. Edit `~/.config/homelab/config.env` with your server details and set a strong password in `~/.config/homelab/backup.env`.

## Configuration (`~/.config/homelab/config.env`)

`scripts/config` sources `~/.config/homelab/config.env` if present and falls back to defaults for anything unset.

| Variable | Default | Description |
| :--- | :--- | :--- |
| `SERVER_NAME` | `Homelab` | Title shown in `status` and `maintain` banners |
| `DOMAIN` | `example.com` | Primary domain used for SSL fallback check and endpoint URLs |
| `FALLBACK_TS_IP` | *(empty)* | Fallback Tailscale IP if `tailscale ip -4` returns nothing |
| `HOMELAB_DIR` | `$HOME` | Base directory containing `compose/`, `media/`, and `downloads/` |
| `COMPOSE_DIR` | `$HOMELAB_DIR/compose` | Docker Compose root |
| `DATA_DIR` | `$COMPOSE_DIR/data` | Persistent container data root |
| `MEDIA_DIR` | `$HOMELAB_DIR/media/music` | Music library path scanned by `status` |
| `DOWNLOAD_DIR` | `$HOMELAB_DIR/downloads` | Downloads directory scanned by `status` |
| `BACKUP_DIR` | `$HOME/backups/vaultwarden` | Destination directory for encrypted Vaultwarden archives |
| `VAULTWARDEN_DATA` | `$DATA_DIR/vaultwarden` | Source Vaultwarden data directory for `backup` |
| `CLOUD_BACKUP_DEST` | *(empty)* | Optional `rclone` remote path (e.g. `gdrive:homelab-backups/vaultwarden`) |
| `SERVICE_ORDER` | `()` | Ordered array of container names checked in `status` |
| `SERVICE_URLS` | `()` | Associative array mapping container names to HTTPS URLs |

Any running container with a `dev.dozzle.url` Docker label is also picked up automatically by `status` and `dps`.

## Scripts

### `status`

Prints a full server overview: OS/kernel, uptime, LAN and Tailscale IPs, wildcard SSL certificate days remaining, `/var/run/reboot-required` state, RAM usage bar, CPU load averages, hardware temperatures, concurrent HTTPS endpoint checks with latency, sorted container summary, disk/backup/app-data usage, and pending APT updates.

```text
Usage: status [-f|--fast] [-h|--help]
  -f, --fast    Skip slow media, downloads, and app-data directory scans
  -h, --help    Show help
```

### `dps`

Displays an alphabetically sorted Docker container table with shortened uptime/health strings, CPU%, memory usage, ports, clickable URLs (`dev.dozzle.url` label), and a totals footer. Host-mapped ports are printed normally; internal-only exposed ports are dimmed.

```text
Usage: dps [-f|--fast] [-w|--watch] [-h|--help]
  -f, --fast    Skip live docker stats sampling for instant output
  -w, --watch   Refresh the table every 2 seconds (press 'q' to quit, 'r' to refresh)
  -h, --help    Show help
```

### `maintain`

Runs system and Docker maintenance without touching persistent volumes or container updates (which can be handled separately by Dozzle/Watchtower/Compose):

1. Updates APT lists and upgrades packages (`apt-get upgrade --with-new-pkgs`), removes unused dependencies (`autoremove --purge`), and cleans old `.deb` cache (`autoclean`).
2. Flags any unhealthy Docker containers and prunes dangling images plus unused images and build cache older than 7 days (`until=168h`), preserving recent images for rollbacks.
3. Vacuums `systemd` journal logs to 14 days and deletes leftover `.tmp_*` backup files older than 1 day.
4. Verifies that the latest Vaultwarden backup is under 36 hours old, reports reclaimed disk space, logs to `~/.local/state/homelab/maintain.log`, and prompts to reboot if `/var/run/reboot-required` exists.

```text
Usage: maintain [-n|--dry-run] [-y|--yes] [-h|--help]
  -n, --dry-run Preview pending APT updates, reclaimable Docker space, and journal size
  -y, --yes     Run non-interactively and skip the reboot confirmation prompt
  -h, --help    Show help
```

### `backup`

Creates a verified, AES-256 encrypted backup of Vaultwarden using `flock` to prevent overlapping runs:

1. Snapshots `db.sqlite3` safely while Vaultwarden is running using `sqlite3 .backup` and runs `PRAGMA integrity_check;`.
2. Copies `rsa_key*`, `attachments/`, `sends/`, and `config.json`.
3. Compresses everything into a hidden temporary archive (`-t7z -mhe=on -mx=7 -mmt=on`), tests the archive with `7z t`, and atomically moves it to `vaultwarden_DDMMYYYY.7z` (`chmod 600`).
4. Prunes archives older than 14 days while always keeping at least the 3 newest backups.
5. Syncs `.7z` archives to `CLOUD_BACKUP_DEST` via `rclone` if configured.
6. Logs results to `~/.local/state/homelab/backup.log`.

```text
Usage: backup [-l|--list] [-v|--verify] [-s|--sync] [-h|--help]
  (no args)     Create, verify, prune, and sync Vaultwarden backups
  -l, --list    List saved backup archives with sizes and timestamps
  -v, --verify  Test decryption and integrity of the latest archive
  -s, --sync    Sync existing local backups to CLOUD_BACKUP_DEST via rclone
  -h, --help    Show help
```

## Scheduling Automated Backups

Add a daily 3:00 AM cron job:

```bash
(crontab -l 2>/dev/null | grep -v "/scripts/backup"; echo "0 3 * * * $HOME/scripts/backup > /dev/null 2>&1") | crontab -
```

## Restoring a Backup

1. Copy the desired archive off the server:

```bash
scp user@<SERVER_IP>:~/backups/vaultwarden/vaultwarden_*.7z ./
```

2. Test or extract the archive using 7-Zip and the password from `~/.config/homelab/backup.env`:

```bash
7z x vaultwarden_DDMMYYYY.7z -o./restore
```
