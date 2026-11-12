# Project Additions - November 2026

Verified against the public websites on 2026-11-12. All seven cards are appended
to the root `portfolio.html`, served at `/portfolio`. Existing home-page featured
projects are unchanged. The portfolio now contains 51 project cards.

## Screenshots and Technology Evidence

Screenshots are real Chromium captures, saved as 1200 x 750 WebP images in
`assets/images/Project Images/`. The PhotoBlocs `.com` screenshot is cropped to
the public welcome screen so the onboarding interface is readable at card size.
No messages, enquiries, orders, or payments were submitted for capture.

| Project | Public URL | Verified technology | Screenshot |
| --- | --- | --- | --- |
| Intikhab Fabrics | https://intikhabfabrics.com/ | Shopify response header, Shopify runtime, `/cdn/shop/` theme scripts and styles | `intikhabfabrics.webp` |
| PhotoBlocs Canada Chat | https://chat.photoblocs.ca/chat | Next.js/React chunks, Next.js response headers, Supabase authentication and REST requests | `photoblocs-chat-ca.webp` |
| PhotoBlocs Chat | https://chat.photoblocs.com/chat | Next.js/React chunks, Next.js response headers, Supabase authentication and REST requests | `photoblocs-chat-com.webp` |
| WeAdSocial | https://weadsocial.com/ | WordPress, Elementor and WooCommerce generator tags; Elementor runtime and WordPress theme/plugin assets | `weadsocial.webp` |
| Best E Villas | https://bestevillas.com/ | HTML pages, direct `styles.css` and `script.js`, property listings and external booking links | `bestevillas.webp` |
| Church With Ease | https://www.churchwithease.com/ | Next.js/React chunks and response headers | `churchwithease.webp` |
| InsureHire GCC | https://insurehire.ae/ | Next.js/React chunks and Next.js response headers | `insurehire.webp` |

## Scope and Accuracy

- PhotoBlocs Canada and `.com` use distinct domains, branding, and public entry
  screens, so each has its own card and screenshot.
- Church With Ease explicitly describes itself as an interactive pilot with
  payments not live. The portfolio describes its preview and demo accordingly.
- Public technology signatures do not establish the full server-side stack or
  exact development workflow. No unverified framework versions, backend languages,
  payment integrations, or AI tools are claimed in project descriptions.
- The selected-project JSON-LD list includes the seven additions and correctly
  declares 13 items. The full grid contains 51 cards.
- Only the portfolio URL's sitemap modification date was updated.

## Verification

- Browser plugin not available; used the existing cached Playwright/Chromium
  installation without adding dependencies to the portfolio.
- Browser captures use clean contexts. DNS failures for WeAdSocial and Church
  With Ease were resolved using their public DNS addresses for the capture run.
- Passed: all seven images decode, contain nonblank screenshots, and load in the
  rendered cards; each correct external URL and category appears once at the end.
- Passed: Web Apps, E-commerce, Services, Business, and All filters show the
  expected projects; the full grid contains 51 cards.
- Passed: no viewport or card-text overflow at 320, 390, 768, and 1440 pixels;
  desktop and mobile screenshots reviewed; mobile menu opens and closes.
- Passed: no JavaScript page errors; the home page retains six featured projects.
- Passed: JSON-LD parses with matching selected-list count, sitemap XML parses,
  and `git diff --check` reports no whitespace errors.
