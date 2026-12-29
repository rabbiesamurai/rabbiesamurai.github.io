# rabbiesamurai.github.io

Developer site for Junning Zeng's iPhone games: support page, privacy policy and AdMob `app-ads.txt`.

## Publish with GitHub Pages

1. On GitHub, create a new repository:
   - Owner: `rabbiesamurai`
   - Repository name: **`rabbiesamurai.github.io`** (exactly this, so the site is served from the domain root, where `app-ads.txt` must live)
   - Visibility: **Public**
   - README / .gitignore / license: leave off (this folder already has a README)
2. On the new repository page, choose **uploading an existing file**. Drag in every file from this folder: `index.html`, `privacy.html`, `support.html`, `style.css`, `app-ads.txt`, `.nojekyll`, `README.md`. Then commit to the publishing branch (`master` for the current owner-requested update).
   - Finder hides `.nojekyll`. Press Cmd+Shift+. to show it. It is optional; the site works without it.
3. The existing GitHub Pages deployment reads branch `main`, folder `/ (root)`. Owner-requested changes are maintained on `master`; after checking that `origin/main` is an ancestor, fast-forward the same reviewed commit to `main` to publish it. A push to `master` alone does not deploy this site. Do not force-push or overwrite divergent work.
4. After a minute or two, check:
   - https://rabbiesamurai.github.io/
   - https://rabbiesamurai.github.io/privacy.html
   - https://rabbiesamurai.github.io/support.html
   - https://rabbiesamurai.github.io/app-ads.txt (must list the authorized Google publisher lines from `app-ads.txt`)

## Where these URLs go

| Place | Value |
|---|---|
| App Store Connect → App Information → Privacy Policy URL (each game) | `https://rabbiesamurai.github.io/privacy.html` |
| App Store Connect → version → Support URL | `https://rabbiesamurai.github.io/support.html` |
| App Store Connect → version → Marketing URL (optional), and the developer website AdMob reads | `https://rabbiesamurai.github.io/` |
| AdMob → Apps → (each app) → app-ads.txt | AdMob looks for `https://rabbiesamurai.github.io/app-ads.txt`, based on the developer website in the App Store listing. Verification happens after the app is live and linked to its App Store listing in AdMob. |

`app-ads.txt` authorizes Google AdMob publisher `pub-2434042691497162` for Rocket Flip’s restored native, standard banner and rewarded placements, plus the original games. The temporary publisher entry has been removed.

Rocket Flip production configuration:

| Placement | Identifier |
|---|---|
| App | `ca-app-pub-2434042691497162~9685495237` |
| Native card (current HUD) | `ca-app-pub-2434042691497162/1049719099` |
| Standard banner (reserved, separate format) | `ca-app-pub-2434042691497162/7800558769` |
| Rewarded revival | `ca-app-pub-2434042691497162/4371771023` |

The native card keeps its existing design; the standard banner ID must not be used in a native-ad request. Ad unit IDs belong in app configuration, not as extra lines in `app-ads.txt`.

On 2026-10-26, commit `ad8e810` was pushed to both `master` and the publishing branch `main` by fast-forward. Verify the Pages workflow and the public pages before treating a later push as deployed.

## Keep the pages true

Tokyo Konbini support was updated on 2026-11-04 for the two-mode release candidate: random Quick Sort and separate shopkeeping, optional replayable stories, nine interface languages with Simplified Chinese/English story text, local-only saves, native/optional rewarded ads, and no in-app purchases in 1.0. The support page describes the Quick Sort entry conditionally so it remains accurate for older installed shop-only versions. The owner explicitly authorized this repository, public support/privacy URLs and `rabbiesamurai@icloud.com` for the game. Other games' sections are preserved. This website update does not establish App Store submission, approval or a released new binary.

The privacy policy describes the games as of 2026-12-29. Check each game's section: Jet Drift has optional Game Center rankings and Apple cloud saves. HOSHI Claw Machine has optional Game Center achievements and leaderboards, local-only collection/coins up to 1.1.0 and automatic private CloudKit saves in later versions, locally generated share cards and non-personalized ads without an ATT prompt. Hong Kong: Lion Rock Rider (formerly Neon Kowloon: Rooftop Rider) has optional Game Center leaderboards and achievements, iCloud key-value progress sync, results-page native and optional rewarded ads with non-personalized requests and no ATT prompt, and no paid purchases in 1.0. None of the games has a separate developer account or gameplay backend. Google advertising SDK data collection is disclosed. Do not describe every game as local-only or claim that no analytics or personal data is collected.

If a game adds analytics, accounts, Game Center leaderboards, cloud saves, personalized ads/ATT or anything that sends data elsewhere, update `privacy.html` (and the App Privacy answers in App Store Connect) before that version ships. This is not legal advice.

## Robot Fighter: Rooftop Clash — 2026-11-10

Owner-requested addition for the in-development robot brawler, App Store Connect app6831031016. The English name was saved/read back in its editable app information; Chinese names are 机器人格斗：天台对决 / 機器人格鬥：天台對決. `robot-fighter.html`, the home card, support section and privacy disclosures do not claim the game is released or its ads are already verified. The original approved robot artwork is copied unchanged to assets/robot-fighter.png. Bundle ID, CloudKit containers and saves retain their existing internal names.

Verified game sources include eight roles/four map catalog entries, Game Center/GKMatch, private cloud archive, public directory/ranking/presence/moderation and encrypted fixed friend-message payloads. Preserve the distinction between public metadata and encrypted message contents. Native ad lifecycle/Release activation/reward tests remain in progress. The existing authorized publisher line in app-ads.txt already covers this game's same Google publisher and must not be duplicated with app or ad-unit IDs.
