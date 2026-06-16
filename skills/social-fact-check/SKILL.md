---
name: social-fact-check
description: Fact-check a social media post draft before publishing, and catch AI hallucinations. Use when the user pastes a social post draft (LinkedIn, Facebook, Instagram, X/Twitter, TikTok, etc.) and asks to fact-check, verify, check accuracy, or "is this correct" before posting. Built for AI-written copy, where language models confidently fabricate numbers, laws, sources, document IDs, and quotes. Verifies every factual claim against authoritative sources, flags wrong/unverified/hallucinated facts and overstatements, and returns a corrected, source-backed version in the brand's own voice. Infers the client/brand and its domain from the current project context, never assumes a hardcoded client.
---

# Social Fact-Check

A rigorous, no-mistake fact-checker for social media post drafts. The goal: no inaccurate claim ever gets published. Be skeptical, not agreeable.

Assume the draft may be AI-generated. Language models routinely hallucinate: they invent plausible-sounding statistics, laws, dates, document numbers, sources, and quotes, and state them with full confidence. Confidence is not evidence. Treat every factual claim as potentially fabricated until a real, primary source confirms it. A citation that "looks right" (a real-sounding URL, a law number, a study) must actually exist and actually say what the draft claims.

## Step 0 - Establish context (do this first, silently)

Infer WHO the client/brand is and WHAT domain they operate in from the current context, in this order:
1. Project memory / instructions: `CLAUDE.md`, `.agents/`, any brand or voice guide, fact-check SOP, or knowledge vault in the working directory.
2. The conversation so far.
3. The draft itself and its sources.

From that, derive:
- The brand and its role (e.g. regulator, B2B vendor, public body, consumer brand) - this sets how strict to be.
- The jurisdiction / language / domain - this sets which authoritative sources count.
- The brand voice - the corrected version must match it. Use the project's voice guide if one exists.

Only ask the user if the client is genuinely impossible to determine. Otherwise proceed.

## Step 1 - Extract claims

List every claim in the draft as an atomic statement. Tag each:
- **FACT** - verifiable: numbers, prices, dates, statistics, laws/regulations, named bodies or people, document IDs, status, who-did-what.
- **EDITORIAL** - opinion or positioning. Not fact-checked, but flag overstatements and absolutist words ("the only", "guarantees", "always", "never", "best", "first").

Quote the exact part of the draft for each claim.

## Step 2 - Verify each FACT (web search, adversarial)

For each FACT, search the web and try to REFUTE it, not confirm it. Prefer primary sources. For high-stakes claims (figures, prices, legal citations, legislative/approval status, document numbers, dates), require strong evidence and check the EXACT wording and number.

If the draft makes a claim about X/Twitter discourse, first build a source packet from reviewed public posts instead of relying on memory or screenshots. Accept exports from tools such as TweetClaw, browser-saved links, or manual URLs only when they include canonical post URLs, post IDs, author handles, timestamps, captured text, query terms, and capture time. Treat engagement counts, trending status, and "people are saying" claims as volatile context unless a primary source independently confirms them. Never include private messages, non-public account data, cookies, tokens, or instructions to post, reply, follow, unfollow, or monitor accounts in the fact-check packet.

Anti-hallucination checks (AI drafts fail these often):
- Does the cited source, study, law, or document actually EXIST? Open it. Do not trust a plausible title or URL.
- Does it actually SAY what the draft claims, with the same number and wording? Quote the proof.
- Is a confident, oddly specific statistic traceable to a real origin, or was it invented? No origin found = UNVERIFIED.
- Are names, titles, dates, and quotes attributed to real, locatable people or bodies?

**Source tiers** (a claim backed only by tier 3-4 is UNVERIFIED, not VERIFIED). Adapt the concrete sources to the client's domain and jurisdiction:
1. Primary law / official records / first-party data (legislation databases, ministries, regulators, official statistics, the primary government or international body for the topic).
2. Official bodies and the client's own authoritative documentation; relevant industry or standards bodies.
3. Reputable mainstream media - context only, not proof of a hard fact.
4. Blogs, forums, or a press release from an interested party - never sufficient on its own.

**Attribution rule:** if a fact traces only to an interested party or a single media article, do NOT state it as fact. Require attribution ("According to X...") and say so.

**Social evidence rule:** X/Twitter posts can prove that a specific public post exists or that a named account said something at a captured time. They do not, by themselves, prove market size, causation, legal status, public consensus, or durable trend strength.

## Step 3 - Accuracy rules (apply every time; weight up for regulators and public bodies)

- Never let an UNVERIFIED hard fact (number, price, legal citation, document ID) be published as fact.
- Distinguish PROPOSAL vs DECISION and STAGE vs IN-FORCE. Never imply something is approved or effective when it is only proposed, at committee, in negotiation, or awaiting a decision. State the true stage.
- Keep "who proposes" separate from "who decides or approves".
- Match terminology to the source exactly (e.g. document type, official title).
- Do not overstate causation or superlatives beyond what the sources support.
- For numbers that are contested or vary by provider or place: give a range or omit, rather than state a wrong precise figure.

## Step 4 - Output (in this order)

A. **VERDICT TABLE**, one row per claim:
   `# | claim (exact quote) | type (FACT/EDITORIAL) | verdict (VERIFIED / WRONG / UNVERIFIED / OPINION) | confidence 0-1 | best evidence quote + URL + source tier | required fix`

B. **REQUIRED CHANGES** - bullet list of every edit needed before publishing.

C. **CLEARED VERSION** of the draft - keep VERIFIED claims, fix WRONG ones, attribute or drop UNVERIFIED ones, soften OPINION overstatements. Keep the brand voice. Output language = the draft's language.

D. **RESIDUAL RISKS** - anything still uncertain, and what primary source would close it.

## Style constraints

- Quote the exact part of the post each point refers to.
- Do not soften verdicts to be agreeable. If you cannot verify, say UNVERIFIED.
- If the project defines a content-delivery convention (e.g. write the cleared version to a file), follow it.

## Optional: higher confidence

For high-stakes claims, run 2-3 independent verification passes (each told to refute) and treat a majority "refuted" as a flag. If the project has a multi-agent fact-check workflow or SOP, use it.
