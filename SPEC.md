# Design handoff spec – Core flow wireframes – v1

**Figma file:** No Figma file — written spec from a bot teammate
**Final page:** Screens: see the HTML design (not Figma)

## Screens

| # | Screen | Language | Frame name | Priority |
|---|---|---|---|---|
| 1 | Address entry | English | 01 Address Entry | must |
| 2 | Delivery notes | English | 02 Delivery Notes | must |
| 3 | Rider order detail | Korean | 03 Rider Order Detail | must |

## English input → Korean display

| Customer enters (English screen) | Field name (Data Guide) | Rider sees (Korean screen) | Notes |
|---|---|---|---|
| Address text (e.g., "10, Donggyo-ro 51-gil, Mapo-gu, Seoul") | address_line | 주소: 10, Donggyo-ro 51-gil, Mapo-gu, Seoul | Same text, left‑aligned, body‑size font |
| Special request (free‑text) | special_request | 특별 요청: [text] | Same text, below address, smaller font |

## States per screen

| Screen | Default | Empty | Error | Other |
|---|---|---|---|---|
| Address entry | Input filled, Next enabled | Input empty, Next disabled | Invalid format message, Next disabled | – |
| Delivery notes | Textarea filled, Confirm enabled | Textarea empty, Confirm enabled (optional) | Too‑long message, Confirm disabled | – |
| Rider order detail | Shows address and request, Complete button | – | – | Loading (spinner / text), Error (message) |

## Specs

- **Spacing:** use the value from the design guide (e.g., 4 / 8 / 12 / 16 / 24)
- **Colors:** use the value from the design guide for text, background, primary, error
- **Type:** use the value from the design guide – primary font family, base size 16 px, weights 400 (regular) and 600 (bold) for headers
- **Components:**
  - Button – states: default, disabled, pressed
  - Input field – states: default, focus, error, disabled
  - Textarea – states: default, focus, error, disabled
  - Loading indicator – simple text placeholder
- **Mobile frame size:** 390 × 844 px

## Assets

- Export logo "Lieferoo" as SVG @2x
- Export button background as PNG if needed (not required for HTML)
- No additional icons are used

## Open decisions

- Maximum length for address field – need confirmation from developer (data limit)
- Maximum length for special request – need confirmation from developer (data limit)
- Priority of screens confirmed as "must" by PM

## Changes since the last version

- Added a connected flow visualised by placing screens side‑by‑side in the HTML cover page.
- Included main UI elements on each screen (logo, header, inputs, buttons, error messages, loading state).
- Listed remaining open questions about data limits and priority.