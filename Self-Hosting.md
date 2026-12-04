# Self-Hosting

ScholarWatcher is open source (MIT) and runs as a **single binary** next to any **PostgreSQL** database. Database migrations are applied automatically at startup.

## Prerequisites

- [Rust](https://rustup.rs) (stable) to build the binary
- A PostgreSQL database: your own server, or a managed one such as [Neon](https://neon.tech) (free plan available)
- A Discord application with a bot, created on the [Discord Developer Portal](https://discord.com/developers/applications)

## 1. Create the Discord bot

1. On the Developer Portal, create an application and copy its **Application ID**.
2. In **Bot**, create the bot and copy its **token**. No privileged intent is needed.
3. In **OAuth2 → URL Generator**, select the `bot` and `applications.commands` scopes, and the **View Channels**, **Send Messages** and **Embed Links** permissions. Open the generated URL to invite the bot.

## 2. Build

```bash
git clone https://github.com/EAnathos/scholarWatcherForDiscord.git
cd scholarWatcherForDiscord
cargo build --release
```

The binary is `target/release/scholarwatcher`. It has no runtime dependency: you can copy it to a server of the same architecture.

## 3. Configure

```bash
cp .env.example .env
```

The bot reads `.env` from its working directory (or the process environment):

| Variable | Description |
|---|---|
| `DISCORD_TOKEN` | Bot token |
| `DISCORD_APP_ID` | Application ID |
| `ENCRYPTION_KEY` | 64 hexadecimal characters used to encrypt the SerpApi keys stored in the database. Generate it with `openssl rand -hex 32`, and **never change it** afterwards: stored keys would become unreadable |
| `DATABASE_URL` | PostgreSQL connection string, e.g. `postgresql://user:password@host/db?sslmode=require` |
| `LOG_LEVEL` | `debug`, `info` (default), `warn` or `error` |

With Neon, use the **direct** connection string (connection pooling turned off), in a region close to your server.

## 4. Register the slash commands

```bash
./target/release/scholarwatcher register
```

Global registration can take up to an hour to show up. To test on one server, register there instantly:

```bash
./target/release/scholarwatcher register --guild=YOUR_SERVER_ID
```

Run `register` again after each update that changes commands.

> `register` replaces **all** the global commands of the application. Use a Discord application dedicated to ScholarWatcher.

## 5. Run

```bash
./target/release/scholarwatcher
```

Logs are written to the standard output as JSON lines. The bot stops cleanly on `Ctrl+C` or `SIGTERM`.

### As a service

To keep the bot running and restart it at boot, use a process manager. With **systemd** (adapt the paths and user):

```ini
# /etc/systemd/system/scholarwatcher.service
[Unit]
Description=ScholarWatcher Discord bot
After=network-online.target
Wants=network-online.target

[Service]
User=scholarwatcher
WorkingDirectory=/opt/scholarwatcher
ExecStart=/opt/scholarwatcher/scholarwatcher
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable --now scholarwatcher
journalctl -u scholarwatcher -f
```

With **PM2**, the repository provides `ecosystem.config.cjs`, which starts `./bin/scholarwatcher`:

```bash
mkdir -p bin && cp target/release/scholarwatcher bin/
pm2 start ecosystem.config.cjs && pm2 save
```

## Updating

```bash
git pull
cargo build --release
./target/release/scholarwatcher register   # if commands changed
```

Then restart the bot. New migrations run at startup.
