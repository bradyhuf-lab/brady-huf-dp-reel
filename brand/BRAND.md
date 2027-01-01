# Brady Huf Brand Guide

The look and voice of **reel.huf.media**, written down from the site's code (`index.html`, `chevy-fleet.html`) so any future page, case study or social asset matches it.

Visual version of this guide: `brand/index.html` (open it in a browser).

---

## 1. Identity

| | |
|---|---|
| Name | **Brady Huf** |
| Subtitle | **Content Creation** |
| Contact | **brady@huf.media** |
| Domain | **reel.huf.media** |

### Positioning: Content Creation
- **What it is:** an extra shooter on a production who gets a lot more content out of the same shoot, for social media and other uses.
- **How it works:** shadow shooting behind the stills/photo team and the video/motion team.
- **The promise:** more content from the shoot, without bothering motion or stills.
- **About section (homepage, `#about`):** heading "About Brady", third-person copy beside the cutout portrait. The live copy is in `index.html`.
- **Proof on the site:** the GM Fleet case study, and Autumn Spadaro's (Assistant Director) quote about anticipating the motion team and keeping the schedule.
- Approved tagline (Jan 2027). Say "content creation" in running copy ("I handled content creation"); capitalize it as a title (Content Creation) in headings and pitches.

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
| `--muted` | `#98958D` | Captions, secondary text |
| `--line` | `rgba(244,241,234,.14)` | Hairline dividers on dark |
| `--paper` | `#ECE8DF` | Footer background (inverted) |
| `--paper-label` | `#625E57` | Captions on Paper |
| Paper line | `rgba(10,10,10,.2)` | Dividers on the Paper footer |
| `--glass` | `rgba(24,24,23,.56)` + `blur(20px) saturate(170%)` | Floating controls over footage |
| `--glass-edge` | `rgba(244,241,234,.16)` | 1px edge on glass controls |

---

## 3. Typography

Both fonts are free on Google Fonts:

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Big+Shoulders+Display:wght@700;800;900&family=Schibsted+Grotesk:wght@400;500&display=swap">
```

| Role | Font | Weights | Rules |
|---|---|---|---|
| Display | **Big Shoulders Display** | 700 / 800 / 900 | Always UPPERCASE. Tight line-height (`.78`–`1`). |
| Body | **Schibsted Grotesk** | 400 / 500 | Sentence case. 16px, line-height 1.5. |

Fallbacks: `"Arial Narrow", Impact, sans-serif` (display) · `"Helvetica Neue", Arial, sans-serif` (body).

### Type scale (from the site)

| Element | Font / weight | Size | Line-height | Tracking |
|---|---|---|---|---|
| Homepage hero lockup ("Brady Huf" over "Content Creation") | Display 900 over Display 800 | Centered in the middle of the screen, 16px low to balance the nav. Name `12.3vw`; `20vw` on phones. Subtitle `.5272em` of the name, so both lines are the same width | `.78` / `.95` | `-0.012em` / `.05em` |
| Case study hero title ("GM Fleet") | Display 900 | "GM Fleet" uses the custom straight-diagonal M ("Huf M"), here and on the homepage. Size type with `font-size` only, never stretch it. Fitted to the full width: `27.5vw`; `46vw` on two lines on phones | `.78` (`.87` phones) | `-0.012em` |
| Case study hero subtitle ("Case study") and closing email | Display 800 / 900 | `clamp(2.5rem, 5vw, 7.5rem)`; `12vw` on phones | `.95` / `.84` | `0` / `-0.015em` |
| Case study section titles and numbers ("Approach", "Video", "Stills", "3,509") | Display 900, **filled** | One size for all: `clamp(4.5rem, 10.4vw, 16rem)`; `16vw` on phones | `.8` | `-0.014em` (numbers `-0.02em`) |
| Section title ("Mitsubishi", "GM Fleet") | Display 800, **outlined**: transparent fill, `1.5px` Bone stroke | `clamp(4rem, 15vw, 17rem)` | `.8` | `0` (outlines must not touch) |
| Homepage case study block | Display 900 | "Case Study" over "GM Fleet", both the same width: `16.6cqw` / `20.45cqw` across 70% of the column, stats `9cqw` and the link stacked beside them. Phones: full width, `23.7cqw` / `29.2cqw`, stats `5.5rem`. Type always starts below the trucks | `.82` | `-0.014em` |
| Footer email | Display 900 | `clamp(2.4rem, 13.4vw, 17rem)` | `.84` | `-0.015em` |
| Footer name | Display 900 | `clamp(2.4rem, 7vw, 6.6rem)` | `.84` | `-0.015em` |
| Card title ("Farmers Market") | Display 800 | `clamp(1.15rem, 2.3vw, 2.1rem)` | `1` | `-0.004em` |
| Header wordmark | Display 900 | `1.45rem` | `1` | `0.015em` |
| Quote | Body 400, max `38ch` | `clamp(1.35rem, 2.5vw, 2.4rem)` | `1.3` | `-0.018em` |
| Case-study copy | Body 400, max `52ch` | `clamp(1.1rem, 1.6vw, 1.45rem)` | `1.5` | `-0.008em` |
| Body | Body 400 | `1rem` | `1.5` | `0` |
| Caption | Body 400 | `0.9375rem` | `1.4` | `0` |

**Tracking follows size.** Big type tightens, body stays near `0`.

---

## 4. Layout

- **Edge to edge.** Content runs the full width with a side gutter of `clamp(16px, 3vw, 40px)` (never less than the phone's safe area).
- **Portfolio wall:** hand-composed spreads that mix large, wide, tall and small tiles, never a uniform grid. Video is never cropped: the wall is built on 9:16 cells, so every clip shows its whole frame and photos crop to fill around it. Each photo has a focus point so crops keep faces and vehicles in view. The four favorite stills lead.
- **No gaps.** Photos and video cards in grids, strips and hero walls butt edge to edge and run the full screen width.
- **Footage is square and flat:** no rounded corners, shadows or frames. The only gradient is the dark fade that keeps type readable over it.
- **Hairlines** (`--line`, 1px) separate sections and stats. No boxes around text on the live pages.
- **Section spacing:** `clamp(80px, 11vw, 168px)` below each work band.
- **Page order:** glass header → hero wall → work bands → quote. Homepage: portfolio, quote, kit, case study, About with portrait. Case study: numbers, Approach, video, stills, quote. The quote always comes after the work. Footer with the big email: Ink on the homepage, Paper on the case study.
- **Case study grid:** one gap between sections (`--band`), one between a title and its content (`--step`), and one shared vertical line (`--split`) where the numbers, the Approach photo, the quote and the closing links all start. Ink for the work, Paper for the numbers and footer, no in-between blacks.
- **Section headers:** the title alone. No eyebrow above it and no label row below it.
- **Desktop column:** below the hero, text sits in one centered column (max `1520px`) while photos and video still run edge to edge. Thin sections get larger type or a frame from the shoot, never empty space.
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
- Browse by mouse drag, swipe, trackpad, arrow keys or the prev/next buttons. It never moves on its own and never captures vertical scrolling. A counter (`1–4 of 39`) and a 1px bar show position.
- Hover shows a frame's caption over a dark fade. A drag never opens a photo.
- The case study groups its stills by vehicle and location (`group` in `PHOTOS`). Each group is a chapter with a jump link above the strip and a wider gap in it. The viewer still swipes through all of them.
- Every photo gets descriptive alt text (what's in the frame, e.g. "White Silverado parked below quarry walls"). It doubles as the caption in the viewer.

### Viewer
- One viewer for photos and video, identical on both pages. Counter top left, `Close` top right, arrows at the sides (bottom on phones), caption underneath.
- The page's own thumbnail shows instantly; the large file fades in over it.
- Keyboard: `Esc` closes, `←` `→` move between stills.
- Touch or drag: sideways for the next still, down to dismiss.

### Adding GM Fleet work
- Everything goes in the `VIDEOS` and `PHOTOS` lists at the top of the script in `chevy-fleet.html`, one line per item. Add `size: [width, height]` only if a still isn't 2:3.
- The Video section appears with the first clip. The "being added" note disappears at 52 stills and 10 videos. The case study states 62 pieces of content: 52 retouched stills and 10 motion cuts.
- `index.html` has its own `PHOTOS` list for the homepage.

### Share images
- `og-content-creation.jpg` (homepage) and `og-chevy-fleet.jpg` (case study), 1200×630: five vertical frames side by side with no gaps, the giant Bone title along the bottom and the subtitle under it.

---

## 6. Material + motion

### Glass
- Glass is for things that **float over footage or scrolling content**: the header, viewer controls and play buttons. Controls are pills or circles, at least **44px** tall.
- The header has no bar and no border. Its blur and tint fade out at the lower edge, and it turns to Paper glass over a Paper footer.
- Never put glass on glass, and never use it for text blocks or footage.

### Touch
- **Everything answers on press, not release:** controls scale to `.95` and tiles dim in place in 80ms, then ease back over `.4–.5s`.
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

- **Short and plain.** Let the work talk.
- **`·` only in clip titles:** `GMC Savana · Roadside`.
- Display headings are UPPERCASE (set by CSS, so type them in normal case in the HTML).
- Case-study copy is **first person**, plain and factual.
- Testimonials: the quote word for word, then a 56px round monochrome portrait and **Name** (bold) with the role or company underneath. Never edit a client's words.
- Client names are the section titles (`Mitsubishi`, `GM Fleet`). It is always **GM Fleet**.
- When describing the service, lead with the outcome (**more content from the same shoot**) and the low-friction part (**without bothering motion or stills**). Shadow shooting is the how, not the headline.

---

## 8. Do / Don't

**Do**
- Keep everything on Ink with Bone type.
- Use the two fonts only, each in its role.
- Lead with footage; let the heading carry the section and keep copy to a short paragraph.
- Use only real, verified numbers: 3,509 photos shot, 52 retouched stills, 10 motion cuts, 62 pieces of content. "Up to 3× the finished assets" is the service promise, not a GM Fleet stat.

**Don't**
- Add colors, accent tints or a light theme.
- Put small labels (eyebrows) above headings, or set anything in a monospace font.
- Round, shadow or box the footage. Only floating controls are pills.
- Publish placeholders. If work isn't ready, leave it out and say more is coming.
- Set display type in lowercase or sentence case.
- Paraphrase or "clean up" testimonials.

---

## 9. Files in this repo

| File | What it is |
|---|---|
| `index.html` | Live homepage (Content Creation) |
| `chevy-fleet.html` | Live GM Fleet case study, linked from the homepage |
| `brand/BRAND.md` | This guide |
| `brand/index.html` | Visual version of this guide (`noindex`) |
| `media/` | Videos, posters, portrait, stills (`media/photos/<width>/`) |
| `og-content-creation.jpg`, `og-chevy-fleet.jpg` | Share images |
| `CNAME` | Custom domain: `reel.huf.media` |
