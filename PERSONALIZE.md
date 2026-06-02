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

## 3. Change the colors

Color lives in **three** places. The easy way handles all of them at once:

> 💬 *"Re-theme the whole wheel to my brand: deep plum background, warm gold
> accents, soft cream text. Update the page background, the panels, the wheel
> rim, the slice colors, and the confetti so everything matches."*

If you'd rather understand the pieces (or tweak by hand):

1. **The page chrome** (background, panels, buttons, headings) is built from the
   variables in the **`:root`** block near the top of the `<style>`. Change a
   hex code like `--copper: #b9744a;` and it updates everywhere that color is
   used. Hex codes are those `#abc123` color values — you can grab yours from
   your brand kit or any color picker.

2. **The wheel slices** are set separately in **`WHEEL_COLORS`** (in the
   `EDIT HERE` block in the `<script>`). Each line is one slice color:
   ```js
   { fill: "#14403a", ink: "#f4e9d6" },  // fill = wedge, ink = text on it
   ```
   Add or remove lines to change how many colors cycle. Make sure each `ink`
   reads clearly against its `fill`.

3. **The confetti** colors are the `CONFETTI_COLORS` line right below that.

For ready-made schemes (with the exact hex codes already chosen), see
**[THEMES.md](THEMES.md)**.

---

## 4. Apply a ready-made theme

Open **[THEMES.md](THEMES.md)**, pick a look you like, and:

> 💬 *"Apply the 'Midnight & Gold' theme from THEMES.md to index.html."*

Your assistant will handle every color spot for you. Each theme in that file
also lists its hex codes if you want to apply them by hand.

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
