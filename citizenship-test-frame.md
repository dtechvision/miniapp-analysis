# Mini App Audit: citizenship-test-frame

**App Name:** US Citizenship Test Frame
**Category:** Educational/Quiz
**Score:** 6.5/10
**Top 10 Candidate:** NO

---

## AUDIT SCORES

| Criteria | Score/Value |
|----------|-------------|
| **Instant Clarity** | 5/5 - 10-question US citizenship civics quiz |
| **Shortest Path** | 2 taps - Begin typing answers (auto-advances) |
| **Onchain Hook** | None |
| **Virality Mechanic** | YES - Native Farcaster sharing with pass/fail |
| **Retention Trigger** | None (one-time quiz) |
| **Primary Goal** | Virality |
| **Revenue Model** | None |

---

## Wow Moment

"Watch the AI grade your citizenship knowledge in real-time with context-aware answers - 'Washington' counts as 'George Washington'"

---

## Would You Share?

**Yes** - People love testing themselves on trivia and bragging/commiserating about scores.

---

## Quiz Features

- 10 randomized questions from 100 official USCIS questions
- Gemini AI grading (accepts non-verbatim answers)
- Pass threshold: 6/10
- Custom share images via Cloudflare R2

---

## Technical Stack

- Next.js 15, React 19
- Google Gemini 2.5-flash
- Farcaster Frame SDK
- Neynar API
- Cloudflare R2

---

## Strengths

- Simple, clever UX
- Farcaster-native
- Authentic content (real USCIS questions)
- AI-powered flexible grading

---

## Weaknesses

- Zero onchain integration
- No retention hooks
- Requires API keys
- Limited replay value
- US-focused only

---

## One-liner for GTM

"Test your American civics knowledge with AI grading—share your score (or shame) instantly on Farcaster"
