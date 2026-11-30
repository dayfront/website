# dayfront-site

The one-page marketing site for **Dayfront** at https://dayfront.si (apex and www). It explains
Dayfront to small dental practices (1–3 chairs, owner-dentist, little or no front-desk staff) and
asks them to join the pilot by email.

**Status: draft for the owner's review.** Nothing here is published, pushed or deployed.

## Files

| File | What it is |
|---|---|
| `index.html` | The page: copy, an inline SVG icon sprite, and the hero illustration drawn in HTML/CSS (not a screenshot). |
| `styles.css` | All styling. Graphite pro tokens (light by default, dark under `prefers-color-scheme: dark`). |
| `fonts/` | Geist 400/500/600/700, latin subset, woff2, copied from `@fontsource/geist` 5.3.0, with its SIL Open Font License (`fonts/LICENSE`). |
| `favicon.svg` | The Dayfront mark (teal in light, mint in dark). |

The page has no JavaScript, makes no third-party requests (no CDNs, web fonts, analytics or
embeds), and has no inline `style` attributes, so it runs under a strict Content-Security-Policy.
The whole folder is about 140 KB.

## Preview

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8080   # then open http://localhost:8080
```

## The contact address (PILOT_EMAIL)

`pilot@dayfront.si` is a **placeholder** until the owner gives the real address. On the page it
is used in five places:

- three "Join the pilot" buttons (header, hero, final call to action), each a `mailto:` with a
  prefilled subject ("Dayfront pilot") and body (practice name, city and state, chairs, who works
  the front desk, what we need most);
- the "Or write to …" line under the last button (link and visible text);
- the footer (link and visible text).

With the `PILOT_EMAIL` note at the top of `index.html`, the string occurs 9 times. To swap it,
replace every occurrence (macOS `sed` shown):

```sh
sed -i '' 's/pilot@dayfront\.si/real-address@example.com/g' index.html
grep -o 'real-address@example.com' index.html | wc -l   # expect 9
grep -c 'pilot@dayfront' index.html                     # expect 0
```

Make sure the mailbox exists before the page goes live.

## Rules the copy follows

The copy was written from the PRD (`docs/PRD.md` in the Dayfront monorepo) and must stay inside
these lines when it is edited:

- Dayfront is **in a pilot**. No compliance claims or badges, no "we sign a BAA", no prices or
  trials, no self-serve sign-up, and no link to or mention of the app (app.dayfront.si is a test
  system with fictional data only).
- Nothing outside Phase 1: one location per practice, no AI phone agent, no insurance claims or
  eligibility, no clinical charting, no patient-facing pages, no phone app.
- No competitor names or other companies' marks, no testimonials, logos or result statistics.
- Every person in the copy and the illustration is invented. Phone numbers in any future visual
  use 555-0100 to 555-0199 and emails use example.com.

## Design and accessibility

- Colors, elevation and type come from Dayfront's Graphite pro design system (the
  `docs/design/theme-map.json` tokens), so the page matches the product.
- Responsive from 360 px to wide screens with no horizontal scroll. The hero illustration shows
  the chat panel over the Today board from 896 px up and stacks below that.
- WCAG 2.2 AA: one `h1`, landmarks, a skip link, visible focus rings, text contrast of at least
  4.5:1 in both themes, a text alternative on the illustration, and keyboard-operable FAQ
  (`<details>`). Animations run only when the visitor has not asked for reduced motion.
- Checked locally with Chromium (Playwright) and axe-core 4.13: no violations in either theme.
  Not yet checked in Safari or Firefox.

## Publishing (not done; the owner deploys)

The page is static, so any static file server works. The likely home is the Dayfront platform
host behind its shared Caddy: the PRD's rule V-R3 allows the marketing site on the Hetzner hosts
because it holds no patient data. Steps when the owner decides to publish:

1. Swap the contact address (above) and decide whether to add an Open Graph image
   (`og:image`, a 1200×630 PNG), which the page does not have yet.
2. Point DNS for `dayfront.si` and `www.dayfront.si` at the host at the registrar (check what
   records exist today).
3. Copy `index.html`, `styles.css`, `favicon.svg` and `fonts/` to the host, for example
   `/srv/dayfront-site/`.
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
