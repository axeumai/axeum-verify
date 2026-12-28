# HISTORY — axeum-verify

## 2026-12-28 — Brand Identity v4.0

- Re-skin of the verify and seal pages: colours, type, plates, buttons, lockups, favicon.
  QR codes are Ink on Porcelain. Verification logic unchanged.
- "FRE 902(14) self-authenticating" became "Architected to FRE 902(13)/(14)" (CEO,
  2026-12-28).

## 2026-12-01 — Brand Identity v3.1, seal fixes, Receipt of Record wording

Actor: marketing-agent (MKT), on CEO instruction. Four commits on `master`, all on
`origin/master` and live on verify.axeumai.com:

- `cbc4fdc` v3.1 redesign: white-led canvas, Plex type, lockup artwork, result panel
  is an Oxide well (Verification Green ✓ / Gap Red ✕ with labels), software errors on
  light ground in Error Burgundy, seals carry no state colour.
- `e795025` seal Back button: the seal opens in a new tab, so `history.back()` did
  nothing; now falls back to `/?id=<receipt>`.
- `88016a6` seal check count no longer runs off the card (smaller type, wraps under
  the logo).
- `7f7e85f` "Execution Receipts™" → "Receipt of Record™" in title, headline, toggle,
  placeholders and card text (ERI renamed ARI by DEF-001 v1.2.0).
