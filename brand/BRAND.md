# Brady Huf · Photo + Video — Brand Guide

The look and voice of **reel.huf.media**, written down from the live site's code (`index.html`) so any future page, case study or social asset matches it.

Visual version of this guide: `brand/index.html` (open it in a browser).

---

## 1. Identity

| | |
|---|---|
| Name | **Brady Huf** |
| Descriptor | **Photo + Video** |
| Site / reel title | **Social Reel** |
| Contact | **brady@huf.media** |
| Domain | **reel.huf.media** |

### Positioning: Content Expansion Shooter
- **What it is:** an extra shooter on a production who gets a lot more content out of the same shoot, for social media and other uses.
- **How it works:** shadow shooting behind the stills/photo team and the video/motion team.
- **The promise:** more content from the shoot, without bothering motion or stills.
- **Proof on the site:** the Chevy Fleet case study, and Autumn Spadaro's (Assistant Director) quote about anticipating the motion team and keeping the schedule.
- Approved name (Dec 2026). Say "content expansion shooter" in running copy; capitalize it as a title (Content Expansion Shooter) in headings and pitches.

### Wordmark
- `BRADY HUF`, set in **Big Shoulders Display 900**, all caps, letter-spacing `0.02em`, line-height `1`.
- Bone (`#F4F1EA`) on Ink (`#0A0A0A`), or Ink on Paper (`#ECE8DF`) in the footer.
- There is no graphic logo. The wordmark is the logo.

### Monogram
- `BH` in Big Shoulders Display, Bone on Ink. Used for the favicon and app icons (`favicon.ico`, `favicon-32.png`, `favicon-192.png`, `apple-touch-icon.png`).

---

## 2. Color

One dark look. There is no light mode, and no accent color: the footage supplies the color.

| Token | Hex | Use |
|---|---|---|
| `--ink` | `#0A0A0A` | Page background, browser theme color |
| `--ink-2` | `#151515` | Media tiles before they load, stat/role boxes |
| `--fg` (Bone) | `#F4F1EA` | Text, outlined titles, focus rings |
| `--muted` | `#8D8A83` | Labels, secondary text |
| `--line` | `rgba(244,241,234,.14)` | Hairline dividers on dark |
| `--paper` | `#ECE8DF` | Footer background (inverted) |
| Paper label | `#6B675F` | Labels on the Paper footer |
| Paper line | `rgba(10,10,10,.2)` | Dividers on the Paper footer |

> Draft-only: the yellow `#E8C15A` in `chevy-fleet.html` marks **[TBD] placeholders**. It is not a brand color and should disappear once placeholders are filled.

---

## 3. Typography

All three fonts are free on Google Fonts:

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Big+Shoulders+Display:wght@700;800;900&family=DM+Mono:wght@400;500&family=Schibsted+Grotesk:wght@400;500&display=swap">
```

| Role | Font | Weights | Rules |
|---|---|---|---|
| Display | **Big Shoulders Display** | 700 / 800 / 900 | Always UPPERCASE. Tight line-height (`.78`–`1`). |
| Body | **Schibsted Grotesk** | 400 / 500 | Sentence case. 16px, line-height 1.5. |
| Labels | **DM Mono** | 400 / 500 | UPPERCASE, `0.72rem`, letter-spacing `0.14em`, Muted color. |

Fallbacks: `"Arial Narrow", Impact, sans-serif` (display) · `"Helvetica Neue", Arial, sans-serif` (body) · `ui-monospace, Menlo, monospace` (mono).

### Type scale (from the site)

| Element | Font / weight | Size | Line-height |
|---|---|---|---|
| Hero title ("Social Reel") | Display 900 | `clamp(5rem, 17.6vw, 21rem)`; `27vw` on phones | `.78` |
| Section title ("Mitsubishi", "GM Fleet") | Display 800, **outlined**: transparent fill, `1.5px` Bone stroke | `clamp(4rem, 15vw, 17rem)` | `.8` |
| Footer email | Display 900 | `clamp(2.6rem, 12.4vw, 15rem)` | `.82` |
| Footer name | Display 900 | `clamp(2rem, 6.4vw, 6rem)` | `.85` |
| Card title ("Farmers Market") | Display 800 | `clamp(1.4rem, 2.4vw, 2rem)` | `1` |
| Header wordmark | Display 900 | `1.45rem` | `1` |
| Quote | Body 400, letter-spacing `-0.015em`, max `40ch` | `clamp(1.1rem, 2.2vw, 2rem)` | `1.28` |
| Body | Body 400 | `16px` | `1.5` |
| Label | Mono 400 | `0.72rem` (`0.68rem` on media) | — |

---

## 4. Layout

- **Edge to edge.** Content runs the full width with a side gutter of `clamp(16px, 3vw, 40px)` (never less than the phone's safe area).
- **2px gaps** between photos and video tiles. They read as one wall of footage.
- **Square corners. No shadows. No gradients**, except the dark fade that keeps text readable over footage.
- **Hairlines** (`--line`, 1px) separate sections.
- **Generous section spacing:** `clamp(72px, 10vw, 140px)` below each work band.
- **Page order:** header → hero → kind words → work bands (outlined title + mono meta row) → Paper footer with portrait and big email.
- **Section header pattern:** giant outlined title, then one row of two mono labels, left and right (e.g. `Video · 4 spots` / `9:16`).
- **Responsive:** 4 video cards per row → 2 under 860px. Stills: 3 columns → 2 under 860px. Hero wall: 5 panels → 3 under 1100px → 1 under 700px.

---

## 5. Photo + video presentation

### Video
- **Vertical 9:16** is the standard for social work.
- Each clip has three files: a short **muted loop** (autoplays on the page), the **full export** (plays with sound in the viewer) and a **poster JPG**.
- Naming: `media/loop-<name>.mp4`, `media/<name>.mp4`, `media/<name>.jpg`.
- Loops play only while on screen. Only one video plays with sound at a time.
- Card hover label: `PLAY WITH SOUND` (`▶ SOUND` on phones), Ink on Bone.

### Stills
- Exported from the full-res graded files at **800 / 1200 / 1800 / 3200px wide**, saved to `media/photos/<width>/<file>.jpg`.
- Shown in a masonry of 3 columns (2 on phones), filled left to right so the first photos form the top row.
- Click opens the full-screen viewer with `← PREV` / `NEXT →`, a `01 / 13` counter and `CLOSE ✕`.
- Every photo gets descriptive alt text (what's in the frame, e.g. "White Silverado parked below quarry walls").

### Share image
- `og-reel.jpg`, 1200×630: five vertical frames side by side, wordmark top left, mono line `PHOTO + VIDEO · BRADY@HUF.MEDIA`, giant Bone title along the bottom.

---

## 6. Motion

- Slow and quiet: hover zoom on footage `scale(1.03–1.04)` over `.8s`.
- Kind words crossfade every **8 seconds**, with a 1px progress bar; pause on hover or focus.
- Respect **reduced motion**: no autoplay, no zooms, no auto-advancing quotes.

---

## 7. Voice + copy

- **Short.** Labels are a few words. Let the work talk.
- **`+` instead of "and"** in labels: `Photo + Video`, `Booking + inquiries`, `Video + motion`.
- **`·` as a separator:** `Video · 4 spots`, `Autumn Spadaro · Assistant Director`.
- Labels and headings are UPPERCASE (set by CSS, so type them in normal case in the HTML).
- Case-study copy is **first person**, plain and factual.
- Testimonials: the quote word for word, then **Name** (bold) · role or company. Never edit a client's words.
- Client names are the section titles (`Mitsubishi`, `GM Fleet`, `Chevy Fleet`).
- When describing the service, lead with the outcome (**more content from the same shoot**) and the low-friction part (**without bothering motion or stills**). Shadow shooting is the how, not the headline.

---

## 8. Do / Don't

**Do**
- Keep everything on Ink with Bone type.
- Use the three fonts only, each in its role.
- Lead with footage; keep copy to labels and a short paragraph.

**Don't**
- Add colors, accent tints or a light theme.
- Round corners, add drop shadows or put boxes around footage.
- Set display type in lowercase or sentence case.
- Paraphrase or "clean up" testimonials.

---

## 9. Files in this repo

| File | What it is |
|---|---|
| `index.html` | Live homepage (Social Reel) |
| `chevy-fleet.html` | Chevy Fleet case study — **draft**, not linked from the homepage, marked `noindex` |
| `brand/BRAND.md` | This guide |
| `brand/index.html` | Visual version of this guide |
| `media/` | Videos, posters, portrait, stills (`media/photos/<width>/`) |
| `og-reel.jpg` | Share image |
| `CNAME` | Custom domain: `reel.huf.media` |
