# BriefReady — Submission Notes (editable draft)

> Replace bracketed fields with real details. Do not submit invented interviews, survey results, user testing, team roles, or deployment claims.

## Problem definition
Freelancers and small teams often receive project requests through chat or email. Important scope details can be missing or expressed vaguely. If a builder silently fills those gaps, the client and builder may disagree about deliverables, timing, responsibilities, or acceptance.

## Target users and setting
- Primary: independent freelancers and small teams receiving client requests.
- Secondary: project coordinators who need to turn informal requests into a shared starting brief.
- Setting: early project discovery, before estimating or starting implementation.

## Evidence and research
No interviews or survey results are included in this starter package. Before submission, gather genuine evidence if time allows:
- Ask 2–3 freelancers to describe a recent unclear client request.
- Ask what details were missing and what rework resulted.
- Record date, participant role (with consent), question, and anonymised finding.
- If no research was conducted, state that honestly and label it as a limitation.

## Proposed solution and value
BriefReady reviews one pasted request, preserves the source wording, separates confirmed / unclear / missing details, and creates an editable draft brief, checklist, and client questions. Its value is a more transparent discovery conversation—not automatic project approval.

## End-to-end workflow
1. User pastes the client's exact request.
2. User selects Review request.
3. Browser-side rules detect explicit statements and common vague phrases.
4. The review shows source phrases alongside findings.
5. User edits the draft brief and checklist.
6. User copies the brief or client questions and verifies them with the client.

## Features in this MVP
- Single request input and visible original wording.
- Confirmed, unclear, and missing categories.
- Phrase evidence for confirmed/unclear findings.
- Common missing decision prompts.
- Editable brief and checklist.
- Copy and text download actions.

## Technology and architecture
- HTML, CSS, vanilla JavaScript.
- No backend, database, external API, hosted model, or integrations.
- All analysis runs locally in the browser.
- `analyze()` applies transparent keyword/pattern rules; `render()` presents results.

## Responsible design
- Privacy: text stays in the browser in this prototype.
- Security: no account or server endpoint; do not paste sensitive client secrets into public demos.
- Human oversight: results are suggestions, not contractual facts. Review before sharing.
- Accessibility: semantic labels, keyboard-operable native controls, responsive layout; formal screen-reader/contrast testing remains to be done.

## Development plan / roles
Fill in actual names and actual contributions:
- [Name]: [features personally implemented and tested].
- [Name]: [research, design, testing, documentation].
- Remaining work: test with real freelancers, improve extraction, add robust editing/export and accessibility review.

## Testing and known limitations
The README contains four smoke tests. Run them and record actual pass/fail outcomes before claiming test evidence.
- Keyword rules are not full natural-language understanding.
- A sentence can be classified incorrectly or a missing field can be present in an unusual form.
- No persistence, accounts, collaboration, or integrations.
- No real user-testing evidence is bundled.

## Future roadmap
1. Add user-tested extraction rules and a correction/feedback flow.
2. Add structured export (Markdown/PDF) and reusable brief templates.
3. Add optional server-side language model support only with clear consent, privacy controls, and source-grounded outputs.
4. Add version history and team review after validating demand.
