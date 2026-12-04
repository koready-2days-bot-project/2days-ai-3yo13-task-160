# Design handoff spec · Core flow wireframes · v1

> For developers – written spec from a bot teammate.

**Figma file:** Screens: see the HTML design (not Figma)
**Final page:** N/A – HTML pages are final

## Screens

| # | Screen | Language | Frame name | Priority |
|---|--------|----------|------------|----------|
| 1 | User Address Entry | English | Address Entry / Default (etc.) | must have |
| 2 | User Special Request | English | Special Request / Default (etc.) | must have |
| 3 | Rider Order Detail | Korean | Rider Detail / Default (etc.) | must have |

## English input → Korean display

| Customer enters (English screen) | Field name (Data Guide) | Rider sees (Korean screen) | Notes |
|---|---|---|---|
| Address text (max 100 chars) | address_en | 주소: (exact English text) | placed under "외국인 고객 정보" box, regular weight |
| Special request (optional, max 100 chars) | request_en | 특별 요청: (exact English text) | same box, smaller font |

## States per screen

| Screen | Default | Empty | Error | Other (loading, no results) |
|---|---|---|---|---|
| User Address Entry | Input field with placeholder and sample text | Input empty, placeholder shown | Red border, error message "Address too long" | – |
| User Special Request | Textarea with placeholder and sample note | Empty textarea, placeholder shown | Red border, error message "Request too long" | – |
| Rider Order Detail | Box showing address and request in English, Korean labels | – | Red border with message "Failed to load order details." | Loading spinner with text "Loading order details…" |

## Specs

- **Spacing:** use the scale from the design guide (4 / 8 / 12 / 16 / 24)
- **Colors:** text — use the value from the design guide; background — use the value from the design guide; primary — use the value from the design guide; error — use the value from the design guide
- **Type:** font — use the value from the design guide; base size 16 px; weights regular and bold as per design guide
- **Components:** button (primary), input (default, error), textarea (default, error), box (info), loading indicator
- **Mobile frame size:** 390 × 844 px

## Assets

- Export icons as SVG, images as PNG @2x if any (none required for this flow)

## Open decisions

- None – all decisions made.

## Changes since the last version

- Initial handoff for core flow wireframes.
