![scrapehaven-logo](https://raw.githubusercontent.com/d4rkd0s/scrapehaven/main/scrape-haven-logo.png)

<p style="text-align: center;">Automatically downloads full res images from wallhaven.cc with javascript+puppeteer</p>

## Setup

Clone the repo

`git clone https://github.com/d4rkd0s/scrapehaven`

Change into the repo directory

`cd scrapehaven/`

Run NPM install

`npm install`

Copy the example env to a .env

`cp .env.example .env`

Fill out the `.env` file with your Wallhaven credentials

You are ready to go!

## Use

To search and download for a term run

```
node index.js --search='space' \
                --pages=1 \
                --max=10 \
                --general=false \
                --anime=false \
                --people=true \
                --sfw=false \
                --sketchy=true \
                --nsfw=false
```

Requires Node 18 or newer (puppeteer 24). The browser opens a window by default; set `HEADLESS=true` (or pass `--headless`) to run without one.

More options like sorting are coming soon.
