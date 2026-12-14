---
name: Klinik Medika Biru
description: Clinic landing page built as a family health record — chart paper, pen-blue ink, red stamp.
colors:
  chart-paper: "#f4f6f2"
  slip-paper: "#fbfcf9"
  grid-line: "rgba(27, 58, 143, .055)"
  pen-blue: "#17356f"
  pen-blue-deep: "#122a58"
  ink-body: "#2c3e57"
  faded-pen: "#54617a"
  form-rule: "#c3cede"
  stamp-red: "#b3372c"
  stamp-red-soft: "rgba(179, 55, 44, .07)"
  footer-ink: "#17356f"
  footer-text: "#aebdd9"
  footer-label: "#8fa1c4"
typography:
  display:
    fontFamily: "Bricolage Grotesque, Atkinson Hyperlegible, sans-serif"
    fontSize: "clamp(2.3rem, 4.6vw, 3.6rem)"
    fontWeight: 700
    lineHeight: 1.08
    letterSpacing: "-.015em"
  headline:
    fontFamily: "Bricolage Grotesque, Atkinson Hyperlegible, sans-serif"
    fontSize: "clamp(1.7rem, 3.2vw, 2.4rem)"
    fontWeight: 700
    lineHeight: 1.08
  body:
    fontFamily: "Atkinson Hyperlegible, system-ui, sans-serif"
    fontSize: "1.02rem"
    fontWeight: 400
    lineHeight: 1.65
  label:
    fontFamily: "IBM Plex Mono, ui-monospace, monospace"
    fontSize: ".72rem"
    fontWeight: 700
    letterSpacing: ".1em"
rounded:
  sm: "4px"
  md: "6px"
spacing:
  xs: "6px"
  sm: "12px"
  md: "24px"
  lg: "48px"
  section: "clamp(56px, 7vw, 88px)"
components:
  button-primary:
    backgroundColor: "{colors.pen-blue}"
    textColor: "{colors.slip-paper}"
    rounded: "{rounded.sm}"
    padding: "14px"
    typography: "{typography.label}"
  button-nav:
    backgroundColor: "{colors.pen-blue}"
    textColor: "{colors.slip-paper}"
    rounded: "{rounded.sm}"
    padding: "10px 20px"
    typography: "{typography.label}"
  chip-slot:
    backgroundColor: "{colors.chart-paper}"
    textColor: "{colors.pen-blue}"
    rounded: "{rounded.sm}"
    padding: "9px 6px 7px"
    typography: "{typography.label}"
  chip-slot-selected:
    backgroundColor: "{colors.pen-blue}"
    textColor: "{colors.slip-paper}"
    rounded: "{rounded.sm}"
  card-slip:
    backgroundColor: "{colors.slip-paper}"
    rounded: "{rounded.md}"
    padding: "30px 28px 28px"
---

# Design System: Klinik Medika Biru

## Overview

**Creative North Star: "The Family Health Record" (buku KIA / KMS chart paper)**

The page is not a brochure about a clinic; it is a medical record the visitor completes. Everything is printed on continuous cool chart paper with a faint 5 mm grid, drawn in pen-blue ink like a clinician's handwriting, with mono labels printed like form fields. The page refuses the category's split-hero-plus-equal-card-grid template: sections are record entries threaded by one drawn health curve, and the first thing a visitor touches is the working slot board, not a headline.

Density is moderate — printed-form spaciousness inside sections (clamp 56–88px band padding), compact printed rows inside records (dashed rule separators, tabular data). Depth comes from banded paper layers and hard offset shadows, never soft blur. Motion is scarce and orchestrated: the health curve draws itself once on first sight, the red date stamp lands once on booking submit, chips depress when pressed. No scattered hover theater.

Anti-reference: dark-gradient "Cyclorama Dawn" worlds were explicitly rejected for this product; this is a light, printed, warm-institutional paper world.

**Key Characteristics:**

- Chart-paper ground with faint 5 mm grid as the world's measurement surface (the grid IS content here, not decoration).
- Pen-blue ink for all structure; stamp-red reserved exclusively for live status (Buka Hari Ini, TERJADWAL).
- Three self-hosted fonts: Bricolage Grotesque display, Atkinson Hyperlegible body, IBM Plex Mono labels.
- One monumental type moment per page: the record title is the only huge headline.
- Working mechanism in first viewport: slot chips pre-fill the booking form.

## Colors

A two-temperature palette: cool paper and pen-blue ink, with one red that means only "true right now."

### Primary

- **Pen Blue** (#17356f): structure ink — headings, borders, rules, slot chips, filled buttons, footer ground. The page's dominant voice.
- **Pen Blue Deep** (#122a58): hover/pressed underside of ink fills (button shadow edges).

### Secondary

- **Stamp Red** (#b3372c): live status only — the "Buka Hari Ini · 07.00–21.00" header stamp and the TERJADWAL booking stamp. Nothing else is red.

### Neutral

- **Chart Paper** (#f4f6f2): page ground; tinted panel backgrounds inside records.
- **Slip Paper** (#fbfcf9): cards, slips, header, form focus state — brighter paper for touchable objects.
- **Grid Line** (rgba(27, 58, 143, .055)): the 5 mm measurement grid on the body ground.
- **Ink Body** (#2c3e57): body copy — ink diluted for reading.
- **Faded Pen** (#54617a): muted metadata — quotas, schedules, counts. Contrast-checked ≥ 4.5:1 on paper.
- **Form Rule** (#c3cede): printed separators — dashed and solid hairlines between record rows.

### Named Rules

**The One Red Rule.** Stamp red appears on exactly two objects: the open-today status and the booking confirmation. Its rarity is the meaning — red is a live vital sign, never a decoration.

## Typography

**Display Font:** Bricolage Grotesque (fallback Atkinson Hyperlegible) — variable 400–800, self-hosted woff2.
**Body Font:** Atkinson Hyperlegible 400/70 — designed for legibility, self-hosted.
**Label/Mono Font:** IBM Plex Mono 400/70 — every field label, stamp, count, and chip number.

**Character:** A printed medical form: grotesque display headlines that shout once, hyperlegible body that never strains, and a mono voice that stamps metadata like a typewriter. The mono is the form; the display is the doctor's handwriting on the cover.

### Hierarchy

- **Display** (700, clamp(2.3–3.6rem), 1.08, −.015em): the record title in the first viewport. The only monumental type on the page.
- **Headline** (700, clamp(1.7–2.4rem), 1.08): section record headings ("Layanan kami", "Buat janji temu").
- **Title** (700, 1.15–1.25rem): card and entry titles ("Jam hari ini", service names).
- **Body** (400, 1.02rem, 1.65, ≤ 46ch): lede and service descriptions.
- **Label** (700, .72rem, .1em, uppercase, mono): form fields, stamps, counts, quotas, nav CTA. Smallest functional text on the page never drops below 11px.

### Named Rules

**The One Shout Rule.** Bricolage at display scale is used exactly once (the record title). Section headings may echo the family at headline scale, but nothing else on the page competes in size with the title.

## Layout

Single-column page on a 1120px max-width wrap with 24px side padding. First viewport is an asymmetric record spread: ~58% left column (record header rule, headline, working slot board) / ~42% right column (chart card "Dokter hari ini"). Sections stack as full-width paper bands — `.band` with 2px pen-blue top borders and alternating chart-paper / slip-paper tints, inner padding clamp(56px, 7vw, 88px).

Grids: services as a 2-column record-entry list (52px icon + text, rule-separated rows, not cards); doctors as a 4-column printed roster; stats as a single bordered 4-cell readings strip with hairline dividers; booking as .9/1.1fr split (info list vs. slip). Footer is a 4-column ink band.

Breakpoints: 960px collapses hero/booking to single column, services to 1 column, roster/readings to 2; 640px switches to burger nav, single-column readings fields and footer. Sticky header (68px) with 2px ink bottom rule. Anchor sections carry `scroll-margin-top: 96px`.

## Elevation & Depth

Flat by default; depth is banded paper layering plus one hard structural shadow. No soft blurs anywhere — shadows are offset, unblurred, low-alpha ink, like a sheet of paper lying on another.

### Shadow Vocabulary

- **Sheet offset** (`box-shadow: 6px 6px 0 -2px rgba(23, 53, 111, .12)`): resting state of touchable paper objects (slot board, chart card).
- **Slip offset** (`box-shadow: 8px 8px 0 -2px rgba(23, 53, 111, .12)`): the booking slip only — the heaviest object on the page.
- **Button lip** (`box-shadow: 0 3px 0 0 var(--pen-blue-deep)`): ink buttons and CTAs; hover lifts 1px (lip grows), press depresses 2px (lip vanishes). The chip's press is the same gesture.

### Named Rules

**The Press-Down Rule.** Anything pressable visibly depresses into the paper on :active — translate + shadow removal. Depth states are physical, never color-only.

## Shapes

Square-printed form language: 4px radius on chips, buttons, inputs, and icons; 6px on the larger paper sheets (slot board, chart card, slip, readings strip). All structure borders are 1.5–2px pen-blue strokes; separators are 1px `--form-rule` solid or dashed lines — a dashed rule means "tear-line between record rows," a solid rule means "printed field line." Stamps are rectangular inked borders rotated −1.4° (header) and −8° (booking). The chart card carries a stacked-paper ::after lip beneath it. No circles except doctor glyph avatars (46/64px inked rings) and the pulsing status dot.

## Components

### Buttons

- **Shape:** 4px radius (4px on slip and CTA too).
- **Primary:** pen-blue fill, slip-paper mono label, 3px deep-blue lip; padding 14px (submit) / 10px 20px (nav CTA).
- **Hover / Focus:** lift 1px with lip growing 1px; global focus-visible is a 2px ink outline at 3px offset.
- **Ghost:** none — every action on the page is inked. Text links (service "BOOKING →") are mono, ink, 1.5px underline; hover turns them stamp-red.

### Chips (slot board)

- **Style:** chart-paper fill, 1.5px pen-blue border, 2px ink lip, mono time + `.6875rem` quota line ("kuota 4").
- **State:** unselected as above; hover tints to #e9eefb; pressed/selected inverts to pen-blue fill, slip-paper text, depressed 2px with lip removed. One chip is pressed at a time (aria-pressed radio behavior); pressing copies the time into the booking form's jam select and scrolls to the slip.

### Cards / Containers

- **Corner Style:** 6px (sheet objects), 4px (inline records).
- **Background:** slip-paper on tinted bands, chart-paper panels inside.
- **Shadow Strategy:** sheet/slip offset per Elevation; chart-card gets a stacked-paper ::after lip.
- **Border:** 2px pen-blue on sheets; 1.5px on inner glyphs.
- **Internal Padding:** 20–30px on sheets; 26px vertical on record entries.

### Inputs / Fields

- **Style:** mono label (.72rem, 700, .1em, uppercase, ink) above a chart-paper field with 1.5px ink border, 4px radius, 11px 12px padding.
- **Focus:** background brightens to slip-paper, 3px offset ink shadow — the field "rises off the page."
- **Error / Disabled:** native required validation only (demo form); no custom error state.

### Navigation

Sticky header on slip paper with 2px ink bottom rule: brand mark (inked square + plus glyph), mono brand-sub, three anchor links (.88rem 700, hover gets a 2px form-rule border), inked "BUAT JANJI →" CTA. Mobile ≤640px collapses to a 42px burger with aria-expanded swap (bars ↔ X) and a full-width panel with rule-separated links.

### Stamps

The status stamp (header) is a rotated −1.4° red inked rectangle with a pulsing dot. The booking stamp (TERJADWAL + formatted date) starts at rotate(−8deg) scale(2.4) opacity 0 and lands once on submit via a spring cubic-bezier, on a .72-opacity slip-paper backing so it reads as ink on paper. Both are aria-hidden; the confirmation text is a `role="status"` region.

## Do's and Don'ts

- **Do** keep the 5mm chart-paper grid on the body ground — it is the world's measurement surface and the anti-slop exception to grid backgrounds; don't tint or fade it per section.
- **Do** reserve stamp red for live status only (open today, TERJADWAL). A third red usage breaks the world.
- **Do** keep mono labels ≥ 11px and faded-pen text at ≥ 4.5:1 contrast on paper.
- **Do** keep motion to the two authored events (curve draws once, stamp lands once) plus press states; respect prefers-reduced-motion (already global).
- **Don't** convert record entries back into equal card grids, add kicker eyebrows, or use emoji — icons are hand-drawn inline SVG in inked 4px frames.
- **Don't** add soft/blurred shadows, glassmorphism, or dark gradient sections; depth is banded paper + hard offset only.
- **Don't** introduce a second display font or a fourth font weight family; the trio (Bricolage / Atkinson / Plex Mono) is closed.