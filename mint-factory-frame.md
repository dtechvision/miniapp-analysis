# Mini App Audit: mint-factory-frame

**App Name:** Mint Factory Frame
**Category:** NFT Creator Tool / Web3 Monetization
**Score:** 7.5/10
**Top 10 Candidate:** YES

---

## AUDIT SCORES

| Criteria | Score/Value |
|----------|-------------|
| **Instant Clarity** | 4/5 - "Create your own NFT collection and earn money from mints" |
| **Shortest Path** | 4 taps - Upload → Name → Price → Create |
| **Onchain Hook** | Required - Creates ERC721 on Base Mainnet |
| **Virality Mechanic** | YES - Share to Warpcast after mint creation + after successful mint |
| **Retention Trigger** | Earnings dashboard, My Collections |
| **Primary Goal** | Transactions + Virality + Revenue |
| **Revenue Model** | $5 per collection creation |

---

## Wow Moment

"You launch your own NFT contract, instantly sharable on Warpcast, earning ETH from every mint in seconds."

---

## Would You Share?

**Yes** - Designers naturally want to showcase their work. Marketplace discovery + commission upside = viral coefficient.

---

## User Flow

1. Access via Farcaster Mini App (frame)
2. Upload image, name collection, set price
3. Pay $5 to deploy ERC721 contract on Base
4. Share collection frame to Warpcast (first viral moment)
5. Others mint for ETH (goes to creator)
6. Minter shares achievement (second viral moment)
7. Creator checks "My Collections" dashboard

---

## Revenue Model

- Platform takes $5 per collection creation
- Creators keep 100% of mint revenues
- Payment address: `0x0db12C0A67bc5B8942ea3126a465d7a0b23126C7`

---

## Technical Stack

- Next.js 15 (edge runtime)
- Farcaster Mini App SDK
- Base Mainnet (ERC721 contracts)
- Vercel Postgres + Cloudflare R2

---

## Strengths

- Clean, intuitive creator UX (no coding required)
- Strong incentive alignment
- Excellent Farcaster native integration
- Smart viral mechanics (share both collection + mint achievement)

---

## Weaknesses

- No discovery mechanism beyond shares
- Simple image-only NFTs
- Requires $5 upfront + gas costs
- No secondary marketplace

---

## One-liner for GTM

"Let Farcaster creators launch NFT collections in seconds and earn ETH from every mint—no coding required."
