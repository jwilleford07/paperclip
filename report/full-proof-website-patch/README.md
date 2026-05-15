# Full Proof Website Patch

This is a deployable static-site patch package for `fullproofbartending.com`.

The live site source was not available in this workspace, so this folder contains source-ready assets that can be copied into the Netlify/static site project:

- `booking-section.html`: drop-in booking section with Netlify form, email/text fallback, and direct booking CTA.
- `success.html`: post-submit success page.
- `booking-flow-copy.md`: revised page flow and CTA copy.
- `implementation-checklist.md`: deployment and verification steps.

## Required Environment Decisions

Before publishing:

1. Replace `PASTE_STRIPE_OR_SQUARE_DEPOSIT_LINK_HERE` with the real deposit/payment link.
2. Confirm the form notification email in Netlify.
3. Confirm Netlify Forms is enabled for the deployed site.
4. Decide whether `success.html` should live at `/success/` or `/success.html`.

## Recommended Form Name

Use `full-proof-event-inquiry` instead of generic `contact`, so Netlify submissions are easy to identify.
