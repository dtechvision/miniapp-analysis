# Mini App Audit: mintable-frame

**App Name:** Mintable Frame
**Category:** NFT Minting
**Score:** 4.0/10
**Top 10 Candidate:** NO

---

## AUDIT SCORES

| Criteria | Score/Value |
|----------|-------------|
| **Instant Clarity** | 3/5 - "Mint This NFT" with featured image |
| **Shortest Path** | 4 taps - Load → Mint button → Wallet connect → Approve |
| **Onchain Hook** | Required - ETH transaction (0.0025 ETH) on Base |
| **Virality Mechanic** | NO - Critical omission |
| **Retention Trigger** | None |
| **Primary Goal** | Transactions |
| **Revenue Model** | 0.0025 ETH per mint |

---

## Wow Moment

"One-click minting of a collectible directly from your Farcaster feed."

---

## Would You Share?

**Yes, but limited** - No built-in sharing mechanism post-mint, requires manual effort.

---

## Technical Stack

- Vanilla JS with Farcaster SDK v2
- Vite bundler
- Base Mainnet
- Direct ETH transaction

---

## Strengths

- Clean vanilla JS implementation
- Proper wallet connection flow
- Good error handling
- Responsive design

---

## Weaknesses

- No share button on success
- No referral rewards
- No mint counter (social proof)
- No leaderboard
- Contract address is placeholder

---

## One-liner for GTM

"Low-friction NFT minting Frame for creators - solves transaction UX but needs virality mechanics to drive adoption beyond niche collectible enthusiasts."
