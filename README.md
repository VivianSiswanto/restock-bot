# Restock Bot

Watches Chrome Hearts **clothing** and sends a phone alert through **ntfy**. It runs on GitHub Actions, so it works
even when your computer is off. It uses only the Python standard library.

Clothing pages such as `/hoodie` aren't in the site's menu and are closed except during a drop. Each check goes
through them in order (about 45 seconds) and alerts you as soon as it finds something:

- **NEW**: clothing it has never seen
- **BACK ON SITE**: clothing it has seen before that has returned
- **RESTOCK**: a listed item, or one of its sizes, is back in stock
- **DROP**: a summary, sent first when more than 5 items appear on one page

## Choosing what to watch

`watchlist.json` lists the `"pages"` to check, most wanted first. Every 30 minutes the bot also looks for new pages
in the site's menu and sitemap. Perfume, socks, underwear, baccarat, eyewear and slippers are ignored (`NOT_CLOTHING` in
`restock_bot.py`). To also watch one specific product, add it to `"items"`:

```json
{ "url": "https://www.chromehearts.com/.../PRODUCTID.html", "options": { "size": "M" } }
```

## How often it checks

GitHub's own schedule can be hours late, so use an outside timer (such as cron-job.org) to start the workflow.

## Alerts

- **ntfy** (phone): install the free ntfy app and subscribe to your topic. The topic name is stored as the
  `NTFY_TOPIC` repository secret (Settings → Secrets and variables → Actions), so it isn't visible in this public repo.

**Test alert:** Actions tab → Restock check → Run workflow → tick "Send a test alert" → Run.

## How it remembers things

`state.json` records which products and sizes were in stock and every product seen so far. The workflow commits it
back to the repo whenever it changes. Alerts only fire on changes, so the first run never sends alerts.

## Running on a Mac instead

`python3 restock_bot.py` checks once. Private settings go in `settings.local.json`, which is never uploaded:

```json
{ "ntfy_topic": "your-topic", "imessage_to": ["+61400000000"] }
```

On a Mac it also shows a Mac notification, and can send iMessages to the numbers listed.

## Notes

- The site blocks rapid requests, so the bot waits 3 to 6 seconds between requests. When it's blocked, it stops and
  waits 10 minutes before trying again.
- GitHub turns off scheduled jobs in a repo that has no activity for 60 days. If alerts stop, open the Actions
  tab and re-enable the workflow.
