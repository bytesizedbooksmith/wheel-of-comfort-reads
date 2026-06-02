# Themes

All four of these color schemes are **already built into `index.html`**. The row
of buttons under the intro switches between them live, and the wheel remembers
your pick. This file is the reference: the exact colors in each one, plus
copy-paste prompts for when you want to tweak a theme or build your own.

## How to use them

**Just want to look?** Open `index.html` and click the theme buttons. Done.

**Want to lock one in for your site?** Set `DEFAULT_THEME` to its key (shown
under each theme below) and turn `SHOW_THEME_SWITCHER` to `false` — both are near
the top of the `<script>`. See [PERSONALIZE.md](PERSONALIZE.md) §4.

> 💬 *"Set the default theme to Forest & Honey and hide the switcher."*

**Want to change a theme's colors, or add your own?** Each theme is an entry in
the `THEMES` block in the `<script>`. The easiest route is to hand the prompt
under each theme (or your own brand colors) to Claude Code / Codex / Cowork:

> 💬 *"In index.html, change the Deco Lounge theme to use my brand colors:
> [list]. Keep the slice text readable."*

By hand, match the hex codes below to that theme's `css`, `slices`, `confetti`,
and `rim` values. (See [PERSONALIZE.md](PERSONALIZE.md) §3.)

> **Tip:** these are *starting points*. The best theme is your own brand colors.
> Just tell your assistant: *"Re-theme the wheel using my brand palette: [your
> hex codes or color names]."*

---

## 1. Deco Lounge — *the default*

Jewel-box Art Deco: deep teal, polished copper, and a blush accent. Warm, a
little theatrical, gender-neutral-cozy. This is what you already have.

| Role | Color |
|------|-------|
| Background | teal `#0d2a28` → `#0a201e` |
| Metallic accent | copper `#b9744a`, light `#d99a6c`, deep `#8a4e2e` |
| Accent / spin button | blush `#d4837a` |
| Panels | warm marble `#fbf6ee` / `#f1e4d2` |
| Text on dark | cream `#f4e9d6` |
| Wheel slices | teal `#14403a`, blush `#d4837a`, copper `#b9744a`, soft teal `#2c625b`, sand `#e8d6ba`, deep blush `#a8554d` |

> 💬 *"Reset index.html to the Deco Lounge theme: teal background, copper metal
> accents, blush spin button, warm marble panels."*

---

## 2. Midnight & Gold

Black-tie elegance: deep midnight navy, gilded gold, a soft amethyst accent.
Reads as luxe and a little mysterious — lovely for fantasy, gothic, or
high-romance brands.

| Role | Color |
|------|-------|
| Background | navy `#0b1430` → `#070d1f` |
| Metallic accent | gold `#c9a24a`, light `#e6c878`, deep `#8a6b22` |
| Accent / spin button | amethyst `#8f76c0` |
| Panels | warm ivory `#fbf6ee` / `#ece2cb` |
| Text on dark | ivory `#f3eede` |
| Wheel slices | navy `#16224a`/ink ivory · amethyst `#8f76c0`/ink `#1a1230` · gold `#c9a24a`/ink `#2a2008` · steel-navy `#2a3a6b`/ink ivory · sand `#ded3b4`/ink `#16224a` · deep amethyst `#614e8c`/ink ivory |
| Confetti | `#e6c878`, `#8f76c0`, `#f3eede`, `#c9a24a`, `#a890d6` |

> 💬 *"Apply a Midnight & Gold theme to index.html: midnight-navy background
> (#0b1430 to #070d1f), gold metallic accents (#c9a24a / #e6c878 / #8a6b22),
> amethyst spin button (#8f76c0), warm ivory panels and text. Recolor the wheel
> rim to gold, set the slices to navy / amethyst / gold / steel-navy / sand /
> deep-amethyst with readable text, and match the confetti."*

---

## 3. Rose Quartz

Soft, romantic, and warm: dusty rose, rose-gold shimmer, and cream on a deep
plum ground. Made for romance, women's fiction, and anything tender.

| Role | Color |
|------|-------|
| Background | plum `#3a2230` → `#21121d` |
| Metallic accent | rose-gold `#c98a73`, light `#e0a98f`, deep `#9c5f4a` |
| Accent / spin button | rose `#d98a9e` |
| Panels | warm cream `#f8efe9` / `#efdcd2` |
| Text on dark | cream `#f6ece6` |
| Wheel slices | dusty rose `#c97a8e`/ink `#3a1722` · rose-gold `#d8a48f`/ink `#3a2018` · plum `#5a3a4a`/ink cream · mauve `#8a5a6e`/ink cream · cream `#efd9cf`/ink `#4a2530` · deep rose `#a85a6e`/ink `#fbeee9` |
| Confetti | `#e0a98f`, `#d98a9e`, `#f6ece6`, `#c98a73`, `#e7a6b6` |

> 💬 *"Apply a Rose Quartz theme to index.html: deep plum background (#3a2230 to
> #21121d), rose-gold metallic accents (#c98a73 / #e0a98f / #9c5f4a), dusty-rose
> spin button (#d98a9e), warm cream panels and text. Recolor the wheel rim to
> rose-gold, set the slices to dusty rose / rose-gold / plum / mauve / cream /
> deep-rose with readable text, and match the confetti."*

---

## 4. Forest & Honey

Cottagecore comfort: deep forest green, warm honey-amber, terracotta, and cream.
Earthy and snug — perfect for cozy fantasy, cottage romance, and slow living.

| Role | Color |
|------|-------|
| Background | forest `#143020` → `#0a1c11` |
| Metallic accent | honey `#c78a3a`, light `#e0a85a`, deep `#8a5e22` |
| Accent / spin button | terracotta `#cc7a52` |
| Panels | warm cream `#f5efdd` / `#e9dcc0` |
| Text on dark | cream `#f4ecd6` |
| Wheel slices | forest `#1c4a30`/ink cream · honey `#d99a4c`/ink `#2a1c08` · terracotta `#cc7a52`/ink `#fdf2e4` · sage `#4a7a5a`/ink cream · cream `#e8d6b4`/ink `#1a3a24` · bark `#6e4a2e`/ink cream |
| Confetti | `#e0a85a`, `#cc7a52`, `#4a7a5a`, `#f4ecd6`, `#d99a4c` |

> 💬 *"Apply a Forest & Honey theme to index.html: deep forest-green background
> (#143020 to #0a1c11), honey-amber metallic accents (#c78a3a / #e0a85a /
> #8a5e22), terracotta spin button (#cc7a52), warm cream panels and text.
> Recolor the wheel rim to honey, set the slices to forest / honey / terracotta
> / sage / cream / bark with readable text, and match the confetti."*

---

## Making your own

A good theme needs just four decisions:

1. **A background** (usually deep and dark, so the wheel pops).
2. **A metallic accent** (the rim, headings, small flourishes — copper, gold,
   rose-gold, brass…).
3. **A spin-button / accent color** (the warm "press me" color).
4. **5–6 slice colors** that look good together and have readable text on each.

Then hand it all to your assistant:

> 💬 *"Build me a custom theme for index.html from these brand colors: [list].
> Use the darkest for the background, the metallic one for the rim and accents,
> and pick 5–6 readable slice colors. Show me the result."*
