> [!WARNING]
> **This repository has been archived and is no longer maintained.**
>
> This project has been discontinued due to a lack of time and interest in continuing its development and maintenance.
>
> The repository is preserved in its current state for reference purposes. However, **there is no guarantee that the project will work as intended.** It may contain outdated code, unresolved issues, or compatibility problems.
>
> No further updates, bug fixes, or support should be expected.
>
> **Use at your own discretion.**


# Lumina

Lumina is a self-hosted AI assistant for Discord, written in TypeScript. It responds to Discord messages and slash commands, stores conversations and user memories in a local SQLite database, and can route requests across configured AI providers.

## Features

- **Discord interaction:** Responds to direct messages, messages that mention Lumina, replies to Lumina's messages, and messages in an optional dedicated AI channel.
- **Guild restriction:** Server interactions are limited to the single Discord server configured with `DISCORD_GUILD_ID`. Direct messages are also supported.
- **Slash commands:** Provides `/ask`, `/newchat`, `/clear`, `/memory`, and `/status`.
- **AI providers:** Supports Google Gemini, Groq, and OpenRouter. A primary provider and an ordered fallback list can be configured.
- **Conversation handling:** Stores conversation messages in SQLite, separates conversation scopes, starts a new conversation after the configured inactivity period, and summarizes older conversation history for later context.
- **Persistent user memories:** Supports manual memory management and conservative memory capture from messages.
- **Access controls:** Optional AI-channel-only and role restrictions, with server administrators exempt from the configured role requirement.
- **Request controls:** Per-user and per-provider request limits, provider request timeouts, context limits, and response-length handling.
- **Configurable personality:** The assistant's personality text can be changed through an environment variable.

Lumina is configured through environment variables; there is no web dashboard or graphical configuration interface in the current source.

## Requirements

- Node.js **20 or newer**
- npm
- A Discord application and bot token
- At least one API key for a supported AI provider

The project uses TypeScript, Discord.js 14, `better-sqlite3`, and dotenv. SQLite is stored locally; no separate database server is required.

## Setup

1. Clone the repository and enter its directory:

   ```sh
   git clone https://github.com/MinecadeXD/Lumina.git
   cd Lumina
   ```

2. Install dependencies:

   ```sh
   npm install
   ```

3. Create your environment file from the example:

   ```sh
   cp .env.example .env
   ```

   On Windows PowerShell, use:

   ```powershell
   Copy-Item .env.example .env
   ```

4. Configure the required Discord values and at least one AI provider key in `.env`. See [Configuration](#configuration).

5. Invite the bot to the configured server with the `bot` and `applications.commands` OAuth scopes. Enable the **Message Content** privileged gateway intent for the Discord application, because the bot reads message content.

6. Start Lumina in development mode:

   ```sh
   npm run dev
   ```

For a compiled run, build first and then start:

```sh
npm run build
npm start
```

The build output is written to `dist/`. The `start` script runs `dist/index.js`.

## Configuration

All configuration is read from environment variables. The repository includes [`.env.example`](.env.example) as the reference template.

### Required Discord settings

| Variable | Description |
| --- | --- |
| `DISCORD_TOKEN` | Bot token used to log in to Discord. |
| `DISCORD_CLIENT_ID` | Discord application/client ID used to register slash commands. |
| `DISCORD_GUILD_ID` | The one Discord server where guild commands and server interactions are configured. |

Slash commands are registered as **guild commands** for `DISCORD_GUILD_ID`, not as global commands.

### AI provider settings

| Variable | Default | Description |
| --- | --- | --- |
| `PRIMARY_AI_PROVIDER` | `gemini` | Primary provider: `gemini`, `groq`, or `openrouter`. |
| `FALLBACK_AI_PROVIDERS` | `groq,openrouter` in the example file | Comma-separated fallback providers, tried in the listed order when a retryable provider error occurs. |
| `AI_TIMEOUT_MS` | `30000` | Provider request timeout in milliseconds. |
| `AI_MAX_OUTPUT_TOKENS` | `450` | Maximum output-token setting passed to the AI request. |
| `GEMINI_API_KEY` | — | Google Gemini API key. |
| `GROQ_API_KEY` | — | Groq API key. |
| `OPENROUTER_API_KEY` | — | OpenRouter API key. |
| `GEMINI_MODEL` | `gemini-3.8-flash` | Model name used for Gemini. |
| `GROQ_MODEL` | `openai/gpt-oss-120b` | Model name used for Groq. |
| `OPENROUTER_MODEL` | `openai/gpt-oss-120b:free` | Model name used for OpenRouter. |

The primary provider must not also appear in the fallback list, and fallback entries must not be duplicated. A provider is considered available when its corresponding API key is configured. Configure a key for the primary provider and for any fallback providers you want to use.

### Conversation and context settings

| Variable | Default | Description |
| --- | ---: | --- |
| `CONVERSATION_INACTIVITY_HOURS` | `24` | Inactivity period used when deciding whether to continue an existing conversation. |
| `CONTEXT_MAX_TOKENS` | `6000` | Approximate context budget. |
| `CONTEXT_RECENT_MESSAGES` | `20` | Number of recent messages loaded into context. |
| `CONTEXT_MAX_SUMMARY_TOKENS` | `1000` | Maximum summary size included in context. |
| `SUMMARY_TRIGGER_MESSAGES` | `30` | New messages beyond the previous summary count that trigger summarization. |
| `SUMMARY_SOURCE_MESSAGES` | `60` | Number of recent messages considered by the summarizer. |
| `SUMMARY_RECENT_MESSAGES_TO_KEEP` | `12` | Recent messages excluded from the older-message portion being summarized. |
| `SUMMARY_MAX_TOKENS` | `700` | Output-token limit for a conversation summary. |

Token limits used for truncation and context budgeting are estimates based on character counts in the implementation; they are not provider tokenizer measurements.

### Access, memory, and rate limits

| Variable | Default | Description |
| --- | --- | --- |
| `AI_CHANNEL_ID` | unset | Optional dedicated channel. Messages in this channel can trigger automatic replies. |
| `AI_CHANNEL_ONLY` | `false` | When `true`, AI use in the configured server is restricted to `AI_CHANNEL_ID`. Requires `AI_CHANNEL_ID`. |
| `AI_ROLE_ID` | unset | Optional role required to use AI in the configured server. Server administrators are exempt. |
| `MEMORY_BEHAVIOR` | `conservative` | Either `conservative` or `off`. Controls automatic memory capture from messages. |
| `RATE_USER_REQUESTS` | `10` | Maximum requests per user in the rate-limit window. |
| `RATE_PROVIDER_REQUESTS` | `60` | Maximum requests per provider in the rate-limit window. |
| `RATE_WINDOW_SECONDS` | `3600` | Rate-limit window in seconds. |

With conservative memory behavior enabled, Lumina can save messages beginning with `remember` / `remember that`, and preference statements beginning with `I prefer`, `I use`, or `my favorite`. Messages beginning with `forget` / `forget that` can remove an exact matching saved memory. These are simple text-pattern rules, not general natural-language memory extraction.

### General settings

| Variable | Default | Description |
| --- | --- | --- |
| `NODE_ENV` | `development` | Runtime environment label. |
| `LOG_LEVEL` | `info` | One of `debug`, `info`, `warn`, or `error`. |
| `LUMINA_PERSONALITY` | Built-in personality | Optional replacement personality text. Leave blank to use the built-in default. |

The numeric settings above must be positive integers. Boolean settings accept `true` or `false`.

## Discord commands

All commands below are registered for the configured guild.

| Command | Purpose |
| --- | --- |
| `/ask message:<text>` | Send a prompt to Lumina. |
| `/newchat` | Start a new conversation. In a dedicated shared AI channel, this is restricted to members with Manage Server permission. |
| `/clear conversation confirm:<true/false>` | Clear the current conversation. Clearing a shared dedicated-channel conversation requires Manage Server permission. |
| `/clear memory confirm:<true/false>` | Clear your saved memories. |
| `/clear all confirm:<true/false>` | Clear your saved conversations and memories. |
| `/memory list` | List your saved memories. |
| `/memory add text:<text>` | Add a saved memory. |
| `/memory remove id:<id> confirm:<true/false>` | Remove one of your memories by its ID. |
| `/memory clear confirm:<true/false>` | Clear all of your saved memories. |
| `/status` | Show Lumina, provider, database, access-setting, and rate-limit status. |

Memory and status command replies are ephemeral. The clear command also returns ephemeral confirmation messages.

## How message replies work

In the configured server, Lumina processes messages when it is mentioned, when a user replies to one of its messages, or when a dedicated AI channel is configured and the message is posted there. It also processes direct messages. Bot-authored messages and messages from other servers are ignored.

When `AI_CHANNEL_ONLY=true`, messages and slash-command requests in the configured server must use the configured AI channel. If `AI_CHANNEL_ONLY=false`, the channel restriction is not enforced by the permission service; the optional dedicated channel can still enable automatic replies to every message posted there.

The system prompt currently instructs Lumina not to generate, modify, or debug code. Requests classified as code-generation or code-modification requests are refused by the request policy.

## Data and privacy

- Conversation messages, conversation summaries, settings tables, and saved memories are stored in a local SQLite database.
- The database is created at `data/lumina.sqlite` relative to the process working directory. The application creates the parent directory and applies its database migrations on startup.
- SQLite is configured with write-ahead logging, foreign-key enforcement, and a 5-second busy timeout.
- The `data/*.sqlite*` files and `.env` files are excluded by the repository's `.gitignore`.
- AI prompts are sent to whichever configured external AI provider handles the request. Review that provider's data policies before using it with private information.
- Keep `.env` private. Do not commit Discord tokens or provider API keys.

The current source does not provide an external database service, web dashboard, or built-in data export command.

## Development scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Run the TypeScript entry point with `tsx` watch mode. |
| `npm run build` | Compile TypeScript with `tsc`. |
| `npm start` | Run the compiled application from `dist/index.js`. |
| `npm run typecheck` | Run TypeScript type checking without emitting build files. |

## License

No license terms are documented in this README. Check the repository for a license file before redistributing or reusing the project.
