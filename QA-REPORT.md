# Machi Days Japan QA report

Checked on 30/08/2026 against the local build at `http://127.0.0.1:8799/`.

## Passed

- All ten proposed pages, `robots.txt` and `sitemap.xml` returned HTTP 200.
- Home page rendered at 320, 390, 768, 1280 and 1440 px viewport widths.
- No horizontal overflow remained at 320, 390, 768 or 1440 px after the narrow-heading and closed-menu fixes.
- Hero image loaded at its intrinsic 1672 × 941 px size.
- All five WebP brand images loaded after normal page traversal.
- Mobile menu opened and updated `aria-expanded` correctly.
- Availability controls opened the explicit no-booking dialog.
- Nara tour page loaded its image, title and all eight required-detail panels without mobile overflow.
- Contact form browser validation worked and the successful local state explicitly stated that no message was sent or stored.
- Home page contains one hero, one difference section, one tour section, one wayfinding section, one guide section, one final call and one footer.
- Reveal motion has a `prefers-reduced-motion` fallback.
- Sitemap XML parsed successfully.
- The browser console showed no application error during the checked interactions.

## Intentional launch blockers

- `.example` canonical and Open Graph URLs are placeholders.
- `robots.txt` disallows all crawling.
- No external booking URLs are connected.
- No form provider, email recipient, spam protection or data retention is connected.
- No analytics, cookie tooling or non-essential third-party scripts are present.
- Guide identity and portrait remain placeholders.
- Legal, operator, policy, accessibility, dietary, route, meeting and emergency facts remain verification checklists.
- Generated branding images are clearly recorded as synthetic demo assets.

## Note on the full-page QA capture

The in-app browser’s stitched full-page capture visually repeated some sections while assembling the image. DOM counts, section offsets and normal viewport screenshots confirmed that each section exists once in the page. This was a capture artefact, not a site duplication.
