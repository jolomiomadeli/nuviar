# Nuviar design system — Batch 1

This is the starting point for the public marketing site and the later Nuviar product pages. It follows the available portion of the brief and the reference's calm, spacious, softly rounded visual language. The supplied brief attachment ends part-way through its typography section, so its later detailed requirements were not available.

## Foundations

All reusable visual values live as CSS custom properties in the `:root` of `index.html`. Product pages should reuse these names and refine them in one place rather than introducing one-off colours.

| Token | Value | Use |
|---|---|---|
| `--color-primary` | `#087F8C` | Accent and interactive detail |
| `--color-primary-deep` | `#075B66` | Primary action and high-emphasis teal |
| `--color-primary-hover` | `#066D78` | Hover state |
| `--color-bg` | `#FAFCFD` | Main page canvas |
| `--color-surface` | `#FFFFFF` | Cards and raised surfaces |
| `--color-bg-subtle` | `#F0F7F8` | Alternating section background |
| `--color-text` | `#172B35` | Main text |
| `--color-text-secondary` | `#526873` | Supporting text |
| `--color-border` | `#DCE7EA` | Dividers and card outlines |
| `--color-success` | `#176B4D` | Positive status, paired with text/icon |
| `--color-error` | `#A33030` | Error status, paired with text/icon |
| `--color-focus` | `#A54B08` | High-visibility keyboard focus ring |

## Type

Use DM Sans with the system sans-serif fallback stack in `--font-sans`. The remote font is optional; layout and copy remain usable if it fails. Headings use a compact line-height and negative tracking. The hero heading uses a responsive 2.5–4.5rem scale at regular weight. Body copy uses a comfortable 1.6 line-height.

## Shape, spacing and elevation

- Use 12px, 20px and 32px corner radii for small controls, cards and feature panels.
- Use a restrained soft shadow only for floating UI elements; prefer borders and tonal surfaces elsewhere.
- Section spacing scales with viewport size through `--space-section`.
- Keep the central content width at 1160px and maintain 18–24px gutters on narrow screens.
- Alternate the page canvas and pale teal surface to create rhythm without making every section a white card.

## Components

- **Primary action:** deep teal pill with white text and a small white arrow disc.
- **Secondary action:** outlined or lightly filled pill with dark text.
- **Eyebrow:** uppercase, tracked label with a small teal marker. It supplements rather than replaces a proper heading.
- **Card:** white surface, subtle border, 20px radius, clear heading and supporting text.
- **Workflow step:** numbered step with a short title and explanatory line; current illustration state uses dark teal and text contrast.
- **Focus state:** visible 3px contrasting ring with 4px offset. Keep it on every interactive control.

## Accessibility and responsive behaviour

The page uses semantic landmarks, a skip link, labelled navigation, descriptive heading order, visible focus, reduced-motion preferences, and responsive layouts. Status is expressed with text as well as colour. At narrower widths, the navigation simplifies and grids become single-column layouts. Future forms must have persistent labels, clear error text, and never depend on colour alone.

## Product language guardrails

Describe Nuviar as a platform being shaped to support remote monitoring coordination. Avoid claims of clinical results, adoption, certification, regulatory status, partnerships or production readiness. Organisation registration does not imply access to patient records. Nurses and patients join through an authorised organisation. Platform administration is separate. Do not imply device supply or integrations without verified capability.

## Contact configuration

The marketing CTA uses the explicit `CONTACT_EMAIL` placeholder because no contact details were supplied. Before launch, replace it with an approved contact destination. `CONTACT_PHONE` and `COMPANY_ADDRESS` are likewise reserved configuration placeholders and must not be presented as real details until supplied.
