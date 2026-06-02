# Wheel of Comfort Reads

A pretty, spinnable wheel that picks your next book for you. Type in the titles
on your "maybe" shelf, give the wheel a spin, and let it choose. It's a single
HTML file — no installation, no accounts, no build step. Open it and it works.

Authors are welcome to use it as a personal reading-roulette **or** drop it on
their own website as a fun game for readers (pre-loaded with their own books,
themed to their brand). It's free to use and adapt — see [LICENSE](LICENSE).

![A spinning wheel of book titles in a teal-and-copper Art Deco style](#)
<!-- Tip: replace the line above with a real screenshot once you've themed it. -->

---

## Try it in 10 seconds

1. Download this folder (green **Code ▸ Download ZIP** button on GitHub, then
   unzip it).
2. Double-click **`index.html`**. It opens in your web browser.
3. Type a few book titles, click **Spin the Wheel**.

That's the whole thing. It remembers your list in that browser, so it'll be
there next time too.

---

## What's in this folder

| File | What it's for |
|------|---------------|
| **`index.html`** | The wheel itself. This is the only file you actually *need*. |
| **`PERSONALIZE.md`** | Step-by-step guide to making it yours — your books, your colors, your wording. Written for non-coders. |
| **`THEMES.md`** | Ready-made color schemes (and copy-paste prompts to apply them). |
| **`LICENSE`** | The legal bit. Short version: use it, change it, put it on your site. |

---

## Make it yours

You don't need to know how to code. Two paths:

- **The easy way (recommended):** open this folder in an AI coding assistant
  — **Claude Code**, **Codex**, or **Cowork** — and just *tell it what you want*
  in plain English. For example: *"Pre-load the wheel with my five books and
  change the colors to dusty rose and gold."* It does the editing for you.

- **The hands-on way:** open `index.html` in any text editor (even Notepad) and
  edit the clearly-marked sections near the top. Everything you'd want to change
  is labeled with a big comment like `EDIT HERE`.

Full instructions — including how to add your books, swap the colors, change the
title, and apply a theme — are in **[PERSONALIZE.md](PERSONALIZE.md)**.

---

## Put it on your website

Three common ways, easiest first:

1. **Free public link (GitHub Pages).** If this lives in your own GitHub repo,
   turn on Pages (repo **Settings ▸ Pages ▸ Build from `main` / root**). GitHub
   gives you a live URL like `https://yourname.github.io/wheel-of-comfort-reads/`
   that you can link or share anywhere.

2. **Embed it on your existing site.** Most site builders (Wix, Squarespace,
   WordPress, Showit, Carrd) have an **"Embed" or "Custom HTML"** block. Host
   `index.html` somewhere (GitHub Pages above, or your site's file area) and drop
   in an iframe:
   ```html
   <iframe src="https://yourname.github.io/wheel-of-comfort-reads/"
           style="width:100%; height:1100px; border:0;"
           title="Wheel of Comfort Reads"></iframe>
   ```
3. **Upload the file directly.** If your host lets you upload files, just upload
   `index.html` (renaming it to something like `wheel.html`) and link to it.

`PERSONALIZE.md` walks through each of these in more detail.

---

## Good to know

- **It works offline**, except the fancy fonts come from Google Fonts, so the
  *very first* open needs internet to look exactly right. Without internet it
  still works perfectly — it just falls back to your system's serif font.
- **Your reader's list is private.** The wheel saves the current list only in
  that one browser (using `localStorage`). Nothing is sent anywhere, there's no
  tracking, and no server is involved.
- **No dependencies.** It's plain HTML, CSS, and JavaScript. Nothing to install,
  nothing to keep updated, nothing that can break in a year.

---

## Credits

Built as a free tool for the bookish corner of the internet. Use it, theme it,
share it. If you make something lovely with it, that's the whole point.
