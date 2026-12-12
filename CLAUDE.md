# This site

CMO Kit's marketing site at cmokit.ai: a static Astro site on GitHub Pages, with no Worker of its
own. `www.cmokit.ai` redirects to `cmokit.ai` through GitHub Pages.

The home page holds the waitlist form. Every page is styled from CMO Kit's design system:
`DESIGN.md` describes it, `src/styles/tokens.css` holds its tokens and `src/styles/site.css` its
components. Fonts are self-hosted through Fontsource, so the only third party a visit reaches is
Meta, through its Pixel, as the privacy policy says; don't link Google Fonts or any other host.

## The waitlist

- The form and its script come from CMO Kit's account page at app.cmokit.ai, under Waitlist. It
  posts to `https://app.cmokit.ai/join/<brand>`, which keeps the list in the hosted backend
  (ADR-0043 in cmokit/cmokit) and answers with the person's referral link: the page they joined on,
  with its query parameters and their code in `ref`.
- The hosted waitlist takes joins only from pages on the sites listed on the account page, which is
  `https://cmokit.ai`. A page served from another address, including `www` or a local server, is
  refused.
- The form is a funnel: join with an email, then the person's place and referral link, then a code
  to comment on CMO Kit's Reels, which stays hidden until the hosted waitlist offers it. Keep the
  field names (`email`, and `website`, a field only bots fill in), every `data-cmokit-*` attribute
  and the script's logic as the account page gives them. Style it freely. The script fires `cmokit:joined` for any hook.
- The script also counts the page as a visit, once a browser session (`sessionStorage`), posting
  `visit` and the page to the same address with no cookie or identity. The hosted waitlist keeps only
  daily counts per page and `utm_` tags, so its funnel shows visits and joins per source.
- The form sends the page's address, and the hosted waitlist keeps its `utm_` tags with each signup,
  so links in posts can carry them.
- Joining sends nothing. Activation happens on the account page, and the hosted waitlist sends no
  email yet, so the page must not promise one.

## The Meta Pixel

- `src/layouts/Page.astro` loads Meta's Pixel on every page, with a `PageView`, and sends a `Lead`
  when the form fires `cmokit:joined`, so only on a join that succeeded. It measures the boosted
  Reels and builds website audiences for retargeting.
- It loads only when `metaPixelId` in `src/config.ts` holds the Pixel's ID from Meta Events Manager.
  The ID is public, not a secret.
- It never loads for a browser that sends Global Privacy Control (`navigator.globalPrivacyControl`),
  as the privacy policy says.
- The privacy policy says the Pixel sends Meta no email address, so keep automatic advanced matching
  off in Events Manager, or change the policy and its date.

## The beta terms

- `src/pages/beta-terms.astro` is the closed beta terms at `https://cmokit.ai/beta-terms/`, which a
  person accepts at their first sign-in after activation. The hosted app reads the version from
  the page's "Version" line, so that line must stay.
- Any change to the terms' text is a new version: change `version` and merge. Within five minutes
  everyone is asked to accept again, with no change in the app.
  The waitlist page links to the terms.

## The privacy policy

- `src/pages/privacy.astro` is the privacy policy at `https://cmokit.ai/privacy/`, linked from the
  waitlist page, the beta terms and every page's footer. It covers the site, the waitlist and the
  hosted app (app, auth and mcp at cmokit.ai, built from cmokit/cmokit), and says only what they
  actually collect, keep and share: change it, and its date, when any of them collects something new
  or adds a service that handles people's data, such as analytics.
- `src/pages/data-deletion.astro` at `https://cmokit.ai/data-deletion/` is the data deletion
  instructions page, the URL in Meta's app settings, linked from the privacy policy. It says only what
  the app's account delete and a request by email do: change it, and its date, when they change.
- Both name only the ways to sign in that are turned on in production: change them when one is
  turned on or off.

## Deployment

A push to `main` builds the site and deploys it to GitHub Pages. A pull request builds it only.
