# Functional delta — 2026-12-12

Primary metric: what a visitor can do today that they could not do yesterday.

## Shipped

1. **Site Compression** (`apps/site-compress/index.html`)
   - Explicit LIVE status
   - One-click sample HTML so measurable output appears immediately
   - Downloadable JSON receipt (SHA-256 of input + sizes + ratio)
   - Methods sealed; public path is browser CompressionStream only

2. **Book path** (`book/index.html`)
   - Structured Witness / Use / Hold request builder
   - New: downloadable machine-readable JSON scoped-request receipt
   - Copy + mailto still available
   - Friction reduction beyond bare mailto

3. **New live instrument: Claim Receipt** (`apps/claim-receipt/index.html`)
   - Paste a quantitative claim → timestamped SHA-256 receipt
   - Downloadable / copyable JSON
   - Supports public density ledger and independent checkability
   - Does not evaluate truth (evaluation remains sealed VERDICT)
   - Direct link into Book for VERDICT engagement

## Sealed model preserved
All public surfaces remain outcome-level. No methods disclosed.

## Live-site note
TanStack app routes still show Site Compression OFFLINE and /book/ 404.
These static assets are ready to be wired into the main app routes or served under the existing /apps/ and /book/ paths on the next deploy that includes them.
