# YouTube Channel Searcher and Playlist Maker

[![CI](https://github.com/DiscoStew6082/youtube-channel-searcher-and-playlist-maker/actions/workflows/ci.yml/badge.svg)](https://github.com/DiscoStew6082/youtube-channel-searcher-and-playlist-maker/actions/workflows/ci.yml)

Search imported YouTube video titles, descriptions, and tags for a species name or any other keyword. Each import fetches public metadata for one channel through the official YouTube Data API. Searches cover the full local SQLite index, including earlier imports.

![Mockup of the local YouTube channel search app](docs/assets/youtube-channel-search-demo.svg)

## What It Does

The dark-mode interface shows linked results with dates and snippets. Use the results to open a temporary YouTube queue of up to 50 videos rather than saving a playlist to an account.

## Privacy and Legality

The app does not scrape pages, download videos, fetch captions or transcripts, or require access to your YouTube account. Each user should create and use their own YouTube Data API key. Never share your key or commit your `.env` file.

## Quick Start

Create a `.env` file:

```bash
cp .env.example .env
```

Set `YOUTUBE_API_KEY` in `.env` before importing. See [`.env.example`](.env.example) for the supplied settings.

Install the exact locked dependencies with [uv](https://docs.astral.sh/uv/):

```bash
uv sync --locked --all-groups
```

Run the app locally:

```bash
uv run --locked uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Open:

```text
http://127.0.0.1:8000
```

## Basic Workflow

1. Paste a YouTube channel URL.
2. Click **Import Channel**.
3. Search for a species name or keyword.
4. Click a video result, or click **Create Playlist** to build a temporary queue from the search results.

## Security Notes

Keep the app bound to localhost as shown above. Do not expose it to the network, including with `--host 0.0.0.0`. The app checks the client is on loopback, restricts `Host` headers, checks `Origin` and Fetch Metadata when present, and requires a per-process CSRF token on import and refresh forms.

The sample `.env` enables shutdown after 30 seconds without accepted HTTP requests. Idle shutdown is off if `IDLE_SHUTDOWN_SECONDS` is unset or set to `0`.

Remote thumbnails are off by default. Setting `ALLOW_REMOTE_THUMBNAILS=true` opts into browser requests to YouTube's thumbnail host, which can see your public IP address and the requested video IDs even though the browser sends no referrer.

## Security Checks

CI installs from `uv.lock`, runs pytest and Bandit, and checks the locked dependency export with `pip-audit`. CodeQL runs extended security queries for Python and GitHub Actions. Dependabot monitors both ecosystems.

## Project Status

Early prototype for local use.

## Not Affiliated

This project is not affiliated with YouTube or Google.
