# Equip Sports website

The source for **https://equipsports.org**, the site for Equip Sports, a Novato nonprofit that offers strength, speed and injury-prevention training for young athletes.

This file explains how the site works, so that anyone helping with it (a volunteer, a board member or a Claude Code session) can start without guessing.

---

## How it goes live

- The site is hosted free on **GitHub Pages**, and the `CNAME` file points the domain `equipsports.org` at it.
- **The `main` branch is the live site.** Anything merged into `main` is public within a minute or two.
- Make changes on a separate branch. Preview them, then merge into `main` only after Andy approves.
- There's no build step and no framework. Each page is one self-contained HTML file, with its styles inside it.

## What's in the repo

| File | What it is |
|---|---|
| `index.html` | Home page: hero, programs, the Signed Wall, the call to action |
| `training.html` | Training programs |
| `community.html` | Community programs and partners |
| `about.html` | History, team and board bios |
| `donate.html` | Donation page |
| `contact.html` | Contact details |
| `img/athletes/` | Photos for the Signed Wall |
| `favicon.svg`, `apple-touch-icon.png` | Browser tab and phone home-screen icons |
| `og-image.png` | Preview image shown when a link is shared (1200 × 630) |
| `CNAME` | The custom domain. **Don't edit or delete it**, or the domain stops working |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. Leave it in place |

**Shared parts aren't shared files.** The header and nav, the footer, and the mobile styles in each page's `<style>` block are copied into all six pages. If you change one, change it on **every page**.

## Look and feel

Keep new work in this style so the site stays consistent.

**Fonts** (Google Fonts, loaded in each page's `<head>`)
- **Barlow Condensed**, weight 800, uppercase: headings and athlete names
- **Inter**, weights 400–600: body text, nav and buttons

**Colors**

| Use | Hex |
|---|---|
| Page background (navy) | `#0B1220` |
| Card background | `#0E1628` |
| Borders and dividers | `#18243A`, `#1E2B42` |
| Brand blue (logo, labels, accents) | `#009DDE` |
| Link blue / hover | `#7CCBF0` / `#B8E4F8` |
| Headings and main text | `#F5F7FA` |
| Body text | `#C3CBD8`, `#C9D1DD` |
| Small or muted text | `#8C97AB` |
| Gold accent | `#E8B04B` |

**Mobile:** each page has a `@media (max-width: 700px)` block. Check every change on a phone-width screen before merging.

## Common updates

### Add an athlete to the Signed Wall (home page)

1. Get a portrait photo the athlete and their family have agreed to share. Crop it to **4:5 (640 × 800)**, save it as a JPEG under 150 KB, and name it after the college, e.g. `img/athletes/ucla.jpg`.
2. In `index.html`, find the section labeled "The Signed Wall." Copy one whole `<article>…</article>` card and paste it after the last one.
3. In the copy, update:
   - the photo path and its `alt` text
   - the name, the college and the details line (sport · high school · class year)
   - the two school colors: the badge border and the thin stripe under the photo (`linear-gradient(90deg, PRIMARY 0 70%, SECONDARY 70% 100%)`)
4. Check that the cards still line up on desktop and on a phone.

### Seasonal banners

Remove time-limited banners (for example, Giving Tuesday) once the campaign ends, and note the removal in the change description.

### Change text

Find the wording in the right page and edit it in place. Keep headings in the existing style (uppercase, Barlow Condensed).

## Ground rules

- **No secrets, ever.** This repo is public, and so is its full history. Never add passwords, API keys, private emails or phone numbers that aren't already on the site.
- **Only publish athlete information that families have agreed to share.** Anything committed here stays in the history even after it's removed from the site.
- **One clear change per request**, with a short, plain description (e.g. "Fix Seattle U athlete name").
- **Preview before going live.** Nothing merges into `main` without Andy's OK.

## Working on it with Claude Code

Start a session on this repo and say in one sentence what "done" looks like, for example: *"Add a Signed Wall card for a new commit to UC Davis. Photo is attached."* Claude makes the change on a branch, shows a preview, and merges only after approval.
