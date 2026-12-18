# Prayer Chain (FBCoPC) — maintainer notes

The church's invite-only prayer chain at **https://prayer.fbckjv.app** (GitHub Pages, `CNAME`).
Prayer requests and praise, church messages, the church calendar, birthdays, and the weekly Prayer List PDF.

**This file is for maintaining our church's copy.** Other churches get `generic/`, whose `CLAUDE.md` is a setup guide built from `tools/generic-CLAUDE.md`. `tools/make_generic.py` overwrites `generic/CLAUDE.md` with that guide, so this file never ships to them.

## Design rules (from the README; keep them)
- **No direct messages.** One shared feed. Nothing private between two people.
- **Invite-only**, enforced in `firestore.rules` by comparing to `config/invite`, which the app can never read.
- **Open moderation.** Moderators wear a public badge. Roles (`admin`, `pastor`, `deacon`, `clerk`) are set **only in the Firebase console**, never from the app.
- **Push alerts name who posted, never the request text.** Never for comments. Quiet between 8 PM and 8 AM.
- Plain words, large text options, and nothing destructive without a confirm. Many members are older.

## Layout
| Path | What it is |
|---|---|
| `index.html` | App shell: auth and feed views, dialogs |
| `css/style.css` | Styles (dark theme, light fallback) |
| `js/app.js` | UI controller (~2,500 lines). `APP_VERSION` at the top |
| `js/store.js` | **All** Firebase access (Auth + Firestore). UI code never calls Firestore directly |
| `js/firebase-config.js` | Our Firebase web config (public by design) |
| `js/notify.js`, `js/notify-config.js` | Push: OneSignal in the page, `NOTIFY_ENDPOINT` = our Cloudflare Worker |
| `js/prayer-list-seed.js` | Starting content of the Weekly Prayer List. **Contains real names from our church** |
| `js/vendor/jspdf.umd.min.js` | PDF library for the Prayer List. Don't edit |
| `firestore.rules` | Security rules. **Published by hand** in the Firebase console |
| `cloudflare-worker/notify.js` | Push relay holding the OneSignal secret. **Deployed by hand** in the Cloudflare dashboard |
| `sw.js` | Offline shell + OneSignal push. `CACHE = 'prayer-chain-vNN'` |
| `generic/`, `prayer-chain-generic.zip` | The church-neutral copy. **Built, never hand-edited** |
| `tools/make_generic.py` | Rebuilds `generic/` and the zip, and fails if anything church-specific would leak |
| `SETUP.md`, `SETUP-NOTIFICATIONS.md` | Human setup guides |

The JS files are ES modules (`import` / `export`). No build step, no framework.

## Security (the part that matters most)
- **Data is protected by `firestore.rules`, not by hiding config.** Any feature that reads or writes new data needs a rules change, and the rules must still enforce: member-only access, the `removed` flag, admin-only member removal, and editor-only (admin/pastor/deacon/clerk) Prayer List, messages and calendar.
- After changing `firestore.rules`, remind Chris to **publish them in the Firebase console**. The repo copy alone does nothing.
- The Worker never trusts text from the client; it builds the message itself. Keep it that way.
- Secrets (OneSignal REST API key, Firebase service-account JSON) live only in Cloudflare variables. Never in the repo, the page, or a commit.
- Birthdays and anniversaries store **month and day only**.

## Releases
1. Raise `CACHE` in `sw.js` and `APP_VERSION` in `js/app.js`. Add any new file to `SHELL` in `sw.js`.
2. If the Worker changed: tell Chris to paste `cloudflare-worker/notify.js` into the dashboard and deploy.
3. If the rules changed: tell Chris to publish `firestore.rules`.
4. **Run `python3 tools/make_generic.py`** and commit the updated `generic/` and zip, so the download stays current. If it stops with an error, something church-specific would have leaked. Fix the cause, never loosen its checks.
5. If you added anything church-specific (a name, our address, our domain, a new config value), add it to `FORBIDDEN` / the placeholders in `make_generic.py`.

## Related repo
`FBCKJV/prayer-chain-template` is an older public template (sw v14) that predates `generic/`. Its own CLAUDE.md is a guide for other churches. Don't change it unless Chris asks.
