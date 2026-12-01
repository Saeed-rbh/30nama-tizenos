# 30nama TV

An unofficial 30nama client for Samsung Tizen TVs, with an Apple TV-inspired interface, translucent controls, a cinematic Home carousel, and navigation designed for the TV remote.

The current standalone TV app is **v1.6.64**. Its source is in [apps/30nama-tv on the current TV branch](https://github.com/Saeed-rbh/30nama-tizenos/tree/codex/30nama-tv-1.6.64/apps/30nama-tv).

## Screenshots

Captured from the v1.6.64 interface in a browser at 1920 × 1080 using sample titles, artwork, and credits.

### Home

![Home carousel and Continue Watching](docs/images/current-ui/home.png)

| Sidebar | Movies |
|---|---|
| ![Expanded sidebar](docs/images/current-ui/sidebar.png) | ![Movies browsing and filters](docs/images/current-ui/movies.png) |

| Details | Search |
|---|---|
| ![Details with separate Cast and Crew sections](docs/images/current-ui/details.png) | ![Search keyboard and results](docs/images/current-ui/search.png) |

## Current interface

- **Home** — a cinematic carousel with title artwork, two-line descriptions, a consistent ratings row, and red translucent Play and Resume buttons. A large translucent clock shows the date below it.
- **Movies, Series, and Anime** — poster grids with Updated and Popular sorting, release-year filtering, and matching page headings and filter pills.
- **Archive** — genre browsing plus optional TMDB Trending Movies and Trending Series, matched to titles available on 30nama.
- **Details** — a full-width description, quality and subtitle information, separate Cast and Crew sections, and a consistent Play or Resume action.
- **Cast and crew pages** — select a person to read a short biography and browse their films and series. Details uses 30nama credits first, with TMDB filling missing information.
- **Search** — an on-screen keyboard with a delete key, aligned result cards, and compact year and title-type labels.
- **My List and Continue Watching** — hold OK on a title for a contextual menu anchored to its card. Available actions include Play, episode selection, saving to My List, and removal from Continue Watching.
- **Playback** — quality, subtitle and audio choices, resume, seeking, and episode selection. Next episode uses compact labels such as “S2 E4”; episode screens show “Season 2, Episode 4”.
- **Consistent styling** — glass-style controls, restrained red accents, coordinated menus, smooth transitions, and reduced-motion support.
- **English and Persian** — localized text and right-to-left navigation.

Catalogue requests begin during screen transitions. A short in-memory cache reuses results, the grid mounts nearby rows, and visible posters receive loading priority. Popular by year continues past empty batches to find matching titles while preserving 30nama's popularity order.

## Get the current TV app

Check out the branch containing the standalone app:

```sh
git clone --branch codex/30nama-tv-1.6.64 https://github.com/Saeed-rbh/30nama-tizenos.git
cd 30nama-tizenos
python3 apps/30nama-tv/build.py
```

The build creates an unsigned Samsung widget and a TizenBrew source ZIP in `apps/releases/`. The standalone app manifest is `apps/30nama-tv/package.json`, and its web entry point is `apps/30nama-tv/web/index.html`.

For a native Samsung installation, sign the widget with a Samsung TV certificate and install it with Tizen Studio. Playback uses Samsung AVPlay when available, with an HTML5/HLS fallback.

The repository also contains the earlier app under `tizen-app/`. The root module manifest and root build scripts target that version. Use the standalone paths above for the current interface.

## Optional TMDB metadata

TMDB provides additional artwork, trending titles, people biographies, filmographies, and missing metadata.

On the standalone TV app, open **Settings → About**, enter a TMDB API Read Access Token, and save it. The token is stored on the device. You can remove the token or clear the metadata cache from the same screen.

For a personal build, copy `apps/30nama-tv/web/js/tmdb-token.example.js` to `tmdb-token.js` in the same directory and configure your token. Keep private tokens and builds containing them out of public repositories.

## Remote controls

| Control | Browsing | Playback |
|---|---|---|
| Arrows | Move between controls and cards | Left/Right seek; Up opens playback options; Down opens series episodes |
| OK | Open a title or activate a control | Activate the selected control |
| Hold OK | Open the title's available actions | — |
| Play/Pause | Open or close the sidebar | Pause or resume |
| Back | Close a menu or return to the previous screen | Close the current panel, then exit playback |

## Compatibility and verification

Version 1.6.64 was installed and launched on a Samsung Q82B TV. Browser regression checks cover catalogue loading, year filtering beyond the first three pages, and retry recovery. Live Popular-by-year catalogue results remain unverified.

## Project and license

This community project is unaffiliated with 30nama. A valid 30nama account and subscription are required for subscription content. Media is supplied by the service.

Released under the [MIT License](LICENSE). The bundled Vazirmatn fonts use the SIL Open Font License.
