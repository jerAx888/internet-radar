# Internet Radar

A Telegram bot that checks trend sources every 10 minutes, has an AI model score what it finds for viral potential, and messages you when something clears the bar. It also alerts you when Elon Musk posts on X.

It runs for free on GitHub Actions. There is no server and nothing to install: one script (`radar.mjs`), no dependencies.

## What it watches

| Source | Needs | Cost |
|---|---|---|
| Google Trends (rising searches) | nothing | free |
| Hacker News front page | nothing | free |
| YouTube most popular | `YOUTUBE_API_KEY` | free |
| Elon Musk's posts on X | `X_BEARER_TOKEN` | pay per post read |
| Reddit rising | `REDDIT_CLIENT_ID` + `REDDIT_CLIENT_SECRET` | free, but Reddit must approve your app |
| TikTok, Instagram, anything else | a data provider, set up in `feeds.json` | provider's price |

Sources without a key are skipped, so you can start with the free ones and add more later.

## Setup

### 1. Create the Telegram bot

1. In Telegram, open **@BotFather**, send `/newbot`, and follow the prompts. Copy the token it gives you.
2. Open your new bot and send it any message (for alerts in a group or channel, add the bot there instead and post once).
3. Find your chat id: open `https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates` in a browser and look for `"chat":{"id":...}`. If you have Node installed, `TELEGRAM_BOT_TOKEN=<token> node radar.mjs --chat-id` prints it.

### 2. Put the project on GitHub

Create a new repository and add every file from this folder, including the hidden `.github` folder. In GitHub Desktop: *File > Add local repository*, pick this folder, then *Publish repository*.

Make the repository **public** if you want the 10-minute schedule for free. Scheduled runs on a private repository use your monthly Actions minutes, and a 10-minute schedule needs more than the free allowance; for a private repo, change the cron line in `.github/workflows/radar.yml` to `*/30 * * * *`. Your keys stay private either way, because they are stored as secrets and not in the files.

### 3. Add your keys

In the repository: **Settings > Secrets and variables > Actions > New repository secret**. Add:

- `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` (required)
- `ANTHROPIC_API_KEY` for the AI scoring (from the Claude Console)
- `X_BEARER_TOKEN` for Elon alerts (X developer console: create an app, buy a small amount of credits, copy the Bearer Token)
- `YOUTUBE_API_KEY` (Google Cloud console: enable "YouTube Data API v3", create an API key)

### 4. Turn it on

Open the **Actions** tab, choose **Internet Radar**, and press **Run workflow**. The first run only records a baseline, so it sends nothing. Run it a second time, or wait for the schedule; alerts start from there.

## Tuning

Set these under **Settings > Secrets and variables > Actions > Variables**:

| Variable | Default | What it does |
|---|---|---|
| `MIN_SCORE` | `70` | Lowest viral score that triggers an alert. Raise it for fewer alerts. |
| `TREND_GEOS` | `US` | Google Trends countries, for example `US,PH,GB` |
| `YOUTUBE_REGIONS` | `US` | YouTube countries, same format |
| `RADAR_FOCUS` | memes, internet culture, tech, AI, crypto narratives, creator drama | What the AI should care about most |
| `X_INCLUDE_REPLIES` | off | Set to `1` to be alerted on Elon's replies too (many more alerts, higher X cost) |

To watch a different X account, set `X_USER_ID` (the numeric id) and `X_USERNAME` in the workflow file.

## Adding TikTok and Instagram

Neither platform offers an API for reading trends, so this needs a third-party data provider such as Apify. `feeds.json` lets you plug any provider in without changing code: give it the URL to call and tell it which fields hold the title, link, popularity number and time. `feeds.example.json` shows the shape. Copy an entry into `feeds.json`, replace the URL and the field names in `map` with the ones your provider returns, and add the provider's token as a secret. `everyMinutes` controls how often that feed is called, so a paid feed can run hourly while the rest runs every 10 minutes.

## How it decides

1. Every run collects the current items from each source and compares them to the last run.
2. If nothing is new and nothing has jumped by 50% or more, it stops there and spends nothing on AI.
3. Otherwise the fastest-moving items on each platform go to the model, which groups them into topics, scores each from 0 to 100, and explains why.
4. Topics at or above `MIN_SCORE` are sent to Telegram. Alerted topics are remembered for three days so you are not told twice.

## Limits worth knowing

- **Not instant.** GitHub runs schedules at most every 5 minutes and often a few minutes late. Expect alerts 5 to 20 minutes after the fact.
- **A score is a judgement,** made from titles and numbers. It will miss things and occasionally overrate things.
- **It sees what its sources see.** With only the free sources it catches things once they reach search, YouTube or Hacker News. Earlier signals need the TikTok, Instagram and Reddit feeds.
- The workflow saves `state.json` back to the repository after each run. If you edit files on your computer, pull before you push.
