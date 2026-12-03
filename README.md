# Shopify Custom Sections

Reusable Shopify Online Store 2.0 demo sections for responsive storefronts. These independent, AI-assisted samples were prepared for a developer portfolio; they do not contain client source code.

## Sections

| File | Features |
| --- | --- |
| `bw-hero-banner.liquid` | Desktop/mobile images, editable text, CTA and colors |
| `bw-collection-grid.liquid` | Collection picker blocks, image overrides and responsive columns |
| `bw-sale-countdown.liquid` | Timezone-aware end date, live timer and expiry message |
| `bw-testimonials.liquid` | Review blocks and editable star ratings; no invented customer reviews |
| `bw-announcement-bar.liquid` | Editable promotional message, colors and optional link |

## Installation

1. Duplicate your Shopify theme before making changes.
2. In Shopify admin, open Online Store > Themes > Edit code on the duplicate theme.
3. Under Sections, create each `.liquid` file using its exact filename and paste the corresponding source.
4. Save, open Customize, choose a compatible template and select Add section. For the announcement bar, use the header group if the theme supports adding sections there.
5. Configure content and test desktop, mobile, links and accessibility before publishing.

For the countdown, enter a future ISO 8601 date including a timezone, e.g. `2027-01-01T23:59:00+05:00`. The timer is visual only and does not control Shopify discounts or prices. Use genuine reviews with permission.

## Validation and limitations

Section schema JSON has been parsed and the countdown JavaScript has been syntax checked. Shopify Liquid rendering, theme editor integration and live storefront behavior have not been tested. Theme styles and supported section locations vary. Review and test the code before production use.

## License

MIT. See LICENSE.
