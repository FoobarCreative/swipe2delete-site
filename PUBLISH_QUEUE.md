# Guide publish queue

Ric's rule (2026-12-29): release one new guide every 2 to 3 days, top of the queue first. A T3 schedule runs the "publish next" step three times a week.

| # | Guide | Status |
|---|-------|--------|
| 0 | /guides/recover-deleted-photos-iphone | published 2026-12-29 |
| 1 | /guides/delete-photos-iphone-not-icloud | published 2026-12-30 |
| 2 | /guides/delete-all-photos-iphone | published 2027-01-01 |
| 3 | /guides/delete-screenshots-iphone | queued |
| 4 | /guides/select-multiple-photos-iphone | queued |
| 5 | /guides/delete-videos-iphone | queued |
| 6 | /guides/stop-whatsapp-saving-photos | queued |
| 7 | /guides/delete-photos-ipad | queued |
| 8 | /guides/delete-albums-iphone | queued |
| 9 | /guides/on-this-day-photos-iphone | queued |

## How to publish the next one

1. Take the first `queued` row. Open `_guides/<slug>.md`.
2. Delete the `published: false` line. Set `last_updated:` to today, YYYY-MM-DD. Set `date:` to today in UTC (`date -u +%F`): GitHub Pages builds in UTC and skips a guide whose date is in the future.
3. Re-check every product claim against `~/Developer/Foobar/foobar-bizdev/apps/swipe2delete/product.md`. No lifetime or "pay once" copy, no trial length, no feature from the "Does NOT" list. No em or en dashes.
4. Links to it restore themselves: live pages link to queued guides through `{% include guide-link.html slug="..." text="..." %}`, which prints plain text until the guide is published. Find the pages that now link to it: `grep -rl 'slug="<slug>"' _guides _pages`. Bump `last_updated` on those pages too.
5. Build and check: `bundle exec jekyll build`, then confirm 0 broken internal links and that the new URL is in `_site/sitemap.xml`.
6. Commit and push to `gh-pages`. Wait until `gh api repos/FoobarCreative/swipe2delete-site/pages/builds/latest` shows `built` for the commit, and the URL returns 200.
7. Ping IndexNow (key `7f612321863d458c8e98ff48a511de87`) with the new URL, the pages that now link to it, and `https://www.swipe2delete.com/guides/`:
   ```bash
   curl -X POST https://api.indexnow.org/indexnow -H 'Content-Type: application/json; charset=utf-8' \
     -d '{"host":"www.swipe2delete.com","key":"7f612321863d458c8e98ff48a511de87","keyLocation":"https://www.swipe2delete.com/7f612321863d458c8e98ff48a511de87.txt","urlList":["https://www.swipe2delete.com/guides/<slug>"]}'
   ```
8. Change the row's status to `published YYYY-MM-DD`, commit and push this file. Tell Ric the URL so he can request indexing in Search Console.

If the queue is empty, stop. Do not write a new guide to fill the slot.
