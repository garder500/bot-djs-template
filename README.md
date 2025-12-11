# bot-djs-v15-template

A Discord bot built with discord.js v15, Prisma, and Bun.

## Features

- 🚀 Built with [Bun](https://bun.sh/) for fast performance
- 🤖 Discord.js v15 for Discord API integration
- 💾 Prisma ORM with SQLite database (LibSQL)
- 📝 TypeScript for type safety
- 🔄 Hot reload during development
- 🛠️ devenv support for easy development environment setup

## Prerequisites

- [Bun](https://bun.sh/) v1.0 or higher
- A Discord Bot Token (from [Discord Developer Portal](https://discord.com/developers/applications))

## Setup (Without devenv)

### 1. Install Bun

```bash
curl -fsSL https://bun.sh/install | bash
```

### 2. Clone and Install Dependencies

```bash
git clone <your-repo-url>
cd etna-bot
bun install
```

### 3. Configure Environment Variables

Copy the example environment file and configure your bot token:

```bash
cp .env.example .env
```

Edit `.env` and add your Discord bot token:

```env
DISCORD_TOKEN=your_actual_discord_bot_token_here
DATABASE_URL="file:./dev.db"
```

### 4. Setup Database

Initialize the Prisma database:

```bash
bun run db:generate
bun run db:migrate
```

### 5. Run the Bot

Development mode (with hot reload):
```bash
bun run dev
```

Production mode:
```bash
bun run start
```

## Development with devenv

This project includes [devenv.sh](https://devenv.sh/) configuration for an easy development environment setup with all dependencies.

### Using devenv

1. Install devenv (if not already installed):
```bash
# On macOS/Linux
curl -fsSL https://get.devenv.sh | sh
```

2. Enter the development environment:
```bash
devenv shell
```

3. Run the setup script (first time only):
```bash
setup
```

4. Start the bot in development mode:
```bash
devenv up
```

### Using direnv (optional)

If you're using [direnv](https://direnv.net/), the environment will be automatically configured when you enter the directory.

To set up direnv:

```bash
# Install direnv (if not already installed)
# On macOS
brew install direnv

# On Linux
curl -sfL https://direnv.net/install.sh | bash

# Hook direnv into your shell (add to ~/.bashrc or ~/.zshrc)
eval "$(direnv hook bash)"  # for bash
eval "$(direnv hook zsh)"   # for zsh

# Allow the .envrc file
direnv allow
```

## Available Scripts

- `bun run dev` - Start the bot in development mode with hot reload
- `bun run start` - Start the bot in production mode
- `bun run db:generate` - Generate Prisma client
- `bun run db:migrate` - Run database migrations
- `bun run db:studio` - Open Prisma Studio to view/edit database

## Project Structure

```
bot/
├── src/
│   └── index.ts          # Main bot entry point
│   └── commands/
|       └── base.command.ts # Abstract class that every commands will inherit
|       └── ping.ts         # First good command for example
|       └── command.list.ts # List of commands (This is not a dynamic handler config)
├── prisma/
│   └── schema.prisma     # Prisma database schema
├── .env.example          # Example environment variables
├── .envrc               # devenv configuration
├── package.json         # Project dependencies
└── tsconfig.json        # TypeScript configuration
```

## Creating Your Discord Bot

1. Go to [Discord Developer Portal](https://discord.com/developers/applications)
2. Click "New Application" and give it a name
3. Go to the "Bot" section and click "Add Bot"
4. Under "Privileged Gateway Intents", enable:
   - MESSAGE CONTENT INTENT (to read message content)
5. Copy your bot token and add it to `.env`
6. Go to OAuth2 > URL Generator:
   - Select `bot` scope
   - Select required permissions (e.g., Send Messages, Read Messages)
   - Copy the generated URL and use it to invite the bot to your server

## Adding Commands

Create a new file inside `src/commands` and copy `src/commands/ping.ts` to add new commands. Example:

```typescript
import {
    CommandInteraction,
    EmbedBuilder,
    MessageFlags,
} from "discord.js";

import CommandsBase from "@/commands/base.command";
import type Bot from "@/bot";

export class PingCommand extends CommandsBase {
    constructor(client: Bot) {
        super(client, {
            name: "ping",
            description: "Check the bot's latency.",
        });
    }

    async run(interaction: CommandInteraction) {
        const embed = new EmbedBuilder()
            .setTitle("Pong!")
            .setDescription(`Latency: ${Date.now() - interaction.createdTimestamp}ms\nAPI Latency: ${Math.round(this.client.ping ?? 0)}ms`)
            .setColor(0x00ff00);
        await interaction.reply({ embeds: [embed], flags: MessageFlags.Ephemeral });
    }
}
```

## Database Models

The default Prisma schema includes basic `User` models. Modify `prisma/schema.prisma` to add your own models, then run:

```bash
bun run db:migrate
```

## License

See [LICENSE](LICENSE) file.
