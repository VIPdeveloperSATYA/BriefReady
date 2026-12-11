# BriefReady — Hackathon MVP

A self-contained browser prototype for turning a client project request into a draft brief.

## Run it
1. Unzip the project.
2. Open `index.html` in a modern browser. No installation, server, API key, or account is required.
3. Paste a request and click **Review request**.

## What works
- Keeps the original request visible and unchanged.
- Uses local, rule-based text checks to identify explicit statements and vague wording.
- Flags common missing decision categories (pages, features, content, deadline, acceptance, budget/constraints).
- Produces an editable draft brief, checklist, and client questions.
- Copies the brief/questions and downloads a text draft.
- Performs all analysis in the browser; there is no backend or external integration.

## Important implementation note
This MVP uses deterministic keyword and pattern matching, not a hosted AI model. It can miss context, misclassify a sentence, or overlook a synonym. A human must verify every finding. Do not treat its output as an agreed contract.

## Architecture
`index.html` contains the UI, styling, and JavaScript. `analyze()` performs local classification; `render()` builds the review and editable outputs. Browser APIs are used only for clipboard and text-file download.

## Suggested smoke tests
1. Paste: `Build a modern website quickly. Include a menu and contact page. We will provide photos.`
   - Expected: vague terms flagged; menu/contact/photos statements detected; missing deadline, acceptance and budget prompts appear.
2. Paste: `Create 3 pages by 15 January. Client provides copy and photos.`
   - Expected: explicit page count/date/content responsibility appears in confirmed findings.
3. Paste an empty input and click Review.
   - Expected: a validation prompt appears.
4. Edit the generated brief and copy it.
   - Expected: copied text includes the user's edits.

## Responsible design
- Local-only processing; no account, analytics, server, or third-party API.
- Original request remains visible to support traceability.
- Unresolved items are marked as questions or “To be confirmed”.
- Human review is required before sharing or committing to scope.
- For production: add accessibility testing, stronger language parsing, export formats, and user research.

## Honest contribution / tool disclosure
Customize the interface and test it yourself. In your submission, describe the parts you personally reviewed, changed, and can explain. Disclose any tools used in accordance with your event's rules. Do not claim user research, deployment, or testing that you did not perform.
