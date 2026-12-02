# Bingoo: CTF Event Manager for Discord

Bingoo is a Discord bot that keeps a CTF team organised. Add upcoming competitions, get reminded before they start, record your placements afterwards and see your team's history, all without leaving your server.

## What it does

- **Plan events**: add, edit and delete CTF events with slash commands, including dates, format, prizes and the event website.
- **Import from CTFtime**: pull competitions happening in the next 30 days straight from CTFtime.
- **See what is next**: list upcoming events with live status tags (Upcoming, Starting soon, Live now) or show only the nearest one.
- **Get reminded**: automatic pings 24 hours, 1 hour, 10 minutes and 5 minutes before an event starts, when it goes live, and 1 hour and 30 minutes before it ends.
- **Keep a record**: completed events move to a history with your placement, and `/stats` summarises your team's results.
- **Export**: download active, completed or all events as CSV.

All times are shown in Malaysia Time (UTC+8).

## Commands

### Events

| Command | What it does |
| --- | --- |
| `/add_event` | Add a CTF event: name, dates, format, prizes and URL |
| `/edit_event` | Change an existing event |
| `/list_events` | List active and upcoming events, page by page |
| `/upcoming` | Show the nearest upcoming event in detail |
| `/complete_event` | Mark an event as finished |
| `/completed` | List finished events with placements |
| `/edit_completed` | Add or change the placement for a finished event |
| `/delete_event` | Delete one event, or clear all finished events |

### Tools

| Command | What it does |
| --- | --- |
| `/ctftime` | Import upcoming CTFs from CTFtime |
| `/export` | Export events to CSV |
| `/stats` | Show team statistics and placements |

### Utility

| Command | What it does |
| --- | --- |
| `/ping` | Check the bot is online and see its latency |
| `/whoami` | Show your Discord user info and roles |
| `/date` | Show the current date and time in Malaysia Time |
| `/help` | List every command |

## Set it up

You need Python 3.10 or later and a Discord bot application. Create one in the [Discord Developer Portal](https://discord.com/developers/applications), copy its token and invite it to your server with the `applications.commands` and `bot` scopes.

1. Clone the repository and install the dependencies:

   ```bash
   git clone https://github.com/0xAldoLim/Bingoo-CTF-Discord-Bot.git
   cd Bingoo-CTF-Discord-Bot
   python -m venv .venv
   .venv\Scripts\activate        # on macOS or Linux: source .venv/bin/activate
   pip install discord.py aiosqlite aiohttp python-dotenv
   ```

2. Create a `.env` file next to the bot script:

   ```
   TOKEN=your_discord_bot_token
   ```

   Keep this file private. It is already excluded from Git.

3. To receive reminders, set `REMINDER_CHANNEL_ID` near the top of `ctf_event_manager_bot.py` to the ID of the channel that should get the pings.

4. Start the bot:

   ```bash
   python ctf_event_manager_bot.py
   ```

Events are stored in a local SQLite database (`events.db`), created and upgraded automatically on first run.

## Hosting

Every command works whenever the bot is running. Reminders, though, are only sent while it is online, so for reliable pings run it on a machine that stays on, such as a small cloud VM (Oracle Cloud and Google Cloud both have free tiers).

## Built with

Python, discord.py, aiosqlite, aiohttp and python-dotenv.

## Roadmap

- Support for several servers at once
- Role-based permissions for managing events
- A web dashboard

## Author

Built by Aldo Lim Saputra, Cyber Security student at Asia Pacific University and CTF player.
