# doomovie.today — ดูหนังที่ไหนดี

Find Thai cinema showtimes across chains in one place: Major Cineplex, SF Cinema and House Samyan.

**Live:** [doomovie.today](https://doomovie.today)

## What's in this repo

| Folder | What it is |
|---|---|
| `index.html` | The website: search a movie, see where and when it's showing, sorted by distance. |
| `doomovie-api/` | The API behind it: scrapes the cinema chains every 3 hours and serves showtimes. See [doomovie-api/README.md](doomovie-api/README.md). |

## Stack

- Front end: a single HTML page (vanilla JavaScript)
- API: Node.js + Express, Cheerio + Axios for scraping, node-cron for scheduled scrapes
- Data: PostgreSQL (hosted on Railway)

## Run the API locally

```bash
cd doomovie-api
npm install
cp .env.example .env   # add DATABASE_URL and TMDB_API_KEY
npm run dev
```

Made by [Arm (Tanakitto)](https://tanakitto.me).
