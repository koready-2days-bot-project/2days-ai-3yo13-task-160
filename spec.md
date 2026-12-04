# Design handoff spec · Core flow wireframes · v2

**Figma file:** Screens: see the HTML design (not Figma)
**Final page:** `index.html`

## Screens

| # | Screen | Language | Frame name | Priority |
|---|--------|----------|------------|----------|
| 1 | User Address Entry | English | Address Entry / Default (and states) | must have |
| 2 | User Special Request | English | Special Request / Default (and states) | must have |
| 3 | Rider Order Detail | Korean | Rider Detail / Default (and states) | must have |

## English input → Korean display

| Customer enters (English screen) | Field name (Data Guide) | Rider sees (Korean screen) | Notes |
|----------------------------------|------------------------|---------------------------|-------|
| Address text (max 100 chars) | `address_en` | Shown in "주소" field of rider box | Same font size, bold label, normal value |
| Special request (max 100 chars, optional) | `request_en` | Shown in "특별 요청" field of rider box | Same styling as address |

## States per screen

| Screen | Default | Empty | Error | Other |
|-------|---------|-------|-------|-------|
| User Address Entry | Input empty, Next disabled | Same as default (no text) | Red border, error message, Next disabled | – |
| User Special Request | Textarea empty, Confirm enabled | Same as default | Red border, error message if >100 chars | – |
| Rider Order Detail | Box shows both fields, Confirm button enabled | – | – | Loading spinner when data is fetching |

## Specs

- **Spacing:** use the scale from the design guide (4 / 8 / 12 / 16 / 24 px)
- **Colors:** primary — use the value from the design guide; error — use the value from the design guide; background #FFFFFF; text #111111
- **Type:** base font size 16 px, small 14 px, large 18 px; weights regular 400, medium 500, bold 700
- **Components:**
  - Button (primary, disabled)
  - Text input (default, error)
  - Textarea (default, error)
  - Rider info box (title, label, value)
  - Spinner (loading)
- Mobile frame size: 390 × 844 px

## Assets

- Export icons as SVG (none used currently)
- Export spinner as SVG if needed

## Open decisions

- Confirm exact API field names for rider side (`address_en`, `request_en`) – PM to decide by Dec 3.
- Confirm priority order of screens with PM – must‑have confirmed by Dec 3.

## Changes since the last version

- Added a connected flow diagram by ordering the three screens sequentially in the cover page.
- Placed all main UI elements (inputs, buttons, rider box) on each screen.
- Added a section listing remaining open questions.
