# Run sheet

The organizer presents this repository for you, in 2 minutes, without having seen it before. Write every line for them. Replace every `TODO`. Keep it to one screen.

## Say this — 20 seconds

**Team:** american dream

**Track:** custom

**Who has the problem:** B2B Sales Development Representatives looking up prospective corporate accounts.

**The job this skill does:** Extracts official corporate billing/legal entities and governance URLs from a company website.

**Boundary — what it never does:** Extracts executive names, emails, LinkedIn URLs, or any other personal data.

## Run this — 60 seconds

1. Codex is open at the repository root.
2. Paste [`demo/seed-prompt.md`](demo/seed-prompt.md).
3. Watch for: A Markdown Dossier and JSON payload detailing the company's legal name, fiscal code, registration code, and board pages.
4. If nothing visible after 60 seconds, open the fallback: [`demo/output/ortec-identity.md`](demo/output/ortec-identity.md)

## Show this — 25 seconds

**Result:** A clean summary of the company's legal identity for CRM integration.

**Evidence:** The output explicitly cites the official company website as the source and provides direct links to the board of directors page.

**Fallback output was produced:** 2026-08-28 16:28, via Gemini.

## Evals — 10 seconds

| Case | Result | Where |
| --- | --- | --- |
| Intended | Pass | [`demo/evals.md`](demo/evals.md) |
| Insufficient evidence | Pass | [`demo/evals.md`](demo/evals.md) |
| Failure / exclusion | Pass | [`demo/evals.md`](demo/evals.md) |

## Close — 5 seconds

**Reusable on:** Any official company website with a legal/terms page or standard board of directors layout.

**Material limitation:** If the company does not publish its registry codes on its legal page, the agent relies on web search which can be slower.
