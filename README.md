# dayfront-site

The one-page marketing site for **Dayfront** at https://dayfront.si (apex and www). It explains
Dayfront to small dental practices (1–3 chairs, owner-dentist, little or no front-desk staff) and
asks them to join the pilot by email.

**Status: published** at https://dayfront.si through GitHub Pages (the `CNAME` file names the domain), on the owner's go-ahead of 2026-11-30.

## Files

| File | What it is |
|---|---|
| `index.html` | The page: copy, an inline SVG icon sprite, and the hero illustration drawn in HTML/CSS (not a screenshot). |
| `styles.css` | All styling. Graphite pro tokens (light by default, dark under `prefers-color-scheme: dark`). |
| `fonts/` | Geist 400/500/600/700, latin subset, woff2, copied from `@fontsource/geist` 5.3.0, with its SIL Open Font License (`fonts/LICENSE`). Geist Mono, variable weight, latin subset, woff2, copied from `@fontsource-variable/geist-mono` 5.3.0, with its SIL Open Font License (`fonts/LICENSE-geist-mono`); it sets the small labels (section eyebrows, step numbers, times and the illustration's source tags). The page uses Geist 400 to 600; browsers fetch only the weights a page uses, so the 700 file is never downloaded. |
| `favicon.svg` | The Dayfront mark (teal in light, mint in dark). |
| `apple-touch-icon.png` | The mark as a 180×180 PNG for Safari and the iOS home screen, which do not use the SVG. |

The page has no JavaScript, makes no third-party requests (no CDNs, web fonts, analytics or
embeds), and has no inline `style` attributes, so it runs under a strict Content-Security-Policy.
The whole folder is about 200 KB; a visitor downloads about 165 KB before compression (the page,
the stylesheet and four font files).

## Preview

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8080   # then open http://localhost:8080
```

## The contact address (PILOT_EMAIL)

`pilot@dayfront.si` is a **placeholder** until the owner gives the real address. On the page it
is used in six places:

- four "Join the pilot" buttons (header, hero, the pilot section, final call to action), each a
  `mailto:` with a prefilled subject ("Dayfront pilot") and body (practice name, city and state,
  chairs, who works the front desk, what we need most);
- the "Or write to …" line under the last button (link and visible text);
- the footer (link and visible text).

With the `PILOT_EMAIL` note at the top of `index.html`, the string occurs 10 times. To swap it,
replace every occurrence (macOS `sed` shown):

```sh
sed -i '' 's/pilot@dayfront\.si/real-address@example.com/g' index.html
grep -o 'real-address@example.com' index.html | wc -l   # expect 10
grep -c 'pilot@dayfront' index.html                     # expect 0
```

Make sure the mailbox exists before the page goes live.

## Rules the copy follows

The copy was written from the PRD (`docs/PRD.md` in the Dayfront monorepo) and must stay inside
these lines when it is edited:

- Dayfront is **in a pilot**. No compliance claims or badges, no "we sign a BAA", no prices or
  trials, and no self-serve sign-up. The app (app.dayfront.si, a test system with fictional data
  only) appears once: the header's "Sign in" link to https://app.dayfront.si/sign-in, which the
  owner asked for on 2026-12-04 so people in the pilot can get from the page to the app. The
  copy says nothing else about it.
- Nothing outside Phase 1: one location per practice, no AI phone agent, no insurance claims or
  eligibility, no clinical charting, no patient-facing pages, no phone app. No roadmap wording
  either: the FAQ asks "What doesn't Dayfront do?", not "… yet?", because later phases are only
  proposed.
- Chat and voice are described as Dayfront is designed. The pilot section says plainly that
  boards and forms come first, that chat and voice join the pilot as they are ready, and that
  with real patients they switch on later (PRD D-13 as amended by D-22, FR-CHT-079).
- Intake is not "entered once": new patients still need a basic chart in the clinical charting
  software, and allergies and alerts are recorded there too (FR-INT-017, D-09). The FAQ says so.
- "Every change has a name" includes automatic updates, which name the rule that made them,
  such as a patient's "C" reply (PP-04).
- Illustrations follow the product's rules: dates the AI worked out are marked "inferred",
  values from practice settings "computed", and the example booking is for tomorrow, never a
  time that has already passed.
- No competitor names or other companies' marks, no testimonials, logos or result statistics.
- Every person in the copy and the illustration is invented. Phone numbers in any future visual
  use 555-0100 to 555-0199 and emails use example.com.

## Design and accessibility

- Colors, elevation and type come from Dayfront's Graphite pro design system (the
  `docs/design/theme-map.json` tokens), so the page matches the product. The page adds its own
  layer on top: a mint and sky "daybreak" haze with faint rings centred on the hero pill (the
  `--ring-y` property follows the header and the hero's padding), sections drawn as rounded slabs
  (tinted for How it works and The pilot, graphite for Why Dayfront and the last call to action)
  whose content lines up with the plain sections and which run edge to edge on phones, bento
  grids for the boards and the Why tiles (on phones the boards are one card with dividers), and
  Geist Mono section labels shaped like the product's heard / inferred / computed source tags.
- Responsive from 360 px to wide screens with no horizontal scroll. The hero illustration shows
  the chat panel over the Today board from 896 px up and stacks below that.
- The header is a floating glass bar, sticky at every width. It ends with "Sign in", a quiet
  outlined button, beside "Join the pilot"; below 480 px Sign in drops its outline to fit, below
  384 px the name shows without the mark, and below 352 px the mark shows without the name (the
  name stays for screen readers). From 960 px the bar also holds the five links; below that the
  links sit in a strip just under it that scrolls away. That strip is a second
  `<nav aria-label="Main">`; CSS displays exactly one of the two at any width, so assistive
  technology only ever finds one. The strip keeps all five links in one row; below 544 px the row
  scrolls sideways and fades at its right edge, and a focused link is scrolled fully into view. A
  page-coloured band covers the 10 px above the floating bar so nothing scrolls into view
  through it.
- WCAG 2.2 AA: one `h1`, landmarks, a skip link, visible focus rings, text contrast of at least
  4.5:1 in both themes, a text alternative on the illustration, and keyboard-operable FAQ
  (`<details>`). Lists styled without bullets carry `role="list"` so VoiceOver still announces
  them. Animations run only when the visitor has not asked for reduced motion, and the status
  dots pulse twice and stop (nothing moves on its own for more than 5 seconds). Where the browser
  supports scroll-driven animations (Chromium, Safari 26), the product illustration settles from
  a slight backward tilt (6°) to flat as it scrolls into view, blocks rise 16 px into place, and
  the band above the header fades in over the first 60 px of scroll; all of it follows the
  visitor's scrolling, so nothing moves by itself. Other browsers, and anyone who asks for
  reduced motion, get the same page with everything static and flat.
- Checked locally with Chromium (Playwright) and axe-core 4.13: no violations in either theme,
  at 1440, 768 and 390 px, and no horizontal scroll from 320 to 1920 px. axe cannot measure text
  over gradients, glass or shadows, so those were measured on the rendered pixels behind each
  line: button text at least 4.9:1, the timeline numbers at least 4.5:1, body text on the hero
  haze at least 7:1, the illustration's caption at least 5.9:1, and the large h1 gradient at
  least 3.8:1. Not yet checked in Safari or Firefox (see the checklist below).
- Review screenshots: the hero fades in over about a second, and blocks below the first screen
  stay transparent until they are scrolled into view, so full-page captures must emulate reduced
  motion (Playwright: `page.emulateMedia({ reducedMotion: 'reduce' })`).

## Publishing (not done; the owner deploys)

The page is static, so any static file server works. The likely home is the Dayfront platform
host behind its shared Caddy: the PRD's rule V-R3 allows the marketing site on the Hetzner hosts
because it holds no patient data. Steps when the owner decides to publish:

1. Check the page before it goes out:
   - Swap the contact address (above) and make sure the mailbox exists.
   - "Now piloting with invited practices" (hero pill, footer, descriptions) must be true on
     the day the page goes live. If no practice is in the pilot yet, use "Opening a pilot for
     invited practices" until the first one is.
   - Decide whether to add a share image: `<meta property="og:image"
     content="https://dayfront.si/og.png">` (a 1200×630 PNG) with
     `<meta name="twitter:card" content="summary_large_image">`. Without it, shared links show
     text only.
   - Open the page in Safari 16+ and Firefox, light and dark. Look at the FAQ chevrons, the
     blurred sticky header, the hero rings, the phone link strip's edge fade and the product
     tilt (Safari 26). The FAQ question
     sits in an inner `.faq-q` span so older Safari, which ignores flex on `<summary>`, still
     lines up the chevron.
2. Point DNS for `dayfront.si` and `www.dayfront.si` at the host at the registrar (check what
   records exist today).
3. Copy `index.html`, `styles.css`, `favicon.svg`, `apple-touch-icon.png` and `fonts/` to the
   host, for example `/srv/dayfront-site/`.
4. Add a site block. A sketch for Caddy:

   ```caddy
   dayfront.si {
   	root * /srv/dayfront-site
   	file_server
   	encode zstd gzip
   	header {
   		Content-Security-Policy "default-src 'none'; style-src 'self'; font-src 'self'; img-src 'self'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'"
   		Referrer-Policy "no-referrer"
   		X-Content-Type-Options "nosniff"
   		Permissions-Policy "camera=(), microphone=(), geolocation=()"
   		Strict-Transport-Security "max-age=31536000"
   	}
   }

   www.dayfront.si {
   	redir https://dayfront.si{uri} permanent
   }
   ```

   On the shared platform Caddyfile this goes through the same managed-block process as the
   app's block, and the new hosts join the list of hosts that are checked after each reload.
5. Open the live page in light and dark mode, on a phone and a desktop, and send a test email
   from each "Join the pilot" button.
