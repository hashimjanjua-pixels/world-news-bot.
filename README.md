# World News Daily (free, GitHub Pages)

A bot reads BBC World and Al Jazeera RSS feeds every 15 minutes and updates news-data.js.
index.html (animated globe, counters, chart, ticker, story cards) reads that file. No server, no passwords.

## Turn on the website
1. Repository Settings > Pages > Source: Deploy from a branch > Branch: main, folder: / (root) > Save.
2. Your site appears at https://YOUR-USERNAME.github.io/REPOSITORY-NAME/ after a minute or two.
3. Actions tab > Update world news > Run workflow to fetch fresh stories right away.

Optional: add a secret ANTHROPIC_API_KEY (paid API credit) for short AI summaries. Without it, cards show headline, source and link only.
Check each outlet's terms of use before relying on their feeds publicly.
