---
name: my-slides-creator
description: >-
  Creates self-contained, interactive 16:9 HTML5 executive and technical slide
  presentations (Cylances style) with alternating dark motion-graphics and
  light Cloudstyle slides, a toggleable speaker notes drawer (N), fullscreen
  mode (F), silent MP4 demo chapter-jump controls, and interactive live widgets.
  Use when the user asks to create an HTML presentation, interactive web slides,
  or convert a Google Slides deck or talk outline into an offline-ready HTML
  deck. Do NOT use for native Google Slides API edits (use gslides) or Google
  Docs (use gdocs).
metadata:
  icon: "❤️"
---

# My Slides Creator (`my-slides-creator`)

Build self-contained, offline-ready, interactive 16:9 HTML5 slide presentations matching Michal Minařík's executive and technical talk style.

---

## 1. Starting Point & Workspace Layout

Always start from the reusable starter template:
- Template: `~/.gemini/config/skills/my-slides-creator/resources/deck-template.html`

Store every new presentation in its own local project directory so local `<video>` assets play with zero buffering:

```text
$HOME/projects/<slug>-slides/
├── index.html          # Self-contained 16:9 presentation (CSS + HTML + JS + speakerNotes[])
├── notes.html          # Optional: printable / second-screen speaker script sheet
└── videos/             # Optional: local silent 1080p MP4 clips for live narration
    ├── 01_Demo_Topic.mp4
    └── 02_Demo_Topic.mp4
```

Pair this skill with:
- **`my-voice`**: Calm, matter-of-fact engineering tone, zero exclamation marks (`!`), active voice, "teams" instead of "customers" in English, and canonical Google Cloud product naming (**Gemini Enterprise**, **Gemini Enterprise Agent Platform**, **Agent Runtime** - never legacy *Vertex AI*).
- **`my-formatting`**: Short ASCII hyphens (`-`) only across slides, titles, and speaker notes (never em-dashes or en-dashes).

---

## 2. Visual Design System (Dark + Light Alternation)

The engine renders a responsive 16:9 slide card (`max-width: 1260px`, `aspect-ratio: 16 / 9`, `border-radius: 14px`) centered on a dark stage (`#07101d`) with a fixed bottom navigation bar.

### Slide Polarity Rhythm
Alternate dark and light slides to maintain visual energy and clear chapter boundaries:
1. **Dark Motion-Graphics Slides** (`.mg-canvas`, `.mg-canvas-blue`, `.mg-canvas-green`, `.mg-canvas-slate` + `.mg-grid-bg` + 4-color `.rainbow-bar`):
   - Use for **Cover**, **Chapter Break** dividers (`01`, `02`, `03`), and **Closing / Next Steps** roadmaps.
   - Use `.hero-card` (frosted glass panels with 4px left accent bar) and `.road-node` (3-column numbered step cards).
2. **Light Content Slides** (`.slide-light` `#f8f9fa` + `.accent-bar` + white `.card` with 4px top or left accent bar):
   - Use for **Executive Framing**, **Product Overviews**, **Architecture**, and **Demo Slides**.
   - Keep body text high-contrast (`#202124` primary ink, `#4d5156` secondary ink).

### Built-In Presenter UX (Keep Intact from Template)
- **Keyboard shortcuts:** `ArrowRight` / `PageDown` / `Space` (next), `ArrowLeft` / `PageUp` / `Backspace` (previous), `Home` / `End`, **`N`** (toggle speaker notes drawer), **`F`** (fullscreen).
- **Bottom progress bar:** Chapter label (`data-chapter`), segmented clickable slide pills (`grid-template-columns: repeat(N, 1fr)` matching exact slide count), Prev/Next buttons, Notes toggle, Fullscreen toggle, and `01 / NN` counter.
- **Auto-pause on slide change:** Always call `pauseAllVideos()` inside `showSlide(index)`.

---

## 3. Standard Interactive Slide Archetypes

### A. Silent 1080p MP4 Demo Slide (Preferred Over Talking-Head YouTube)
When presenting live, prefer **silent, zero-talking-head HTML5 `<video>` clips** so the presenter can narrate directly:
- Layout: `.split-36-64` (left `36%`: 3 clickable `.chapter-btn` timestamp cards; right `1fr`: `.video-shell` with `<video muted playsinline preload="metadata" controls>`).
- Toolbar: `Play / Pause`, `Restart`, optional YouTube backup link (`target="_blank" rel="noopener"`), and live `timeupdate` status readout (`0:00 / 1:35 · Playing (Muted)`).
- Wire each video with `bindVideoChapters(videoId, chaptersContainerId, statusId, totalLabel)` so active chapter buttons highlight automatically as the video plays.

### B. Embedded YouTube Demo Slide (When No Local MP4 Exists)
- Layout: `.split-62-38` (left: `.video-shell` with responsive `<iframe>` `youtube.com/embed/<ID>?rel=0` + `Open on YouTube` toolbar button; right: 3 `.card` callouts).
- **Important:** If you could not play or inspect the YouTube video directly, label the right column **`Key Capabilities`** (not *"What to Watch in This Demo"*) so cards stay truthful regardless of which excerpt the presenter plays, and add a pre-meeting timestamp-check reminder in speaker notes.

### C. Interactive Context Filter Strip
- Compact dark bar (`.graph-strip`) below 3 overview cards with toggleable `.g-chip` buttons (`+ Public Exposure`, `+ Active Exploit`, `+ High-Priv IAM`, `+ Sensitive Data`) updating an explicitly labeled `Illustrative` queue readout live on click.

### D. Multi-Step Pipeline or 2x2 Scenario Cards
- For technical deep dives, use clickable stage nodes (`01`..`05`) displaying stage details + monospace code/diff preview, or click-to-reveal 2x2 comparison cards.

---

## 4. Mandatory Grounding & Pre-Flight Quality Gate

Run these checks before delivering or uploading any HTML deck:

1. **Zero invented numbers or unverified claims:**
   - Every statistic (`%`, seat count, revenue share, timeframe, pilot duration) must come from verified account notes or primary sources.
   - Explicitly label any synthetic demo numbers as `Illustrative`.
   - Avoid absolute overclaims (use *"to cut false positives"* instead of *"zero false positives"*).
2. **Slide count & progress grid parity:**
   - Verify `slides.length === speakerNotes.length`.
   - Update `.progress-segments` `grid-template-columns: repeat(<N>, 1fr)` to match the exact slide count.
   - Verify every slide footer shows exact `k / <N>` numbering.
3. **Punctuation, voice & terminology lint:**
   - Run a quick check on `index.html` for `0` em-dashes (`\u2014`), `0` en-dashes (`\u2013`), `0` exclamation marks (`!`) in prose, and `0` legacy product names (*Vertex AI*).
4. **Visual fit check (16:9, zero overflow):**
   - Keep content slide titles to 1 line (`<= 72` chars at `25px`).
   - Keep cards to `<= 3` concise bullets (`3 - 15` words each) so nothing clips vertically inside the 16:9 frame.
   - Verify every local `videos/*.mp4` referenced in `<source src="...">` exists on disk and has non-zero size.

---

## 5. Delivery & Sharing Workflow

1. **Local offline copy (Primary for live presenting):**
   - `$HOME/projects/<slug>-slides/index.html` (plus `videos/`).
   - Provide a clickable `file://` link to `index.html` and summarize keyboard controls (`ArrowLeft`/`ArrowRight`/`Space`, `N` for notes, `F` for fullscreen).
2. **External / Drive backup (When sharing or archiving for a session):**
   - Create a dated folder inside `My Drive/Share` using `gdrive mutate mkdir "<Title> - Interactive Slides (<DD. MM. YYYY>)" --parent <SHARE_FOLDER_ID>`.
   - Create a `videos` subfolder if MP4s are used and upload `index.html` + all MP4 files with `gdrive mutate upload`.
   - Bookmark the Drive folder as an actionable URL artifact when created for user review.
