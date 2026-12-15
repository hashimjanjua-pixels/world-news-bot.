# World News Bot (free, GitHub Actions)

Reads BBC World and Al Jazeera RSS feeds every 15 minutes and posts new headlines
(with a link and source) to your WordPress site. No server needed.

## Setup
1. Create a free GitHub account and a new repository (public is best for free minutes).
2. Upload everything in this folder, keeping the `.github/workflows/news.yml` path.
3. In the repo go to Settings > Secrets and variables > Actions > New repository secret. Add:
   - `WP_URL`  your site address, e.g. https://yoursite.com
   - `WP_USER`  your WordPress username
   - `WP_APP_PASSWORD`  an application password (WordPress: Users > Profile > Application Passwords)
   - `ANTHROPIC_API_KEY`  OPTIONAL. Only if you want AI summaries (paid API credit). Leave out for headlines only.
4. Go to the Actions tab and enable workflows. Click "Post world news" > Run workflow to test.
5. Posts are saved as DRAFTS by default. Check them in WordPress. To publish automatically,
   go to Settings > Secrets and variables > Actions > Variables and add `POST_STATUS` = `publish`.

## Notes
- Scheduled runs can start a few minutes late. GitHub may pause schedules on repos with no activity for 60 days;
  re-enable them in the Actions tab if that happens.
- Application-password posting works on self-hosted WordPress and some WordPress.com plans. If you get a 401/403
  error in the run log, your site does not allow it.
- Check each news outlet's terms of use before posting publicly. Edit the FEEDS list in `fetch_news.py` to change sources.
- Summaries are checked only by the AI prompt rules, so skim them now and then. No system can promise zero errors.
