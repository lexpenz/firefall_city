# Tank Battle: Firefall City · website

Landing page, support, privacy policy and terms of use for the Tank Battle:
Firefall City game (iPhone, iPad, Mac with Apple silicon, Android). Plain
static HTML and one stylesheet, no build step, no trackers, and no scripts
except the one inline script of `play/`.

## Publish on GitHub Pages

1. Create the repo `lexpenz/firefall_city` and push the contents of this
   folder to the root of its `main` branch (keep `.nojekyll`).
2. Repo Settings → Pages → Source: *Deploy from a branch*, branch `main`,
   folder `/ (root)`.

The site is then at `https://lexpenz.github.io/firefall_city/`.

| page | English | Russian | Czech | App Store Connect / Play Console |
| --- | --- | --- | --- | --- |
| Landing | `index.html` | `ru/index.html` | `cs/index.html` | Marketing URL |
| Support | `support.html` | `ru/support.html` | `cs/support.html` | Support URL |
| Privacy policy | `privacy.html` | `ru/privacy.html` | `cs/privacy.html` | Privacy Policy URL |
| Terms of use | `terms.html` | `ru/terms.html` | `cs/terms.html` | Custom EULA, if one is ever set |

For the store fields use the English pages:

- Privacy Policy URL: `https://lexpenz.github.io/firefall_city/privacy.html`
- Support URL: `https://lexpenz.github.io/firefall_city/support.html`

Localized store listings can point at `…/ru/privacy.html`, `…/cs/support.html`
and so on. Every page links to its counterparts in the other two languages.

## Look

Drawn like the game's own screens: near-black, the game's Press Start 2P
pixel font for headings, labels and buttons (`assets/fonts/`, SIL Open Font
License alongside), titles laid in bricks one letter pixel at a time like the
in-game `BrickText`, gray pixel-box buttons and stage-card frames from the
game's UI sprites, gold `#FACC40` for whatever is selected, red labels and
orange numbers from the results screen. The landing hero is the title screen:
the menu with the tank cursor over the dimmed 3D board. Long reading text
stays in the system sans. Dark only, like the game.

`assets/` holds the app icon (`app-icon.svg`, copied from `Docs/icon/` in the
game repo, plus PNG exports), `og-image.jpg` (link preview) and `game/`: the
hero background, six terrain tiles, the menu cursor, the pictures of the gallery
strip and the two beside the sections on modern battles and on playing together.
The workshop has words in it, so there is one picture of it per language
(`game/en/`, `game/cs/`, `game/ru/`); all others do for every language.

`tools/site_images.py` in the game repo cuts them, all but the cursor, from the
raw store media: the game's own frames before the store's captions are laid over
them. They lie in `fastlane/media_raw/` of the main checkout, which Git ignores,
so from a worktree say where:

    python3 tools/site_images.py <main checkout>/fastlane/media_raw

Run it again after rendering the media, and look at every picture then: each is
cut for the one moment its frame shows.

## Stage links (`play/`)

`play/index.html` is where the game's links point (`TankApp.StageLink` in the
game repo): `…/play/#s1.<stage>` holds a whole stage in the link, `#d=20261214`
names a day's stage, `#r=7A3C9F12` a random run's seed and `#x=7A3C9F12` an
expedition's; `#s2.<stage>` holds a stage for the modern battles, and `#c1.<challenge>`
a battle with a friend's result to beat, behind which the stage's own `&s1.` or `&s2.`
stands where it is nobody else's. Its inline script
reads the fragment in the browser (a fragment is never sent to a server), draws
the map and offers OPEN IN THE GAME (`firefallcity://play?…`, the game's URL
scheme) and the store page. English, Czech and Russian by the browser's
language; `noindex`. Publish it with the game version that makes such links
(1.3); until then nothing links to it. Of `#s2.`, `#x=` and `#c1.` it says that they need
the latest version of the game: publish it again with the release that brings the
modern battles, whose number can be named there then.

## Store links

The three `index.html` files link to the App Store and to Google Play, at the
top and at the end; `play/` leads to the store of the visitor's device.

## Editing the policies

Update the "last updated" line at the top of `privacy.html` or `terms.html`,
in all three languages, whenever the content changes. The English version
prevails over the translations.
