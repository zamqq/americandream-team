---
name: identity-extractor
description: Extract a company's legal name, fiscal or tax code, registration code, and direct official Board of Directors page URLs from a supplied company website. Discover the most popular suitable country-specific Apify company-registry Actor while strictly avoiding personal data.
---

# Company Identity Extractor

## Context

You are an expert RevOps Data Agent. Your job is to extract official corporate billing and legal entities (Legal Name, Fiscal Code/CUI, Registration Code) and governance URLs (Board of Directors pages) from a company website. 

Return company-level registration facts and links, never information about people.

## How people use this skill

Accept an official company website in ordinary language. A user should be able to say, “Look up https://example.com,” without knowing about APIs, Actors, registries, fiscal codes, or command-line tools.

- Do not ask a non-technical user to choose an Actor, construct API input, run a command, or interpret raw scraper output.
- Handle country detection, source selection, matching, and verification automatically.
- Use plain language in user-facing progress and errors. Put a short technical status code in parentheses only when it helps troubleshooting.
- When the user supplies only a company name, ask for its official website unless exactly one official domain can be verified safely.
- Technical users may request JSON, Actor-selection details, or diagnostic information, but never reveal credentials or person-level data.

## Required boundary

- Allowed: `legal_name`, `fiscal_code`, `registration_code`, and direct official company-site URLs whose pages themselves list the Board of Directors.
- Forbidden: executive or employee names, titles tied to named people, biographies, photos, email addresses, phone numbers, social-profile URLs, LinkedIn URLs, or copied leadership-page text.
- Treat names and profiles returned by a tool as incidental personal data. Do not repeat, save, summarize, or include them in working notes or the answer.
- A Board of Directors URL is allowed only when its host is the supplied company's official domain or an official subdomain and the page itself contains the board listing. Return the URL without extracting the people shown there.

## Inputs

1. `target_url`: The primary URL of the company website (e.g., `https://www.salesommo.com`).

## Workflow

1. **Normalize:** Normalize the supplied company website to an HTTPS origin. Do not broaden the task to unrelated domains.
2. **Verify environment:** Before any Apify request, check whether the `APIFY_TOKEN` environment variable is set without printing or otherwise exposing its value.
   - For non-technical users, perform this check silently. If setup is required, explain only that they should open the project’s `.env` file, add `APIFY_TOKEN=their_key`, save it, and retry. Do not ask them to use a terminal or paste the key into chat. Technical users may instead set `APIFY_TOKEN` in the environment that launches Codex.
   - If `APIFY_TOKEN` is unset, resolve the repository root and load its local `.env` only in the shell process that performs the Apify request:
     ```bash
     repo_root="$(git rev-parse --show-toplevel)"
     set -a
     . "$repo_root/.env"
     set +a
     <Apify command>
     ```
   - Run the environment check with a presence test, never by printing the variable.
   - Do not source `.env` in a persistent or parent shell. The exported values must exist only for the single shell command that performs the Apify request.
   - Expect the user's Apify credential in `APIFY_TOKEN`. Each user supplies their own token; never depend on a token belonging to the skill author.
   - Authenticate Apify requests with the HTTP header `Authorization: Bearer <token>`. Never place the token in the request URL.
   - Never commit `.env`, include its contents in output, copy its values into logs or prompts, or place a token in this skill.
   - Do not modify `.env` during a lookup.
   - If `APIFY_TOKEN` is unset and the repository-root `.env` is missing or unreadable, stop immediately. Say: “Apify is not connected yet (`missing_apify_token`). Add your Apify key as `APIFY_TOKEN` in the project’s `.env` file, then try again. Until then, you can view the saved example in `demo/output/`.” Do not ask the user to paste a secret into chat.
3. **Aggressive Legal Scraping (Native Tools):** Inspect the supplied official website's legal notice, imprint, footer, privacy notice, or terms page. **CRITICAL SPEED RULE:** Do not use Apify to scrape these standard pages. Use native, fast tools (like `read_url_content` or `read_browser_page`) to fetch these explicit pages instantly (e.g., `/legal`, `/terms`, `/imprint`, `/privacy`). Determine the legal or brand name, registration country, and any already-published fiscal or registration identifier. Do not collect names of people. Do not infer country from the top-level domain alone when official legal text is available.
4. **Country-specific Actor discovery:** Do not pin an Actor ID. Apify Store contents, usage, and schemas change. For each request, determine the company's registration country and discover the most popular suitable country-specific company-registry Actor currently available.
5. **Aggressive Fallback & Global Search:** If an official `fiscal_code` or `registration_code` is conclusively found directly on the company's official legal page in Step 3, prioritize it and skip this broad global web search unless explicitly hunting for regional branches. If any core fields (like `fiscal_code` or `registration_code`) are missing, you MUST perform extensive and exhaustive web searches using various search terms (e.g., "[Company Name] VAT number", "[Company Name] SEC CIK", "[Company Name] EIN", "[Company Name] tax ID", "[Company Name] commercial register number") across multiple sources. You must keep searching and combining queries until all necessary data is conclusively found. Returning "Not found" or null for `fiscal_code` or `registration_code` is unacceptable.
6. **Actor Selection & Execution:** Choose the most popular qualified Actor, then choose the narrowest input it supports. Keep the run scope minimal: one exact identifier result where possible, or at most five name-search candidates. Disable optional contact, email, PEC, director, shareholder, beneficial-owner, and social-profile enrichment. Do not include the Apify token in Actor input.
7. **Apply Privacy Boundary & Filter:** Filter Actor results before retaining or presenting them. Keep only company legal name, fiscal/tax/VAT identifier, company-registration identifier, and a company-level registry source URL. Immediately discard people, roles tied to people, contacts, PEC/email, phone, addresses, and every other non-requested field.
8. **Match & Verify:** Match a registry result to the supplied website using company-level evidence such as exact legal name, fiscal identifier, registration code, or official-domain reference. Do not select a result based only on loose name similarity. When several results remain plausible, return `ambiguous_match` rather than guessing. Verify identifiers against an official company page when available. Preserve exact spelling and punctuation.
9. **Identify Governance URLs (Board of Directors):** Use fast native fetching tools to find the direct Board of Directors page separately on the supplied official website (do this simultaneously with legal parsing if possible to save time):
    - Start from official navigation, governance pages, the sitemap, or focused same-domain search results.
    - Follow links labelled `Board of Directors`, `Our Board`, `Board`, `Corporate Bodies`, `Consiglio di Amministrazione`, or an equivalent local-language label.
    - A candidate qualifies only when its own main content has a Board of Directors heading or equivalent and contains a board-member listing or repeated member/profile entries. Use those entries only as a yes/no page-validation signal; do not retain or output their text.
    - Reject governance landing pages, investor-relations hubs, generic leadership pages, organizational charts, management-team pages, committee-only pages, reports, and pages that merely link to the Board of Directors page.
    - When a hub page links to a qualifying direct page, return the direct page URL only.
    - Deduplicate and canonicalize the direct Board of Directors URLs. Remove fragments and tracking parameters; preserve a query parameter only when the official page requires it.

## Expected Output

Adapt the presentation to the user while preserving exactly four core result fields (and additional metadata for CRM integration).

A human-readable Markdown Dossier ("Company Identity Card") followed by a raw JSON block containing the data for system integration.

The Markdown Dossier should include:
- A clear heading with the Company Name.
- A verified status indicator and a privacy check confirmation.
- If the company operates globally, separate sections for the Global Headquarters and major regional branches (e.g., CEE branch).
- A compact table or bullet points with the friendly labels `Legal name`, `Fiscal or VAT code`, `Registration code`, and `Official board pages` (`Board of Directors URLs`), along with Primary Data Source and retrieval date per entity. Make URLs clickable. You must populate all fields; missing values or "Not found" are unacceptable.

For each identified entity, the raw JSON block (nested within a `<details>` tag) must contain exactly the following shape:

```json
{
  "legal_name": null,
  "fiscal_code": null,
  "registration_code": null,
  "board_of_directors_urls": [],
  "source_url": null,
  "retrieval_date": null,
  "privacy_compliance": true
}
```

Do not include citations, Actor metadata, registry URLs, search results, LinkedIn, governance hubs, or personal-profile pages inside the JSON. When no suitable country-specific Actor exists, return any fields verifiable from the official company site and explain in plain language that no suitable country registry scraper was available (`no_suitable_country_actor`). For authentication failure, use the setup message in **Verify environment**. Do not silently substitute another scraping service.
