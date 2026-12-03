# homelab

Bash scripts I use to check, maintain, and back up a Debian + Docker Compose server.

## Scripts

All scripts live in `scripts/` (symlinked to `~/scripts` in `$PATH`) and source `scripts/config` for shared paths, colors, and helpers.

- `status` — host info, Tailscale IP, SSL cert expiry, thermals, endpoint checks, containers, and disk usage (`-f` skips folder scans)
- `dps` — sorted `docker ps` + live CPU/RAM table with ports and URLs (`-f` skips stats, `-w` watches every 2s)
- `maintain` — `apt` updates, old Docker image/build cache cleanup (>7d), journald vacuum (14d), backup check, and reboot prompt (`-n` dry run, `-y` non-interactive)
- `backup` — live `sqlite3` Vaultwarden snapshot encrypted with `7z` (`-mhe=on`), keeps 14 days / min 3 archives (`-l` lists backups, `-v` tests latest archive)
- `config` — shared paths, helpers, and defaults (reads overrides from `~/.config/homelab/config.env`)

## Setup

Install dependencies:

```bash
sudo apt update && sudo apt install -y git sqlite3 p7zip-full lm-sensors curl
```

Clone and symlink `~/scripts`:

```bash
git clone https://github.com/1ofx9/homelab.git ~/homelab
chmod +x ~/homelab/scripts/status ~/homelab/scripts/dps ~/homelab/scripts/maintain ~/homelab/scripts/backup
ln -s ~/homelab/scripts ~/scripts
```

Add `~/scripts` to `$PATH` in `~/.zshrc` or `~/.bashrc`:

```bash
export PATH="$HOME/scripts:$PATH"
```

Create local config and backup password outside the repo:

```bash
mkdir -p ~/.config/homelab
cp ~/homelab/scripts/config.example.env ~/.config/homelab/config.env
cp ~/homelab/scripts/backup.example.env ~/.config/homelab/backup.env
chmod 600 ~/.config/homelab/backup.env
```

Edit both files in `~/.config/homelab/` with your domain, service URLs, and backup password.

## Automated Backups

Run daily at 3:00 AM via cron:

```bash
(crontab -l 2>/dev/null | grep -v "/scripts/backup"; echo "0 3 * * * $HOME/scripts/backup > /dev/null 2>&1") | crontab -
```

Logs go to `~/.local/state/homelab/`.

## Restoring a Backup

Copy an archive from the server and extract it with 7-Zip using the password in `~/.config/homelab/backup.env`:

```bash
scp user@<SERVER_IP>:~/backups/vaultwarden/*.7z ./
```
