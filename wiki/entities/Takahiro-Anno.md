---
type: entity
summary: Japanese AI engineer and 2024 Tokyo gubernatorial candidate whose campaign — Talk to the City, AI-Anno voice avatar, GitHub-managed manifesto — is now cited in the English Plurality manuscript as the leading post-PDF case study of augmented deliberation entering the electoral sphere.
sources:
  - pluralitybook-upstream-2024-2026.md
  - plurality-book.md
  - civic-ai-manifesto.md
---

## Role in the manuscript

Takahiro Anno is the lead worked example added to the **"Frontiers of augmented deliberation"** section of chapter 5-4 [[Augmented-Deliberation]] in the post-PDF upstream ([[pluralitybook-upstream-2024-2026]] PR #1043, merged 2024-12-21). He is also named, by reference, in the PR #1055 sub-section of [[The-Lost-Dao|3-3]] among the "Japanese social scientists and engineers" whom the [[Nameraka-Society|Nameraka]] / [[Ken-Suzuki|Suzuki]] vision continues to influence.

## The 2024 Tokyo gubernatorial campaign

From the manuscript (PR #1043 patch):

- **Manifesto on Google Slides and GitHub** — the campaign published its policy platform as a Google Slides deck mirrored to GitHub for issue-based collaborative editing (`takahiroanno2024/election2024`).
- **Multi-channel input collection** — voter feedback came in via X (formerly Twitter), Google Forms, GitHub issues, and an AI-handled phone line.
- **Talk to the City for opinion mapping** — published reports at `takahiroanno2024.github.io/tokyoai-analysis/` visualised the perspectives of the input stream using the AI Objectives Institute's TttC. The book uses this to literalise its own earlier abstract claim about LLM-mediated bridging.
- **GitHub discussion as policy refinement** — over a 15-day window (June 21 – July 6, 2024), **232 issues raised, 104 proposals submitted, 85 adopted**.
- **AI-Anno voice avatar on YouTube** — over a 16-day window the AI avatar answered **~7,400 questions**, ~**77%** of submitted inquiries, "significantly surpassing the capacity of a single human respondent in a lecture format." The ~7,400 counts YouTube only; with ~1,200 phone answers the total was ~8,600 (Anno's interview, [SlowNews](https://slownews.com/n/nc57874a0ad07), Japanese).

Result: **~150,000 votes, 2.3%, 5th place** — "the highest number of votes in history for a candidate in their 30s in the 22 past Tokyo gubernatorial elections."

## Aftermath (also in PR #1043)

- October 15, 2024 — Talk to the City used in a House of Representatives election special program to confront incumbent politicians with citizens' concerns.
- November 22, 2024 onward — Talk to the City used to gather public input for Tokyo's 2050 long-term plan; **>10,000 opinions** collected by December 13 (per the manuscript footnote).
- Per [[civic-ai-manifesto]] (Tang, 2025): Anno's **Team Mirai** has since become a national party in Japan's Diet.

## Why this matters for the wiki森

This is the EN manuscript's **first electoral-politics worked example of augmented deliberation** — the section was previously theoretical ("Soon, it should be possible to go further..."). It also closes a JA → EN loop: the campaign was first widely discussed in Japanese (and likely in the JA wiki); a Japanese contributor (nishio) submitted it as PR #1043 derived from Issue #1007; it now sits in the English root manuscript alongside Polis and Community Notes.

Note: the existing `concepts/Augmented-Deliberation.md` `## Updates` section had already inferred (from [[civic-ai-manifesto]]) that **Anno's Tokyo campaign was likely in the manuscript itself**. The PR #1043 patch text **confirms** this inference and reveals the specific telemetry (7,400 questions, 232 issues, 150,000 votes, "highest for a 30-something in 22 past elections").

## Related entities and concepts

- [[Audrey-Tang]] — Tang's [[civic-ai-manifesto]] cites Anno as having graduated from candidate to a Diet party (Team Mirai)
- [[Augmented-Deliberation]] — the chapter that hosts Anno's case study
- [[Ken-Suzuki]] — PR #1055 explicitly names Anno as carrying forward [[Nameraka-Society]] thinking
- [[Generative-Foundation-Models]] — AI-Anno is a worked example of GFM application to electoral politics
- [[Digital-Democracy]]

## Open Questions

- The October 2026 correction distinguishes the ~7,400 YouTube answers from the ~1,200 phone answers. [[civic-ai-manifesto]] calls the phone system a voice clone; was the YouTube avatar also a clone of Anno's own voice, or did it use generic TTS? Neither the manuscript footnote nor the count correction settles the YouTube voice technology.
- The 15-day GitHub window (232 issues, 104 proposals, 85 adopted) is a concrete data point worth comparing against [[vTaiwan]]'s 2015 Uber case as a baseline for the *density* of issue-traffic in digital-democracy experiments.

## Updates

- 2026-11-07: Original Open Questions item: The manuscript footnote is silent on whether AI-Anno's voice was a **clone of Anno's own voice** or a generic TTS voice. [[civic-ai-manifesto]] describes it as a "phone-callable AI voice clone" — the more specific framing. Updated the voice question to keep the YouTube and phone systems distinct after the count correction. The correction establishes the counting scope, with the YouTube voice mechanism still unverified (from [[civic-ai-manifesto]], locally saved text, line 96; `becbda4d7c77f79ac05594f7cb5e868776f30424`, 2026-10-01; cross-wiki audit recorded in `/Users/nishio/grasp-nishio/LOG.md:760`, entry dated 2026-10-06).

- 2026-11-07: Corrected the year of the manifesto citation from 2026 to 2025. Its account of Team Mirai is in the 2025-09-01 speech (from [[civic-ai-manifesto]]:13; evidence: saved original `raw/audrey-tang-civic-ai-manifesto.md:5,98`; incorrect year introduced in wiki commit `4470272`).

- 2026-12-25: Removed "contemporary inheritor" from quotation marks; the phrase is not in the manuscript, which says the vision "continue[s] to influence many Japanese social scientists and engineers including Takahiro Anno" (from [[pluralitybook-upstream-2024-2026]], `3-3-the-lost-dao.md`).
