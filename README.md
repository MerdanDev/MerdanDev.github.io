# merdandev.github.io

The GitHub user site, which exists for one reason: `app-ads.txt` has to be
served from the **root** of a domain. AdMob strips the path off the developer
website URL in the store listing and fetches `https://<host>/app-ads.txt`, so a
project site under `/sadagames/` can never satisfy it. A user site publishes at
the root, which this does.

- `index.html` — the developer website the Play Console listing points at.
- `app-ads.txt` — the authorization record for AdMob publisher
  `pub-3745366747328031`. Nothing in it is secret; it is an allowlist of who may
  sell this inventory, so it only works by being publicly fetchable.
- `.nojekyll` — skips Jekyll, so the `.txt` is served byte for byte.

The apps live in [MerdanDev/sadagames](https://github.com/MerdanDev/sadagames).
Keep this file in step with `app-ads.txt` there, and add a line here for every
mediation partner AdMob asks for.
