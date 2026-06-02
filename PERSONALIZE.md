# Personalize Your Wheel

This guide turns the default wheel into *yours* — your books, your colors, your
wording. **No coding experience needed.** Everything is explained in plain
English, and every change has a copy-paste prompt you can hand to an AI
assistant if you'd rather not touch the file yourself.

> **Before you start — make a backup.** Copy `index.html` and rename the copy
> `index-backup.html`. If anything ever looks wrong, you can delete your edited
> version and rename the backup back. That's your undo button.

---

## Two ways to edit (pick one)

**Option A — Tell an AI to do it (recommended for non-coders).**
Open this folder in **Claude Code**, **Codex**, or **Cowork**, and describe what
you want in plain words. The AI opens `index.html`, makes the change, and saves
it. Throughout this guide you'll see boxes like this:

> 💬 *"Change the wheel's title to 'Pick My Next Read'."*

Just paste the line into your assistant. You can also combine several at once:
*"Pre-load my five books, change the title to X, and use a rose-and-gold color
scheme."*

**Option B — Edit the file yourself.**
Right-click `index.html` ▸ **Open with** ▸ a text editor (Notepad, Notepad++,
VS Code — anything but Word). The parts you'd want to change are near the top
and bottom of the file, each marked with a loud comment like `EDIT HERE`. Make
your change, **Save**, then double-click `index.html` to see it. If you don't
see the change, refresh the browser (Ctrl+R / Cmd+R).

---

## 1. Add your own books

There are two book lists, and they do different things:

- **`DEFAULT_BOOKS`** — what shows up the *first* time someone opens the wheel.
  This is the one you want for your website (your titles, ready to spin).
- **`SAMPLE_BOOKS`** — what loads when someone clicks the **"Sample Shelf"**
  button. Nice for a "show me an example" moment.

> 💬 *"Pre-load the wheel with these books and use the same list for the sample
> shelf: [paste your titles here]."*

**To do it by hand:** open `index.html`, scroll to the `<script>` near the
bottom, and find the block labeled **`EDIT HERE`**. Replace the titles between
the brackets. Keep each title in `"quotation marks"` with a comma after it
(the last one doesn't need a comma):

```js
const DEFAULT_BOOKS = [
  "Deadlines & Demon Deals",
  "Your Second Title",
  "Your Third Title",
  "Your Fourth Title"
];
```

> **Apostrophes are fine** — `"Howl's Moving Castle"` works because the title is
> wrapped in *double* quotes. Just don't use double quotes *inside* a title.

---

## 2. Change the title and wording

The big heading, the little label above it, and the intro sentence are all plain
text near the top of the `<body>`. Find the section marked **`HEADER TEXT`**:

```html
<div class="kicker">A Library Divination</div>
<h1>Wheel of <em>Comfort</em> Reads</h1>
...
<p class="intro">Feed the wheel your maybe-next books, ...</p>
```

- The `<em>...</em>` tags make that one word italic and copper-colored. Move
  them around whichever word you want emphasized.
- The word in the **center of the wheel** ("Read") is a little lower, marked
  with a comment — change it to anything short ("Spin", "Next", a tiny emoji).

> 💬 *"Change the heading to 'The Hartwell Reading Wheel', the small label above
> it to 'Antihero Roulette', and rewrite the intro in a dry, anti-hustle voice."*

---

## 3. Colors & themes

The wheel comes with **four built-in themes** — Deco Lounge, Midnight & Gold,
Rose Quartz, and Forest & Honey — and a little row of buttons under the intro
that switches between them live. (See §4 for turning that row on or off.)

**To recolor to YOUR brand** — the whole point — easiest first:

> 💬 *"Re-theme the wheel to my brand colors: [your hex codes or color names].
> Update the page background, panels, wheel rim, slices, and confetti so it all
> matches, and make it the default theme."*

By hand: every theme is an entry in the **`THEMES`** block inside the
`<script>`. To tweak one, change its colors there:

- the **`css`** values feed the page (background, panels, buttons, text);
- **`slices`** are the wedge colors (`fill` = wedge, `ink` = the text on it —
  keep them readable against each other);
- **`confetti`** and **`rim`** color the wheel's celebration and metal edge.

To add a brand-new theme, copy a whole entry, give it a new key and `label`,
change the colors, and point `DEFAULT_THEME` (see §4) at it.

Ready-made palettes — every hex spelled out, plus copy-paste prompts — are in
**[THEMES.md](THEMES.md)**.

---

## 4. The theme switcher (preview, then lock)

Two settings near the top of the `<script>` control the row of theme buttons:

```js
const SHOW_THEME_SWITCHER = true;      // false hides the buttons
const DEFAULT_THEME = "deco-lounge";   // which theme loads first
```

- **While you're deciding:** leave `SHOW_THEME_SWITCHER` **on** and click the
  buttons to see all the looks. The wheel remembers your last pick.
- **On your published site:** usually set `DEFAULT_THEME` to your favorite and
  switch `SHOW_THEME_SWITCHER` to **`false`**, so readers just see your brand
  with no buttons. (With the switcher off, every visitor gets `DEFAULT_THEME`.)

> 💬 *"Set the default theme to Rose Quartz and hide the theme switcher."*

---

## 5. Change the fonts (optional)

The design uses three free Google Fonts: **Cormorant Garamond** (the serif),
**Jost** (the sans-serif), and **Marcellus**. To switch fonts:

> 💬 *"Change the wheel's fonts to [your fonts] from Google Fonts and update the
> font link at the top."*

By hand: pick fonts at [fonts.google.com](https://fonts.google.com), replace the
`<link ... fonts.googleapis.com ...>` line near the top, then update the
`--display`, `--ui`, and `--roman` lines in `:root` to name your new fonts.

---

## 6. See your changes

- **Local file:** save the file, then double-click `index.html` (or refresh the
  browser tab if it's already open).
- **In an AI assistant:** many show a live preview panel. If not, open the file
  in your browser the same way.
- Spin the wheel a couple of times to make sure your colors and books look right
  at speed.

---

## 7. When you're happy — share it

See the **"Put it on your website"** section of [README.md](README.md) for the
three ways to publish: a free GitHub Pages link, an embed on your existing site,
or a direct file upload.

---

## If something breaks

Don't panic — you can't damage anything permanent.

- **Fastest fix:** delete your edited `index.html`, rename `index-backup.html`
  back to `index.html`, and start again.
- **Ask the AI:** paste the problem in plain words —
  > 💬 *"The wheel went blank after my last change. Can you find what broke and
  > fix it?"*
- **Most common slip when editing by hand:** a missing comma between book
  titles, or a `"quote"` that got deleted. The `EDIT HERE` block is the first
  place to look.

That's everything. Have fun with it.
