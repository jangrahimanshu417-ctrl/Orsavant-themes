# Orsavant themes

The theme gallery the Orsavant app reads (Look & feel > Browse themes, or Treasury > Theme > More themes).
The app downloads `catalog.json` only while the gallery is open, then a theme's file when you tap Get.
Nothing about you is sent: these are plain public files.

## Layout

- `catalog.json`: the list (schema 1). Each entry: `id`, `name`, `blurb`, `version`, `minApp` (the oldest app
  versionCode that can use it), `file`, `size` (bytes), `sha256`, `preview`, `dark`.
- `themes/<id>.orstheme`: the theme pack (a zip with `theme.json` first, then its pictures, 8 MB at most).
- `previews/<id>.webp`: a 600x800 preview shown in the gallery.

The app checks every download's size and SHA-256 against the catalog, then validates the pack before installing it.
If a file doesn't match, it isn't installed.

## Add or update a theme

1. Put the theme's art next to `build_packs.py` (a wide hero and a narrow, portrait hero, both `.webp`; a gold-card
   pack also has its card texture).
2. Add its `theme.json` dictionary to `build_packs.py` and append it to `PACKS`. To update an existing theme,
   raise its `"version"`. Phones that have it (or have it built in) will then show **Update**.
3. Run the script:

       python3 build_packs.py --gallery gallery

   This rebuilds `catalog.json` (sizes and fingerprints included), `themes/` and `previews/`. Themes already in the
   previous gallery are copied unchanged (same bytes, same fingerprints) unless you add `--rebuild-all`.
4. Upload the results to the repository on GitHub:
   - Open the repo, then **Add file > Upload files**.
   - Drag in `catalog.json`, `README.md` and the `themes` and `previews` folders (keep the folder names).
   - Commit to `main`.

Always upload `catalog.json` together with the files it lists. Its sizes and fingerprints must match the uploaded
files exactly, or phones refuse the download.

## Rules for a theme

- `id`: lowercase letters, digits and dashes (2 to 40 characters). It must never be `ember`, `noir`, `ivory` or
  `storybook`.
- Pack `schema` 1. A pack that needs a newer app should set `minApp` to that app's versionCode.
- `"dark": false` makes a light theme (dark words and status-bar icons). Since app 15 (v0.9.3) a hero may also set
  `"opacity"` (0.2 to 1) to soften a busy picture, and `motes` may drift `"left"` or `"right"`; packs using them have
  `minApp` 15.
- Since app 16 (v0.9.5): hero `"fill": true` covers the whole screen; every hero melts away over a long eased fade
  into the colour of its art's bottom rows (so paint the art's foot in the colour you want the page to continue in);
  motion `"golddust"` (drifting gold dust with depth and glints); top-level `"heroCard": "gold"` makes Home's top card a
  gold metal card, with an optional `"cardTexture"` picture (a brushed-gold texture with no words). Older apps ignore
  these, so packs that rely on them have `minApp` 16.
- Since app 19 (v0.9.7): top-level `"emblem"` names a small square picture (144 to 512 px, transparent) shown before
  the theme's name in every theme list (a gem glyph when absent); `"golddust"` draws painted gold-dust sprites (gold-leaf
  flakes that turn and glint, fine glitter, a few soft out-of-focus discs, rare star flashes) and takes `count` (phone),
  `countWide` (unfolded), `bokeh`, `bokehWide`, `stars`, `flakeSize`, `speckSize`, `bokehSize`, `brightness`; `"glint"`
  is a slow, edge-less breathing glow (no band of light sweeps across any more). A gold card texture should keep its
  face plain (no logo or gem of its own) with a slightly darker footer band in its bottom ~18%: the app etches a small
  Orsavant octagon and the wordmark top-left, the tagline top-right, net worth and three figures across the middle, and
  the name and "Member since" on the footer band. Packs that rely on these have `minApp` 19.
- Since app 22 (v0.9.9): top-level `"rays"` — living streaks. The hero's streak light is cut into up to four vertical
  band pictures (transparent `.webp`, light only), placed over the hero as shares of it:
  `"rays": {"layers": [{"file": "rays-narrow1.webp", "x": 0, "y": 0, "w": 0.31, "h": 0.57}, ...], "layersWide": [...],
  "period": [8, 14], "depth": 0.3, "drift": 6}` (`layers` for the narrow art, `layersWide` for the wide art). Bake the
  hero with (1 - depth) of that light: each band then breathes between (1 - depth) and (1 + depth) of its light over its
  own period and flows `drift` dp down, and with motion off the app shows exactly the full art. Packs using it have
  `minApp` 22.
- Since app 28 (v0.9.9.6): NIGHT MOTION (first used by Chandni). Every place is a share of the hero picture, with a
  `…Narrow` twin for the portrait art (`xNarrow`, `spotsNarrow`, `regionsNarrow`, …):
  - `"moon"`: tonight's real moon (the lunar phase from the date: lit on the right while waxing, on the left while
    waning) at `x`, `y`, `radius` (a share of the picture width) in the art's moonlight glow; `glow` (how far the art's
    glow reaches, in moon radii) is toned by `dim` on darker nights, in the `sky` colour; `halo`, `period`,
    `earthshine`, `seas`, `tilt`, `color`, `shade`, `haloColor`, `earthshineColor`. A new moon leaves only a faint halo.
  - `"waterShimmer"`: `count` glints in the moonlight path on the water (`x` its centre, `width` its half-width at the
    foot, `band` [y0, y1]), as bright as tonight's moon.
  - `"fireflies"`: `count` warm points wandering and pulsing in `regions` [[x0, y0, x1, y1], …]; `size` (dp), `speed`.
  - `"drift"`: every `everySec` [25, 60] seconds one blossom leaves a painted flower at `spots` [[x, y], …], falls at
    `fall` dp/s to the `water` line (+ up to `depth`) and fades with a ripple; `size` is its width.
  - `"diyas"`: flickering lamp flames at `spots` [[x, y, size], …] and soft shimmers at `reflections`; `size`, `strength`.
  - `"starlight"`: the art's own painted stars at `spots` [[x, y, size], …] twinkle (no star lands on leaves or roofs).
  - hero `"focusXWide"` crops the wide picture sideways on its own (`focusX` when absent), so the wide art can be
    framed for the unfolded screen and the portrait art for the cover screen. A moon pack's disc is drawn over the
    veil (the veil still shades the art and the moon's halo, so words read while the moon shows at full strength).
  Older apps drop these types (the hero shows still). Packs that rely on them have `minApp` 28.
- Since app 32 (v1.0): MAGIC (the 1.0 collection). Places are shares of the hero picture with `…Narrow` twins:
  - `"watered"`: a soft light rolling along `path` [[x0, y0], [x1, y1]] and back over `period` seconds (`width`,
    `length` as shares of the picture's diagonal, `strength`, `color`, `blend`); the `vine` [x0, y0, x1, y1] warms in
    `vineColor` (`vineStrength`) as the light passes.
  - `"lattice"`: sunlight through a stone lattice that follows the phone's real time of day (cool morning, plain day,
    golden evening, dim silver moonlight at night; `grade` sets how strongly the art is graded): a patch of sun moving
    across the `floor` [y0, y1] with the hour from the window side `fromX`, a star lattice of light inside it (`cell`
    dp, `strength`) drifting slowly, `beams` [[x0, y0, x1, y1], …] (window to floor; `beamWidth`, `beamStrength`)
    breathing, and `motes` dust specks floating in them. `hour` (0–24) pins the time (previews).
  - `"leaffall"`: every `everySec` [min, max] seconds one gold ginkgo leaf leaves one of `spots` [[x, y, size], …],
    falls `fall` of the picture's height over `seconds`, fluttering and turning (`size` dp, `color`, `shade`).
  - `"numberMagic"`: how Home's main amount greets a change — `"style": "glint"` (the digits turn polished silver and
    a glint runs along them; `color`, `shade`) or `"inlay"` (a thin `color` line inlays itself under the amount when
    a record is added, then rests as a hairline).
  - `"golddust"` takes `"direction": "down"` (drifting down and settling). Every gold dust is stirred by scrolling.
  Older apps drop these types (the hero shows still). Packs that rely on them have `minApp` 32. Since 1.0 the app
  offers only its collection (Bidri, Koftgari, Urushi, Jaali, Noir & Or, Gilded Noir, Chandni); a gallery theme with a
  retired id is never shown.
- Pictures: `.webp`, `.png` or `.jpg`, at most 4096 px on a side. The whole pack must be 8 MB or less.
