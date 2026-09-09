# Self-Hosting

ScholarWatch is open source and can be self-hosted. The easiest way is with Docker.

## Docker (recommended)

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and Docker Compose
- A Discord bot token from the [Discord Developer Portal](https://discord.com/developers/applications)
- A Discord application client ID

### Setup

1. **Clone the repository**

```bash
git clone https://github.com/EAnathos/scholarWatcherForDiscord.git
cd scholarWatcherForDiscord
```

2. **Configure environment**

Copy the example environment file and fill in your credentials:

```bash
cp .env.example .env
```

Required variables:
- `DISCORD_TOKEN` — your bot token
- `DISCORD_CLIENT_ID` — your application client ID

The `DATABASE_URL` is set automatically by Docker Compose.

3. **Start the bot**

```bash
docker compose up -d
```

This starts both the bot and a PostgreSQL 16 database. Data is persisted in a Docker volume.

4. **Register slash commands**

For all guilds (may take up to an hour to propagate):

```bash
docker compose exec bot node dist/discord/deploy.js
```

For a single guild (instant, good for testing):

```bash
docker compose exec bot node dist/discord/deploy.js --guild=YOUR_GUILD_ID
```

### Updating

```bash
git pull
docker compose up -d --build
```

### Viewing logs

```bash
docker compose logs -f bot
```

## Without Docker

### Prerequisites

- Node.js (LTS recommended)
- PostgreSQL database

### Setup

1. **Clone and install**

```bash
git clone https://github.com/EAnathos/scholarWatcherForDiscord.git
cd scholarWatcherForDiscord
npm install
```

2. **Configure environment**

```bash
cp .env.example .env
```

Set `DISCORD_TOKEN`, `DISCORD_CLIENT_ID`, and `DATABASE_URL` (e.g. `postgresql://user:pass@localhost:5432/scholarwatch`).

3. **Run database migrations**

```bash
npm run prisma:migrate
```

4. **Build and start**

```bash
npm run build
npm start
```

For development with hot reload:

```bash
npm run dev
```

5. **Register slash commands**

```bash
npm run deploy:commands
```

Or for a single guild:

```bash
npm run deploy:commands -- --guild=YOUR_GUILD_ID
```
