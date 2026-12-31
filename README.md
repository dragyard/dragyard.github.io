# Dragyard — website

Public pages for the Dragyard iOS game, served by GitHub Pages from the `dragyard`
organisation, so no personal name is in the address. Two pages for each of the game's
22 languages, plus the Junker Duel invite page:

| | Privacy policy | Help & support |
| --- | --- | --- |
| English | https://dragyard.github.io/ | https://dragyard.github.io/support/ |
| Türkçe | https://dragyard.github.io/gizlilik-politikasi/ | https://dragyard.github.io/destek/ |
| every other language | `https://dragyard.github.io/<lang>/` | `https://dragyard.github.io/<lang>/support/` |

`<lang>` is `de`, `es`, `fr`, `it`, `pt`, `nl`, `sv`, `pl`, `id`, `vi`, `ru`, `uk`, `el`,
`ar`, `fa`, `hi`, `ja`, `ko`, `zh-hans` or `zh-hant`. Every page links to the same page in
every other language.

The privacy policy is the App Store privacy URL and the Privacy link in the game's settings;
the support pages are the store's support URL and the game's Help link. Each language of the
game opens its own page.

Duel invites are `https://dragyard.github.io/d/<six digits>`. With the game installed, the link
opens the game (universal link, `.well-known/apple-app-site-association`). Without it, GitHub
Pages serves `404.html`, which is the duel page: it shows the code and the App Store button.

**The pages are not edited here.** They are written by the game's repository
(`node scripts/site.mjs` there, from its `site/` folder). This repository only receives
the finished files:

- `index.html`, `support/`, `gizlilik-politikasi/`, `destek/`, `<lang>/`, `<lang>/support/` — the pages
- `d/index.html`, `404.html` — the duel invite page (and the page for any unknown address)
- `.well-known/apple-app-site-association` — lets `/d/*` links open the game
- `site.css` — one stylesheet for every page
- `icon.png`, `favicon.png`, `apple-touch-icon.png` — the app icon
- `share.jpg` — the picture a shared link shows (1200 × 630, no words)
- `sitemap.xml`, `robots.txt`, `.nojekyll`

Static HTML and one stylesheet; the duel page has one small inline script that reads the code
from the address. No web fonts, no cookies, no analytics, no trackers. This repository is
public: the support address on the pages is the only contact detail.
Publishing: see `DEPLOY.md`.
