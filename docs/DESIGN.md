# DESIGN.md

The letters, decided once. Every later choice must be one of these values.

## Type

| face | job | notes |
| --- | --- | --- |
| Frank Ruhl Libre | display (hero, section headings) | Hebrew serif with real contrast, editorial feel |
| Assistant | UI, body, labels, cards | Quiet humanist sans, matches Frank Ruhl's x-height |

Scale (the only sizes used):

| name | px | line height | tracking | used for |
| --- | --- | --- | --- | --- |
| display | 48/40 (desktop/mobile) | 1.1 | 0 | hero headline |
| h2 | 28 | 1.15 | 0 | section headings |
| h3 | 20 | 1.2 | 0 | card titles, modal headings |
| lead | 18 | 1.5 | 0 | hero subtitle, intro text |
| body | 15 | 1.6 | 0 | card descriptions, prose |
| label | 13 | 1.4 | 0.02em | filter buttons, metadata |
| micro | 11 | 1.4 | 0.02em | badges, timestamps |

Measure: `65ch` for body.

Hebrew build:

| face | job | license | subsets loaded |
| --- | --- | --- | --- |
| Frank Ruhl Libre | display | SIL OFL 1.1 | hebrew + latin |
| Assistant | ui / text | SIL OFL 1.1 | hebrew + latin |

Hebrew corrections applied: display size 40px mobile / 48px desktop (no Latin equivalent), display leading 1.1, label tracking 0.02em (not higher).

## Color

| name | value | job | contrast on its surface |
| --- | --- | --- | --- |
| paper | #FAF8F5 | page background | — |
| surface | #FFFFFF | cards, modals | — |
| surface-warm | #F5F1EC | alternate section bg | — |
| ink | #1A1A1A | primary text | 14.2:1 on paper |
| muted | #5C5C5C | secondary text, labels | 6.8:1 on paper |
| accent | #C65D3B | the one action per view (terracotta) | 4.9:1 large text on paper |
| accent-ink | #9A4A2F | small accent text, button fills | 6.5:1 on paper |
| accent-soft | #F9EBE6 | accent backgrounds behind ink | 12.8:1 ink on it |
| movement | #2D7A4F | תנועה category | 5.3:1 |
| bonding | #D97706 | גיבוש category | 4.6:1 large |
| thinking | #3B6EC2 | חשיבה category | 5.1:1 |
| discussion | #8B5A8B | שיח category | 5.0:1 |
| teamwork | #0D8A8A | צוות category | 5.1:1 |
| creative | #C24B6B | יצירה category | 5.0:1 |

## Space

Scale: 4 8 12 16 24 32 48 64 96. Section padding: 64px desktop / 48px mobile. Group gap: 24px. Field gap: 12px. Card gap: 24px.

## Shape

Radii: 4px controls, 12px cards/surfaces. Hairline: 1px color-mix(in srgb, var(--ink) 12%, transparent). Shadow: 0 4px 24px -8px rgba(26,26,26,0.12).

## Motion

| token | value | used for |
| --- | --- | --- |
| t-feedback | 140ms | press, hover, focus |
| t-state | 220ms | open, close, filter, label swap |
| t-entrance | 400ms | card entrance on filter, layout settle |

Easing: `cubic-bezier(0.2, 0.8, 0.2, 1)` arrive / `cubic-bezier(0.4, 0, 1, 1)` leave.

## Interaction

Press: `scale(0.97)` 140ms. Hover: underline sweep on links, lift 2px on cards. Focus: 2px ring offset 3px in accent. Pending: button label swaps to loading state, keeps width.

## The live element

The methods grid filtering in real-time with staggered card entrance—the core of what the site does, alive.

## Seams

One mechanism per boundary, from seams.md. The still state is what the page shows with motion off.

| boundary | mechanism | still state | motion |
| --- | --- | --- | --- |
| hero → filters | diagonal cut | warm band with 32px angle | scroll-driven angle settle |
| methods grid → CTA banner | stacked sheet | paper layers visible at edges | none (still is the design) |
| CTA banner → footer | hairline rule | 1px rule | none |

## Motion mirroring (RTL)

| element | Latin direction | RTL direction |
| --- | --- | --- |
| arrow slide on links/buttons | +4px | -4px |
| card entrance stagger | left-to-right | right-to-left |
| filter pill highlight sweep | left origin | right origin |
