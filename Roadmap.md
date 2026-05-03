# Roadmap

Honest list. What's shipped, what's planned, what's not happening here.

## Shipped

- [x] Single-image receipt scanning
- [x] Anthropic Claude vision integration
- [x] Sharp-based resize and rotate
- [x] Zod schema validation
- [x] Structured table UI
- [x] No-op persist stub
- [x] Vercel one-click deploy
- [x] MIT license

## Next up (planned)

- [ ] **Multi-page PDF support** — rasterise upstream, scan each page, merge totals
- [ ] **Bulk batch upload** — drop 50 receipts in, process queue, export CSV
- [ ] **Email-to-receipt ingestion** — forward a receipt photo to a dedicated inbox, get it scanned and stored
- [ ] **OpenAI vision adapter** — drop-in alternative to Claude
- [ ] **Local Llama vision adapter** — for privacy-sensitive deployments
- [ ] **Double-pass strategy** — cheap model first, expensive model on low confidence

## Wishlist (lower priority)

- [ ] HMRC-compatible CSV export
- [ ] Direct Xero / QuickBooks push
- [ ] Receipt deduplication via SHA-256 image hash
- [ ] Auto-deskew via affine transform
- [ ] Confidence scoring per field
- [ ] Custom prompt templates per business type (restaurant, retail, hotel)
- [ ] Search/filter UI for stored receipts
- [ ] Webhook trigger on each scan

## Won't ship in this repo

- Full expense management product (this is a starter, not Expensify)
- Receipt printing (you don't print receipts, you scan them)
- User authentication (add Supabase Auth or NextAuth, both are 50 lines)
- Mobile app (web works fine on mobile)

## Contributing

PRs welcome. Same rules as my other open source repos:

- Keep PRs small and focused
- One feature per PR
- Update wiki / docs if behaviour changes
- No framework dependencies without strong justification
- Tests appreciated but not required

What I will NOT merge:

- LangChain or LlamaIndex dependencies (defeats the point of being readable)
- UI library swaps (the inline Tailwind is fine)
- Refactors without behaviour changes
- Anything that adds AI provider lock-in beyond what's already there

## Versioning

Semver.

- Major: breaking env var, removed API route, schema change
- Minor: new feature, new adapter, new UI section
- Patch: bug fix, doc update

Current: 1.0.0

## Release log

See [Releases on GitHub](https://github.com/sarmakska/receipt-scanner/releases).
