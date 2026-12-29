# axeum-verify

Public receipt-verification surface — <https://verify.axeumai.com>. Technology
pillar (Pillar 3), an inner repo of `axeumOS`. Two static pages in `public/`
(`index.html`, `seal.html`) plus `qr.min.js`; Vercel rewrites in `vercel.json`.
Push to `master` deploys.

Governance header is the same as every Axeum repo: technical choices are the
agent's; money, third parties, brand/positioning wording and legal exposure are the
CEO's (GOV-036).

**Access note (CEO, 2026-12-01):** brand/design updates and corrections to this
repo may be made directly from the marketing-agent seat (`axeumai.com`) without a
HOP. Anything touching the verification logic or the API contract still belongs to
the Technology lane.

## Correctness constraints (not styling)

- Never hardcode a check count; read it from the API. `null` = not run, never a pass.
- QR sizing is a scannability constraint: bitmap 296px shown at 74px content (2px
  per module); the padding behind the canvas is the QR's light colour.
- Seals carry no state colour: glyph + label only. Receipt-state colours appear only
  on Oxide.

## Brand (COM-007 v4.0.0, applied 2026-12-28)

Porcelain leads, Obsidian is the dark field; Inter and JetBrains Mono, Cormorant only for
wordmark/seal monogram; primary button is polished copper with Ink text, second is brushed platinum; lockup is artwork
from `public/branding/` (`_screen` files carry the specular line). Wording: "Receipt of
Record", never "Execution Receipt" (CEO 2026-12-01; EXECUTION RECEIPTS is a pending
trademark, response due 2026-12-28). "Architected to FRE 902(13)/(14)", never
"self-authenticating" (CEO 2026-12-28).
