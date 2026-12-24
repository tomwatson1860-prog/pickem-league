# Seasonal themes

The site can dress up for a season (Halloween, Thanksgiving, Christmas, and so on). Every theme works the same way:
one script near the top of `index.html` adds a class to `<html>` (for example `class="halloween"`), and
everything that belongs to the theme is switched on only while that class is there. With no class, the
site is the plain everyday look.

**Halloween is the blueprint.** It has been taken off the schedule, but all of its pieces are still in
`index.html`, so it can be previewed, reused next October, or copied as the starting point for a new theme.

## Turning a theme on and off

The schedule is the `SCHEDULE` list in the first `<script>` of `index.html`:

```js
var SCHEDULE=[
  ["thanksgiving","2026-11-16T05:00:00Z","2026-12-01T12:00:00Z"],
  ["christmas","2026-12-01T12:00:00Z","2027-01-02T06:00:00Z"]
];
```

Each row is `[class, start, end]`, with times in UTC: the start is included and the end is not. Central
time is UTC−5 in summer and UTC−6 in winter, so midnight Central on Nov 16 is `2026-11-16T06:00:00Z`.
The first matching row wins. Christmas takes over from Thanksgiving at 6 AM Central on Dec 1 and comes
down at the end of New Year's Day (midnight Central, `2027-01-02T06:00:00Z`).

- **Take a theme down:** delete its row. Its code stays dormant.
- **Bring Halloween back:** add a row such as `["halloween","2027-10-01T05:00:00Z","2027-11-02T05:00:00Z"]`.
- **Preview without scheduling:** add `?theme=halloween`, `?theme=thanksgiving`, `?theme=christmas` or `?theme=plain` to the
  address. A new theme's class name has to be added to that `?theme=` pattern in the same script.

## Anatomy of a theme (Halloween as the example)

Each piece is optional, and each one is keyed off the `<html>` class. Halloween uses the prefix `hw-`
and Thanksgiving uses `tg-`; a new theme should pick its own short prefix.

| Piece | Where it is in `index.html` | Halloween |
|---|---|---|
| **Schedule and preview** | first `<script>` in `<head>`: `SCHEDULE` and the `?theme=` pattern | not scheduled; `?theme=halloween` |
| **Tab and home-screen icons** | same script, `ic` object: `[32×32 favicon, 180×180 apple-touch icon]` as base64 PNGs (opaque, no transparency) | Halloween icon set |
| **Browser bar colour** | same script, `tc` object: `[light, dark]` | `#130e1d` for both |
| **Colours** | CSS block `Halloween (blueprint theme …)`: `html:root.halloween { --color-bg … }` redefines the site's colour tokens, so every card, chart and table follows | one night-time palette whatever the visitor's light/dark setting |
| **Show/hide helper** | `.hw-only { display: none; }` and `html.halloween .hw-only { display: block; }` | anything marked `hw-only` appears only in the theme |
| **Decorations in the page** | `hw-only` elements right after `<body>`: `hw-music` button, `hw-sky` (flying bats), `hw-web`, `hw-moon`, `hw-bats` | inline SVG only, no outside images |
| **Occasional visitors** | script `Halloween extras on the full-screen bats layer` (CSS: `lightning and occasional visitors`) | lightning, a ghost, a spider, glowing eyes, a witch; test by hand with `window.hwSpooky` |
| **Music** | songs are synthesized in the `SpookyMusic` engine (no audio files); the `Seasonal music` script's `CFG` lists each theme's songs, button label and the key that remembers "music off" on a device | `bach`, `stalker`, `lake` |
| **Ditkatron artwork** | images in `img/` (`ditkatron_bust/full/face.webp`), listed in `window.__DKX`; CSS block `Ditkatron 9000 in the Halloween theme`; the `T` table in the `Ditkatron 9000 artwork` script sets eye positions, his tagline and speech bubble, and which sky layer he rises in | portrait on the Thoughts card, face on the standings, rises with the lightning |
| **Small touches** | e.g. the Bears corner uses `html.halloween` to pick its dark colours | |

Thanksgiving adds one piece Halloween doesn't have: a `tg-only` card in the page (`tg-heritage`) with
holiday history and the holiday's games.

Christmas (prefix `xm-`) follows the same pattern, with a few extras. Its look is the **Chicago North Pole**,
matching the St. Ditkatron poster: a midnight-navy sky and cards, orange and candy-cane accents, and Ditkatron
is called **St. Ditkatron** while the theme is on.

- **Header:** an evergreen garland with bows, twinkling lights and swinging ornaments, and under the title the
  Chicago North Pole scene (`xm-scene`, prefix `cnp-`): the moon with Santa's sleigh crossing it, the skyline with
  its tallest tower and blinking beacons, a log lodge strung with lights, the candy-cane lamp post with the
  CHICAGO NORTH POLE sign, and a snowbank across the full width. The pictures are `cnpMoon`, `cnpCity`,
  `cnpLodge`, `cnpSign` and `cnpGround` in `window.__XMSVG`; the `Christmas extras` script puts them in the
  header. They are drawn shapes only (no team logos).
- **Snow:** six-armed snowflakes drawn once in the browser and dropped as small images; now and then a gust.
- **Visitors:** the `Christmas extras` script (a shooting star, a tiny sleigh, a waving snowman, the
  "Naughty or Nice Picks" sign, the Chicago North Pole street at the bottom; test by hand with `window.xmSky`) and the
  `Ditkatron 9000 in the Christmas theme` script (St. Ditkatron rising, his sleigh, the elf, and his snowy
  postcard at the bottom left; `window.dkx.rise('santa' | 'sleigh' | 'elf' | 'santawave')`).
  The two take turns so nothing overlaps.
- **St. Ditkatron:** the same script renames him on the Ditkatron Thoughts tab, the card's title and kicker
  ("St. Ditkatron 9000 · The Midway Pickinator") and in the daily take as it is shown; the take itself in
  `index.html` is not changed, so the daily task needs nothing new.
- **Artwork:** `img/st_ditkatron_poster.webp` (the St. Ditkatron poster down to its title, on the Thoughts card),
  `img/st_ditkatron_full.webp` (him cut out of the poster, for when he rises), `img/xm_sleigh_st.webp` (him in the
  sleigh), `img/xm_santa_wave.jpg` (his snowy postcard, full-bleed with sky, framed by CSS as the bottom-left
  visitor), `img/xm_elf_stand.svg`, `img/xm_elf_run.svg`, listed under `christmas` in `window.__DKX`.
- **Font:** Mountains of Christmas (SIL Open Font License) is served from `fonts/` with its licence. The
  browser only downloads it while the Christmas theme is on.
- **Card:** `xm-card` on the Ditkatron Thoughts tab, "Football on Christmas", with the holiday's games.
- **Music:** `jinglebells`, `deckhalls` and `wewish` (public-domain carols, synthesized), plus sleigh bells and a
  robot "Ho ho ho" that only play while the music is on.

## Making a new theme

1. Choose a class name and prefix (for example `christmas` and `xm-`).
2. Copy the Halloween pieces you want, renaming `halloween`/`hw-` to the new names: the colour block, the
   show/hide helper, the decorations, and optionally the visitors script, a `CFG` entry for music, and a
   `__DKX` / `T` entry for Ditkatron artwork.
3. Add the class to the `ic` and `tc` objects and to the `?theme=` pattern.
4. Preview with `?theme=<name>` on a phone and a computer, in light and dark mode, and with reduced motion
   turned on (animations must stop).
5. Add a `SCHEDULE` row when it should go live.

## Rules every theme follows

- Everything is served from the site itself: inline SVG, `data:` icons, files in `img/` and `fonts/`,
  synthesized music. Nothing a theme adds loads from another server.
- Animations respect the visitor's reduced-motion setting and pause while the tab is hidden.
- Music never starts until the browser allows it, and the corner button turns it off for good on that device.
- The daily Ditkatron Thoughts task never touches theme code.
