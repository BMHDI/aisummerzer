# AI Article Summarizer

Paste an article link and get a short summary.

## Why

Long articles take time to read. This app gives the gist first.

## Features

- Summaries from the Article Extractor and Summarizer API on RapidAPI
- History saved in the browser
- Copy an article link with one click

## How it works

1. The user pastes an article link.
2. Redux Toolkit Query sends it to the summarizer API.
3. The summary is shown and saved in the browser's local storage.

<!-- ## Screenshots
Add images to docs/screenshots/ and remove this comment.
![Main screen](docs/screenshots/main.png)
-->

## Tech stack

React · Redux Toolkit Query · Vite · Tailwind CSS

## Project structure

```text
src/components/   page header and summarizer
src/services/     API and store setup
```

## Getting started

```bash
git clone https://github.com/BMHDI/aisummerzer.git
cd aisummerzer
npm install
# create .env with the variable below
npm run dev
```

### Environment variables

| Variable | Purpose |
| --- | --- |
| `VITE_RAPID_API_ARTICLE_KEY` | RapidAPI key |
