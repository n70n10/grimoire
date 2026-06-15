# AzerothCore — Multi-Instance Setup Guide

## Overview

This guide sets up AzerothCore WotLK 3.3.5a with a clean separation between building and
running, supporting multiple independent instances (e.g. `acore-solo`, `acore-ff`,
`acore-test`) that share the same compiled binaries but have isolated databases and
configurations.

**Architecture:**
- A **Distrobox build container** (Ubuntu 22.04) compiles AzerothCore once. You enter it
  only to build or update.
- A minimal **runtime Docker image** (Ubuntu 22.04) runs the servers. It has no build
  toolchain — just the runtime libraries.
- **Docker Compose** manages each instance: one base `docker-compose.yml` defines all
  services; per-instance override files specify only what differs.
- The **entrypoint script** copies the upstream `.conf.dist` and appends all module
  configs into it, then launches the binary. All configuration is injected via
  AzerothCore's native `AC_*` environment variable convention.
- Each instance has its **own isolated MySQL container**, so databases use the standard
  AzerothCore names (`acore_auth`, `acore_world`, `acore_characters`) in every instance
  without conflict.

> **Note:** As of September 19, 2024, AzerothCore no longer supports MariaDB. MySQL 8.0
> is required.

---

## AzerothCore environment variable convention

AzerothCore natively reads environment variables to override config values. The conversion
rules from config key to env var are:

1. Prefix with `AC_`
2. Convert the entire key to uppercase
3. Replace all dots (`.`) with underscores (`_`)
4. Insert an underscore wherever a lowercase letter is followed by an uppercase letter
   (CamelCase split)

Examples:

| `worldserver.conf` key          | Environment variable                    |
|---------------------------------|-----------------------------------------|
| `Rate.Drop.Item.Poor`           | `AC_RATE_DROP_ITEM_POOR`                |
| `PlayerLimit`                   | `AC_PLAYER_LIMIT`                       |
| `LogDB.Opt.ClearTime`           | `AC_LOG_DB_OPT_CLEAR_TIME`              |
| `LoginDatabaseInfo`             | `AC_LOGIN_DATABASE_INFO`                |
| `DataDir`                       | `AC_DATA_DIR`                           |

This means any config value can be overridden per instance without touching config files.

---

## Directory layout

```
~/azerothcore/
├── docker/
│   ├── Dockerfile          # runtime image definition
│   ├── entrypoint.sh       # conf.dist copy + module config merge + server launch
│   └── mysql-init.sql      # creates databases and acore user on first run
├── source/                 # git clone of AzerothCore + modules
├── build/                  # cmake build directory
├── server/                 # compiled output (binaries, conf.dist files)
│   ├── bin/
│   └── etc/
│       └── modules/
├── data/                   # shared client data (maps, vmaps, mmaps, DBC)
├── docker-compose.yml      # base service definitions
└── instances/
    ├── acore-solo/
    │   ├── docker-compose.override.yml
    │   └── mysql-data/
    ├── acore-ff/
    │   ├── docker-compose.override.yml
    │   └── mysql-data/
    └── acore-test/
        ├── docker-compose.override.yml
        └── mysql-data/
```

---

## Step 1 — Prepare host directories

```bash
mkdir -p ~/azerothcore/{docker,source,build,server,data}
mkdir -p ~/azerothcore/instances/{acore-solo,acore-ff,acore-test}/mysql-data
```

---

## Step 2 — Build container

Create a Distrobox container for compiling. It shares your `$HOME` so the compiled output
lands directly in `~/azerothcore/server/` on the host:

```bash
distrobox create \
  --name acore-build \
  --image ubuntu:22.04 \
  --additional-flags "--privileged"

distrobox enter acore-build
```

> **All commands in steps 3–5 run inside the build container.**

---

## Step 3 — Install build dependencies

```bash
sudo apt update && sudo apt upgrade -y

sudo apt install -y \
  git cmake make gcc g++ clang \
  libssl-dev zlib1g-dev libboost-all-dev \
  libmysqlclient-dev \
  mysql-client \
  libreadline-dev \
  p7zip-full libncurses-dev curl wget
```

Note: only `mysql-client` is needed here, not `mysql-server` — the database runs in
Docker at runtime.

---

## Step 4 — Clone AzerothCore and modules

```bash
cd ~/azerothcore/source

git clone https://github.com/mod-playerbots/azerothcore-wotlk.git .

cd modules

git clone https://github.com/mod-playerbots/mod-playerbots.git
git clone https://github.com/NathanHandley/mod-ah-bot-plus.git
git clone https://github.com/azerothcore/mod-aoe-loot.git
git clone https://github.com/azerothcore/mod-transmog.git
git clone git@github.com:n70n10/mod-autolearn.git
git clone git@github.com:n70n10/mod-talentmaster.git
```

---

## Step 5 — Build

```bash
cd ~/azerothcore/build

cmake ../source \
  -DCMAKE_INSTALL_PREFIX="$HOME/azerothcore/server" \
  -DCMAKE_C_COMPILER=clang \
  -DCMAKE_CXX_COMPILER=clang++ \
  -DWITH_WARNINGS=0 \
  -DTOOLS_BUILD=db-only \
  -DSCRIPTS=static \
  -DMODULES=static

make -j$(nproc)
make install
```

Binaries land in `~/azerothcore/server/bin/` and default configs in
`~/azerothcore/server/etc/`. You can now exit the build container:

```bash
exit
```

---

## Step 6 — Download client data

Back on the **host**, download pre-extracted maps, vmaps, mmaps, and DBC files from
[wowgaming/client-data](https://github.com/wowgaming/client-data):

```bash
cd ~/azerothcore/data

wget https://github.com/wowgaming/client-data/releases/download/v19/data.zip
7z x data.zip
rm data.zip
```

Check https://github.com/wowgaming/client-data/releases for a newer version and
substitute the tag if needed.

---

## Step 7 — Runtime Docker image

### `~/azerothcore/docker/entrypoint.sh`

Copies the upstream `.conf.dist` and appends all module configs into it before launching.
All configuration is handled via AzerothCore's native `AC_*` environment variable support:

```bash
#!/usr/bin/env bash
set -e

CMD="${1:-worldserver}"
CONF_OUT="/tmp/${CMD}.conf"

# Copy main conf
cp "/azerothcore/etc/${CMD}.conf.dist" "$CONF_OUT"

# Append all module configs into the main conf
find /azerothcore/etc/modules -name "*.conf.dist" 2>/dev/null | while read -r src; do
    echo "" >> "$CONF_OUT"
    cat "$src" >> "$CONF_OUT"
done

if [ ! -f "$CONF_OUT" ]; then
  echo "ERROR: config not found at $CONF_OUT"
  exit 1
fi

exec "/azerothcore/bin/${CMD}" -c "$CONF_OUT"
```

```bash
chmod +x ~/azerothcore/docker/entrypoint.sh
```

### `~/azerothcore/docker/mysql-init.sql`

Runs once when `mysql-data` is empty. Creates the acore user and all required databases:

```sql
CREATE USER IF NOT EXISTS 'acore'@'%' IDENTIFIED BY 'acore';
GRANT ALL PRIVILEGES ON *.* TO 'acore'@'%';

CREATE DATABASE IF NOT EXISTS acore_auth       DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE IF NOT EXISTS acore_world      DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE IF NOT EXISTS acore_characters DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE IF NOT EXISTS acore_playerbots DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

FLUSH PRIVILEGES;
```

### `~/azerothcore/docker/Dockerfile`

```dockerfile
FROM ubuntu:22.04

RUN apt-get update && apt-get install -y --no-install-recommends \
    libssl3 \
    libboost-all-dev \
    libmysqlclient21 \
    libncurses6 \
    mysql-client \
    && rm -rf /var/lib/apt/lists/*

COPY entrypoint.sh /entrypoint.sh

ENTRYPOINT ["/entrypoint.sh"]
```

Build the image:

```bash
docker build -t acore-runtime ~/azerothcore/docker/
```

---

## Step 8 — Base Docker Compose

### `~/azerothcore/docker-compose.yml`

```yaml
services:
  database:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:-root}
    volumes:
      - ./docker/mysql-init.sql:/docker-entrypoint-initdb.d/01-acore-user.sql:ro
    ports:
      - "3306:3306"
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "root", "-proot"]
      interval: 5s
      timeout: 5s
      retries: 10
      start_period: 30s
    restart: unless-stopped

  authserver:
    image: acore-runtime
    command: authserver
    depends_on:
      database:
        condition: service_healthy
    environment:
      AC_LOGIN_DATABASE_INFO: "database;3306;acore;acore;acore_auth"
      AC_SOURCE_DIRECTORY: "/azerothcore/source"
    volumes:
      - ./server/bin:/azerothcore/bin:ro
      - ./server/etc:/azerothcore/etc:ro
      - ./source:/azerothcore/source:ro
    ports:
      - "3724:3724"
    restart: unless-stopped
    tty: true
    stdin_open: true

  worldserver:
    image: acore-runtime
    command: worldserver
    depends_on:
      database:
        condition: service_healthy
      authserver:
        condition: service_started
    environment:
      AC_LOGIN_DATABASE_INFO: "database;3306;acore;acore;acore_auth"
      AC_WORLD_DATABASE_INFO: "database;3306;acore;acore;acore_world"
      AC_CHARACTER_DATABASE_INFO: "database;3306;acore;acore;acore_characters"
      AC_PLAYERBOTS_DATABASE_INFO: "database;3306;acore;acore;acore_playerbots"
      AC_SOURCE_DIRECTORY: "/azerothcore/source"
      AC_DATA_DIR: "/azerothcore/data"
    volumes:
      - ./server/bin:/azerothcore/bin:ro
      - ./server/etc:/azerothcore/etc:ro
      - ./source:/azerothcore/source:ro
      - ./data:/azerothcore/data:ro
    ports:
      - "8085:8085"
    restart: unless-stopped
    tty: true
    stdin_open: true
```

MySQL is exposed on port `3306` so third-party tools (DBeaver, MySQL Workbench, etc.) can
connect to `127.0.0.1:3306` with credentials `acore`/`acore`. Since instances run
exclusively there are no port conflicts.

---

## Step 9 — Instance override files

Each instance only needs to specify which `mysql-data` directory to use. Any per-instance
config tuning uses AzerothCore's native `AC_*` convention in the worldserver environment
block.

### `~/azerothcore/instances/acore-solo/docker-compose.override.yml`

```yaml
services:
  database:
    volumes:
      - ./mysql-data:/var/lib/mysql
```

### `~/azerothcore/instances/acore-ff/docker-compose.override.yml`

```yaml
services:
  database:
    volumes:
      - ./mysql-data:/var/lib/mysql
```

### `~/azerothcore/instances/acore-test/docker-compose.override.yml`

```yaml
services:
  database:
    volumes:
      - ./mysql-data:/var/lib/mysql
```

Example of per-instance tuning in an override:

```yaml
services:
  database:
    volumes:
      - ./mysql-data:/var/lib/mysql
  worldserver:
    environment:
      AC_RATE_XP_KILL: 3
      AC_RATE_XP_QUEST: 5
      AC_PLAYER_LIMIT: 10
```

---

## Step 10 — First launch and database import

AzerothCore creates and populates its databases automatically on first worldserver startup.
This downloads the world DB (~500 MB) and takes several minutes.

Launch an instance with a project name to keep container names distinct:

```bash
docker compose \
  -f ~/azerothcore/docker-compose.yml \
  -f ~/azerothcore/instances/acore-solo/docker-compose.override.yml \
  --project-name acore-solo \
  up
```

Watch the worldserver output — when you see `World initialized` the import is complete and
the server is ready. Press `Ctrl+C` to stop, then relaunch detached:

```bash
docker compose \
  -f ~/azerothcore/docker-compose.yml \
  -f ~/azerothcore/instances/acore-solo/docker-compose.override.yml \
  --project-name acore-solo \
  up -d
```

To attach to the worldserver console for GM commands:

```bash
docker attach acore-solo-worldserver-1
```

Detach without stopping with `Ctrl+P Ctrl+Q`.

---

## Step 11 — Fish helper

Add to `~/.config/fish/functions/ac.fish`:

```fish
function ac
    set instance $argv[1]
    set cmd $argv[2..]

    # Non-instance commands
    if test "$instance" = update
        distrobox enter acore-build -- bash -c "
            set -e
            cd ~/azerothcore/source && git pull
            cd ~/azerothcore/source/modules
            for d in */; do git -C \"\$d\" pull; done
            cd ~/azerothcore/build
            make -j\$(nproc) && make install
        "
        return
    end

    if test -z "$instance"
        echo "Usage: ac <instance> [up|down|logs|console|backup|restore|ps]"
        echo "       ac update"
        echo "Instances: acore-solo, acore-ff, acore-test"
        return 1
    end

    set base ~/azerothcore/docker-compose.yml
    set override ~/azerothcore/instances/$instance/docker-compose.override.yml

    if not test -f $override
        echo "Unknown instance: $instance"
        return 1
    end

    set compose docker compose -f $base -f $override --project-name $instance

    switch $cmd[1]
        case up
            $compose up -d $cmd[2..]
        case down
            $compose down
        case logs
            $compose logs -f $cmd[2..]
        case console
            docker attach {$instance}-worldserver-1
        case ps
            $compose ps
        case backup
            set backupdir ~/azerothcore/instances/$instance/backups
            mkdir -p $backupdir
            set outfile $backupdir/backup-(date +%Y%m%d-%H%M%S).sql
            docker exec {$instance}-database-1 mysqldump \
                -u acore -pacore \
                --databases acore_auth acore_characters \
                > $outfile
            and echo "Backup saved to $outfile"
        case restore
            if test -z "$cmd[2]"
                echo "Usage: ac $instance restore <path-to-backup.sql>"
                return 1
            end
            docker exec -i {$instance}-database-1 mysql \
                -u acore -pacore \
                < $cmd[2]
            and echo "Restore complete"
        case '*'
            $compose $cmd
    end
end
```

Usage:

```fish
ac update                          # pull source + modules, rebuild, reinstall
ac acore-solo up                   # start instance in background
ac acore-solo down                 # stop instance
ac acore-solo logs                 # follow all logs
ac acore-solo logs worldserver     # follow worldserver only
ac acore-solo console              # attach to worldserver GM console
ac acore-solo ps                   # container status
ac acore-solo backup               # back up auth + characters DBs
ac acore-solo restore ~/azerothcore/instances/acore-solo/backups/backup-20260101-120000.sql
```

---

## Backups

The world database is large and always recoverable by re-running the worldserver DB
import, so it is excluded from backups. Only the auth and characters databases need
regular snapshots.

Backups are plain SQL dumps produced with `mysqldump` against the live database — no
downtime required. They are saved to
`~/azerothcore/instances/<instance>/backups/backup-YYYYMMDD-HHMMSS.sql`.

### Take a backup

```fish
ac acore-solo backup
```

### Restore a backup

The database container must be running. The worldserver and authserver do not need to be:

```fish
ac acore-solo down
ac acore-solo up database

ac acore-solo restore ~/azerothcore/instances/acore-solo/backups/backup-20260101-120000.sql

ac acore-solo up
```

### Scheduled backups

Create two systemd user unit files:

`~/.config/systemd/user/acore-backup@.service`

```ini
[Unit]
Description=AzerothCore backup for %i

[Service]
Type=oneshot
ExecStart=/usr/bin/fish -c "ac %i backup"
```

`~/.config/systemd/user/acore-backup@.timer`

```ini
[Unit]
Description=Daily AzerothCore backup for %i

[Timer]
OnCalendar=daily
Persistent=true

[Install]
WantedBy=timers.target
```

Enable for each instance:

```bash
systemctl --user enable --now acore-backup@acore-solo.timer
systemctl --user enable --now acore-backup@acore-ff.timer
```

Prune old backups periodically:

```bash
find ~/azerothcore/instances/acore-solo/backups -name "*.sql" -mtime +30 -delete
```

---

## Updating

### Update binaries

Use the fish helper to pull all sources and rebuild in one step:

```fish
ac update
```

This enters the build container, pulls the core and all modules, rebuilds, and installs.
DB migrations are applied automatically on the next instance startup:

```fish
ac acore-solo down && ac acore-solo up
```

### Update client data

```bash
cd ~/azerothcore/data
rm -rf cameras dbc maps mmaps vmaps

wget https://github.com/wowgaming/client-data/releases/download/vXX/data.zip
7z x data.zip && rm data.zip
```

Replace `vXX` with the latest tag from
https://github.com/wowgaming/client-data/releases.

### Rebuild the runtime image

Only needed if the Dockerfile or its dependencies change:

```bash
docker build --no-cache -t acore-runtime ~/azerothcore/docker/
```
