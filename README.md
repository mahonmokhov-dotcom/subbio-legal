# Subbio landing + legal pages

Static site for the App Store / Adapty: a marketing landing plus the
**Privacy Policy** and **Terms of Use** Apple requires for auto-renewable
subscriptions.

## Files
- `index.html` — marketing landing
- `privacy.html` — Privacy Policy
- `terms.html` — Terms of Use (EULA) with the auto-renewal disclosure
- `style.css` — shared styles (brand green)

## How to host (pick one)
- **GitHub Pages** — push this `landing/` folder to a repo, enable Pages on the
  branch/folder. URLs become `https://<user>.github.io/<repo>/privacy.html` etc.
- **Netlify / Vercel / Cloudflare Pages** — drag-and-drop the folder, done.
- **Adapty** — you can host the paywall in Adapty, but the legal URLs still need
  a public host (any of the above). Paste the resulting URLs into the Adapty
  paywall config and into App Store Connect.

## Where Apple wants the links
1. **App Store Connect → App Information → Privacy Policy URL** → `privacy.html`
2. **App Store Connect → App Information → License Agreement** → use Apple's
   standard EULA or link `terms.html`
3. **In the app's paywall** (Subbio Pro screen) the "Terms of Use" and
   "Privacy Policy" footer links must open these same URLs. They are currently
   no-ops in `HelpPaywallView` / `OnboardingPaywallView` — wire them to these
   URLs before submitting.

## Before you publish — fill in / confirm
- [ ] **Legal entity / publisher name** — currently "Subbio". If you ship under
      a company or sole-proprietor name, replace it in the footers and §1.
- [ ] **Effective date** — set to your submission date (currently 24 June 2026).
- [ ] **Support email** — currently `mahonmokhov@gmail.com`. Use a stable
      address you'll monitor.
- [ ] **Prices & trials** — Annual $19.99/yr (7-day trial), Weekly $2.99/wk
      (3-day trial), token packs $0.99/$1.99/$4.99. These MUST match what you
      configure in App Store Connect / Adapty. Update the text if they change.
- [ ] **Adapty** is referenced as the subscription provider — keep or replace if
      you switch providers.
