# Mini App Audit: enneagram-frame

**App Name:** Enneagram Guesser
**Category:** Personality / Profiling
**Score:** 7.0/10
**Top 10 Candidate:** YES

---

## AUDIT SCORES

| Criteria | Score/Value |
|----------|-------------|
| **Instant Clarity** | 4/5 - "Discover your Enneagram type through your Farcaster presence" |
| **Shortest Path** | 2 taps - Analyze Profile → Share Results |
| **Onchain Hook** | None - Pure off-chain personality analysis |
| **Virality Mechanic** | YES - Share button with personalized Warpcast cast |
| **Retention Trigger** | None (one-time analysis) |
| **Primary Goal** | Virality (with secondary Acquisition) |
| **Revenue Model** | None |

---

## Wow Moment

"Your personality type predicted entirely from your tweet history - sharing a roastable result that friends want to verify"

---

## Would You Share?

**Yes** - Enneagram results are inherently shareable personality classifications. People want to verify/debate the analysis.

---

## How It Works

1. Fetches user bio + last 750 casts via Neynar API
2. Sends to Gemini 2.0 Flash with structured schema
3. Returns Enneagram type with detailed reasoning
4. Generates shareable OG image
5. One-tap share to Warpcast

---

## Technical Stack

- Next.js edge runtime
- Google Gemini 2.0 Flash
- Cloudflare KV for caching
- R2 for share images
- Neynar API for Farcaster data

---

## Strengths

- Crystal clear value
- Excellent share mechanics
- Intelligent AI analysis
- Low friction (2 taps)

---

## Weaknesses

- Zero retention triggers
- No monetization
- One-time use per user
- Dependent on user cast history

---

## One-liner for GTM

"Personalized Enneagram profiles generated from your Farcaster casts—instantly shareable, inherently viral."
