# MariaDB on Podman

A ready-to-go setup for running MariaDB in a rootless Podman container, with
persistent storage, a tuned config file, and systemd auto-start.

```
mariadb-podman/
├── .env.example          # copy to .env, holds the root password
├── config/
│   └── my.cnf             # custom server config, mounted into the container
├── compose/
│   └── mariadb.yml        # podman-compose file (good for local dev)
└── quadlet/
    └── mariadb.container  # systemd quadlet unit (recommended for always-on use)
```

You only need **one** of `compose/mariadb.yml` or `quadlet/mariadb.container`,
not both. Compose is quicker to get running and to tear down; Quadlet is the
modern, native way to have Podman managed by systemd (auto-restart, boot
start, logs in `journalctl`). Pick whichever fits your use case — instructions
for both are below.

---

## Prerequisites

- Podman 4.4+ (for Quadlet support) — check with `podman --version`
- `podman-compose` if you want to use the compose workflow:
  `pip install podman-compose` or your distro's package
- SELinux systems (Fedora, RHEL, CentOS): the `:Z` suffix on the config
  volume mount (already included below) relabels the file so the container
  can read it — don't remove it.

## 1. Set your root password

```bash
cd mariadb-podman
cp .env.example .env
# edit .env and set a real MYSQL_ROOT_PASSWORD
```

The password now lives only in `.env`, which is git-ignored (add it to
`.gitignore` if you version-control this folder) — it's no longer hardcoded
in the compose/unit file.

---

## 2. Option A — Quick start with podman-compose

```bash
cd compose
podman-compose -f mariadb.yml up -d
```

Check it's healthy:

```bash
podman-compose -f mariadb.yml ps
podman logs -f mariadb_server
```

Stop / remove:

```bash
podman-compose -f mariadb.yml down       # stop, keep data
podman-compose -f mariadb.yml down -v    # stop, delete data volume too
```

---

## 3. Option B — Always-on service with Podman Quadlet (recommended)

Quadlet lets systemd manage the container directly — no more guessing
container names or hand-writing fragile unit files that call
`podman start <container>`.

1. Copy the unit into your user's Quadlet directory:

   ```bash
   mkdir -p ~/.config/containers/systemd
   cp quadlet/mariadb.container ~/.config/containers/systemd/
   ```

2. The unit references `%h/mariadb-podman/...` (your home directory). Either
   move this whole `mariadb-podman` folder to `~/mariadb-podman`, or edit the
   `EnvironmentFile=` and `Volume=` paths in the copied unit to match wherever
   you keep it.

3. Reload systemd and start it:

   ```bash
   systemctl --user daemon-reload
   systemctl --user start mariadb.service
   systemctl --user status mariadb.service
   ```

   No `systemctl enable` needed — the `[Install]` section in the quadlet file
   handles that automatically once you `daemon-reload`.

4. So the service also starts on boot without you being logged in (important
   for rootless containers):

   ```bash
   loginctl enable-linger $USER
   ```

Running as a **system-wide** (root) service instead? Put the file in
`/etc/containers/systemd/` instead, replace every `%h/mariadb-podman/...`
path with an absolute path (e.g. `/opt/mariadb-podman/...`), change
`WantedBy=default.target` to `WantedBy=multi-user.target`, and use
`systemctl` (no `--user`) for the commands above.

---

## Connecting to the database

```bash
# from the host, using the mariadb client
mariadb -h 127.0.0.1 -P 3306 -u root -p

# or exec straight into the running container
podman exec -it mariadb_server mariadb -u root -p
```

You'll be prompted for the password you put in `.env`. Avoid passing
passwords on the command line with `-p<password>` — it ends up in your shell
history and in `ps` output for other users on the box to see.

Create an application user instead of using root for everyday connections:

```sql
CREATE USER 'myapp_user'@'%' IDENTIFIED BY 'a-strong-password';
CREATE DATABASE myapp;
GRANT ALL PRIVILEGES ON myapp.* TO 'myapp_user'@'%';
FLUSH PRIVILEGES;
```

---

## Backup and restore

```bash
# backup
podman exec mariadb_server mariadb-dump -u root -p --all-databases > backup.sql

# restore
podman exec -i mariadb_server mariadb -u root -p < backup.sql
```

## Data persistence

Data lives in the named volume `mariadb_data`, managed by Podman (not a bind
mount into a `../data` folder), so it survives container recreation and
image updates:

```bash
podman volume inspect mariadb_data
```

## Troubleshooting

- **Container won't start / "port already in use"** — something else on the
  host is already listening on 3306. Check with `ss -ltnp | grep 3306` or
  change the published port in the compose/quadlet file.
- **`Access denied for user 'root'`** — the root password is only set the
  *first* time the data volume is initialized. If you changed `.env` after
  the first run, it won't retroactively apply; reset it inside MySQL or wipe
  the volume for a fresh start (`podman-compose down -v`, dev environments
  only — this deletes all data).
- **Permission denied reading `my.cnf` (SELinux hosts)** — make sure the `:Z`
  suffix is present on that volume line.

---

## What changed from the original files

- **Password** moved out of the compose file and into a gitignored `.env`.
- **Image tag** pinned to `mariadb:11.4` instead of `latest`, so upgrades are
  a deliberate choice, not a surprise on next `pull`.
- **Named volume** (`mariadb_data`) instead of a relative bind mount, so the
  data directory isn't tied to wherever you happen to check this repo out.
- **Port** bound to `127.0.0.1:3306` only, not all interfaces — expose it
  more broadly only if you actually need remote access, and prefer a VPN or
  SSH tunnel over opening 3306 to the world.
- **`my.cnf`**: removed a duplicated `[mysqld]` section, fixed the `[client]`
  socket path (it was pointed at `/var/log/mysql.sock`, which isn't even a
  valid runtime socket location), dropped the query cache settings (largely
  counter-productive under concurrency and off by default in modern
  MariaDB), and brought `max_connections` down from 10000 to a sane default
  you can raise deliberately.
- **systemd unit**: replaced the hand-written `.service` file — which called
  `podman start deploy_mariadb_server_1`, a container name that depends on
  exactly which compose tool and folder name you used — with a Podman
  Quadlet `.container` unit. Quadlet is Podman's native systemd integration,
  so there's no name-guessing and it also gets a proper healthcheck and
  restart policy.
