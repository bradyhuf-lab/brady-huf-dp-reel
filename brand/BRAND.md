# Brady Huf · Photo + Video — Brand Guide

The look and voice of **reel.huf.media**, written down from the site's code (`index.html`, `chevy-fleet.html`) so any future page, case study or social asset matches it.

Visual version of this guide: `brand/index.html` (open it in a browser).

---

## 1. Identity

| | |
|---|---|
| Name | **Brady Huf** |
| Descriptor | **Photo + Video** |
| Site title | **Content Expansion Shooter** |
| Contact | **brady@huf.media** |
| Domain | **reel.huf.media** |

### Positioning: Content Expansion Shooter
- **What it is:** an extra shooter on a production who gets a lot more content out of the same shoot, for social media and other uses.
- **How it works:** shadow shooting behind the stills/photo team and the video/motion team.
- **The promise:** more content from the shoot, without bothering motion or stills.
- **On-set blurb (homepage):** Heading: "What is a Content Expansion Shooter?" Paragraph: "As a content expansion shooter, I am a self-contained, one-person unit alongside motion and stills without ever slowing down the schedule. While the primary crew focuses on the hero spot, I capture the extra video and photography they don't have time to grab: vertical social cuts, platform-ready stills, and client requests that usually wouldn't fit into the schedule. Same shoot day, zero friction on set, up to 3× the finished assets for the client."
- **Proof on the site:** the Chevy Fleet case study, and Autumn Spadaro's (Assistant Director) quote about anticipating the motion team and keeping the schedule.
- Approved name (Dec 2026). Say "content expansion shooter" in running copy; capitalize it as a title (Content Expansion Shooter) in headings and pitches.

### Wordmark
- `BRADY HUF`, set in **Big Shoulders Display 900**, all caps, letter-spacing `0.015em`, line-height `1`.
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
| `--ink-2` | `#151515` | Media tiles before they load |
| `--fg` (Bone) | `#F4F1EA` | Text, outlined titles, focus rings |
| `--muted` | `#98958D` | Labels, secondary text |
| `--line` | `rgba(244,241,234,.14)` | Hairline dividers on dark |
| `--paper` | `#ECE8DF` | Footer background (inverted) |
| `--paper-label` | `#625E57` | Labels on the Paper footer |
| Paper line | `rgba(10,10,10,.2)` | Dividers on the Paper footer |
| `--glass` | `rgba(24,24,23,.56)` + `blur(20px) saturate(170%)` | Floating controls over footage |
| `--glass-edge` | `rgba(244,241,234,.16)` | 1px edge on glass controls |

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
| Labels | **DM Mono** | 400 / 500 | UPPERCASE, `0.72rem`, letter-spacing `0.12em`, tabular figures, Muted color. Header links and viewer controls use 500, normal case, `0.75rem`. |

Fallbacks: `"Arial Narrow", Impact, sans-serif` (display) · `"Helvetica Neue", Arial, sans-serif` (body) · `ui-monospace, Menlo, monospace` (mono).

### Type scale (from the site)

| Element | Font / weight | Size | Line-height | Tracking |
|---|---|---|---|---|
| Hero title ("Content Expansion Shooter", "Chevy Fleet") | Display 900 | Fitted to the full width. Homepage: `8.7vw`; `22.6vw` on three lines on phones (line-height `.87`). Case study: `21–22vw`; `36–38vw` on two lines on phones | `.78` (`.8` phones) | `-0.012em` |
| Section title ("Mitsubishi", "Chevy Fleet") | Display 800, **outlined**: transparent fill, `1.5px` Bone stroke | `clamp(4rem, 15vw, 17rem)` | `.8` | `0` (outlines must not touch) |
| Stat ("3,509") | Display 900, tabular figures | `clamp(6rem, 17vw, 17rem)` | `.78` | `-0.02em` |
| Footer email | Display 900 | `clamp(2.4rem, 13.4vw, 17rem)` | `.84` | `-0.015em` |
| Footer name | Display 900 | `clamp(2.4rem, 7vw, 6.6rem)` | `.84` | `-0.015em` |
| Card title ("Farmers Market") | Display 800 | `clamp(1.15rem, 2.3vw, 2.1rem)` | `1` | `-0.004em` |
| Header wordmark | Display 900 | `1.45rem` | `1` | `0.015em` |
| Quote | Body 400, max `38ch` | `clamp(1.35rem, 2.5vw, 2.4rem)` | `1.3` | `-0.018em` |
| Case-study copy | Body 400, max `52ch` | `clamp(1.1rem, 1.6vw, 1.45rem)` | `1.5` | `-0.008em` |
| Body | Body 400 | `1rem` | `1.5` | `0` |
| Label | Mono 400 | `0.72rem` | `1.5` | `0.12em` |

**Tracking follows size.** Big type tightens, small mono opens up. **Numbers are always tabular** (stats, durations, `01 / 13`), so counters never shift.

---

## 4. Layout

- **Edge to edge.** Content runs the full width with a side gutter of `clamp(16px, 3vw, 40px)` (never less than the phone's safe area).
- **2px gaps** between photos and homepage video tiles; `clamp(20px, 2vw, 32px)` between chapters in the stills strip. The 10-clip case-study grid gets wider gutters: `clamp(12px, 2vw, 32px)`, rows `clamp(32px, 4.4vw, 72px)`.
- **Footage is square and flat:** no rounded corners, shadows or frames. The only gradient is the dark fade that keeps type readable over it.
- **Hairlines** (`--line`, 1px) separate sections and stats. No boxes around text on the live pages.
- **Section spacing:** `clamp(80px, 11vw, 168px)` below each work band.
- **Page order:** glass header → hero wall → quote or numbers → work bands → kit and on-set blurb (homepage) → footer with the big email (Ink on the homepage, Paper on the case study).
- **Section header pattern:** giant outlined title, then one row of two mono labels, left and right (e.g. `Video · 4 spots` / `9:16 · Plays with sound`).
- **Reading rows** are two columns: mono label in the left third, text in the right two thirds. One column under 860px.
- **Responsive:** 4 video cards per row → 2 under 860px. Homepage hero wall: 5 panels → 3 under 1100px → 1 under 700px. No sideways scrolling at any width.

---

## 5. Photo + video presentation

### Video
- **Vertical 9:16** is the standard for social work.
- Each clip has three files: a short **muted loop** (plays on hover or focus), the **full export** (plays with sound in the viewer) and a **poster JPG**.
- Naming: `media/loop-<name>.mp4`, `media/<name>.mp4`, `media/<name>.jpg`.
- The homepage hero is **decorative background**: its muted loops autoplay on load and are not clickable.
- Every other clip rests on its **poster**. Only the one under the pointer or keyboard focus plays its loop, then resets. Touch screens stay on posters; a tap opens the full clip with sound.
- Case-study clips are titled `<Vehicle Model> · <Location>`. Use only models confirmed by a badge or grille.
- Cards carry a round 44px glass play button, bottom left.

### Stills
- Exported from the full-res graded files at **800 / 1200 / 1800 / 3200px wide**, saved to `media/photos/<width>/<file>.jpg`.
- Shown in **one horizontal strip, never cropped**: equal-height frames (`48svh`, 240–640px) that run off both screen edges, with a half-seen frame signaling more. Same strip on both pages, about one screen tall in total.
- Browse by mouse drag, swipe, trackpad, arrow keys or the prev/next buttons. It never moves on its own and never captures vertical scrolling. A counter (`01–04 / 39`) and a 1px bar show position.
- Hover lifts a frame 16px and shows its caption over a dark fade. A drag never opens a photo.
- The case study groups its stills by vehicle and location (`group` in `PHOTOS`). Each group is a chapter with a jump link above the strip and a wider gap in it. The viewer still swipes through all of them.
- Every photo gets descriptive alt text (what's in the frame, e.g. "White Silverado parked below quarry walls"). It doubles as the caption in the viewer.

### Viewer
- One viewer for photos and video, identical on both pages. Counter top left, `Close` top right, arrows at the sides (bottom on phones), caption underneath.
- The page's own thumbnail shows instantly; the large file fades in over it.
- Keyboard: `Esc` closes, `←` `→` move between stills.
- Touch or drag: sideways for the next still, down to dismiss.

### Adding Chevy Fleet work
- Everything goes in the `VIDEOS` and `PHOTOS` lists at the top of the script in `chevy-fleet.html`, one line per item. Add `size: [width, height]` only if a still isn't 2:3.
- The Video section appears with the first clip. The "being added" note disappears at 52 stills and 10 videos. The case study states 62 pieces of content: 52 retouched stills and 10 motion cuts.
- `index.html` has its own `PHOTOS` list for the homepage.

### Share images
- `og-reel.jpg` (homepage) and `og-chevy-fleet.jpg` (case study), 1200×630: five vertical frames side by side, wordmark top left, one mono line, giant Bone title along the bottom.

---

## 6. Material + motion

### Glass
- Glass is for things that **float over footage or scrolling content**: the header, viewer controls and play buttons. Controls are pills or circles, at least **44px** tall.
- The header has no bar and no border. Its blur and tint fade out at the lower edge, and it turns to Paper glass over a Paper footer.
- Never put glass on glass, and never use it for text blocks or footage.

### Touch
- **Everything answers on press, not release:** controls scale to `.95` and tiles to `.975` in 80ms, then ease back over `.4–.5s`.
- Hover zoom on footage is `scale(1.025–1.03)` over `.9s`.

### Viewer physics
- Opens by blur, scale and opacity together, growing from the tile that was pressed and shrinking back to it.
- Drags track the finger 1:1. A flick carries its speed, the ends rubber-band, and any motion can be caught midway.
- Springs: critically damped, response `0.32–0.38s`. A little bounce (damping `.86`) only after a flick.

### Kind words
- One quote at a time, **12 seconds** each, with a 1px progress bar. Pauses on hover, on focus and off screen.

### Accessibility settings
| Setting | What changes |
|---|---|
| Reduced motion | No looping video, zooms, scaling or auto-advancing quotes. Stills crossfade instead of sliding. |
| Reduced transparency | Glass becomes solid Ink or Paper. |
| High contrast | Solid black and white, defined borders, filled section titles. |

---

## 7. Voice + copy

- **Short.** Labels are a few words. Let the work talk.
- **`+` instead of "and"** in labels: `Photo + Video`, `Booking + inquiries`, `Video + motion`.
- **`·` as a separator:** `Video · 4 spots`, `Autumn Spadaro · Assistant Director`.
- Labels and display headings are UPPERCASE (set by CSS, so type them in normal case in the HTML).
- Case-study copy is **first person**, plain and factual.
- Testimonials: the quote word for word, then a 56px round monochrome portrait and **Name** (bold) · role or company. Never edit a client's words.
- Client names are the section titles (`Mitsubishi`, `Chevy Fleet`). It is always **Chevy Fleet**; use `GM / Chevy Fleet` only in a small label.
- When describing the service, lead with the outcome (**more content from the same shoot**) and the low-friction part (**without bothering motion or stills**). Shadow shooting is the how, not the headline.

---

## 8. Do / Don't

**Do**
- Keep everything on Ink with Bone type.
- Use the three fonts only, each in its role.
- Lead with footage; keep copy to labels and a short paragraph.
- Use only real, verified numbers: 3,509 photos shot, 52 retouched stills, 10 motion cuts, 62 pieces of content. "Up to 3× the finished assets" is the service promise, not a Chevy Fleet stat.

**Don't**
- Add colors, accent tints or a light theme.
- Round, shadow or box the footage. Only floating controls are pills.
- Publish placeholders. If work isn't ready, leave it out and say more is coming.
- Set display type in lowercase or sentence case.
- Paraphrase or "clean up" testimonials.

---

## 9. Files in this repo

| File | What it is |
|---|---|
| `index.html` | Live homepage (Content Expansion Shooter) |
| `chevy-fleet.html` | Live Chevy Fleet case study, linked from the homepage |
| `brand/BRAND.md` | This guide |
| `brand/index.html` | Visual version of this guide (`noindex`) |
| `media/` | Videos, posters, portrait, stills (`media/photos/<width>/`) |
| `og-reel.jpg`, `og-chevy-fleet.jpg` | Share images |
| `CNAME` | Custom domain: `reel.huf.media` |
