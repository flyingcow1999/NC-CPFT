# Working on NC-CPFT

## Scope and evidence
- Read README.md, PLAN.md, CHANGELOG.md and relevant docs before implementation. Check docs/PROMPTS.md for the assignment history. Work on one approved milestone at a time.
- Preserve user reference documents unchanged. Record interpretations separately, with sources. Document assumptions, decisions and open issues in the relevant docs.
- Prefer the existing TablDA REST API. Verify endpoints, identifiers, fields, relationship keys and authentication against official documentation. Leave unknowns TBD and record gaps in docs/API_GAP_ANALYSIS.md. Obtain explicit approval before changing the backend.

## Website and data
- Keep the website independent of the native TablDA UI. Use reusable HTML5, CSS3 and vanilla JavaScript with native fetch() and JSON. Support desktop and mobile. Seek approval before adding frameworks, Node.js dependencies, a connector SDK or another backend.
- Preserve TablDA formulas and display authoritative results as returned. Never duplicate tournament calculations in JavaScript. Keep zero, null, empty strings and missing values distinct in parsing, display and tests.
- Use test data for development. Clearly label mock data in fixtures and displays and keep it separate from live data. Never modify production data. Obtain approval before any production requests.

## Access and publication
- Require backend authorization for protected reads and operations, including record and field access. UI controls cannot enforce permissions. Obtain approval before implementing authenticated writes.
- Never expose private API keys, passwords or administrator credentials. Keep secrets out of browser code, logs, examples and Git. Never commit confidential information to GitHub. Review staged changes and keep sensitive references outside the repository.
- Obtain approval before remote creation, pushing or deployment. Publish only visitor-facing files from public/ after inspecting the actual artifact. Keep docs, tests, credentials and private configuration out of the published site.

## Completion
Test each change against its acceptance criteria before marking it complete. Record results and limitations in docs/TEST_CASES.md. Update PLAN.md and CHANGELOG.md after significant changes. Stop at the approved milestone boundary.

## Project Reference Materials

- All files recursively under docs/tablda/ are official TablDA technical references, those under docs/reference/ are application-specific references and those under docs/design-sketches/ are website design references.
- Consult docs/REFERENCE_INDEX.md before implementing functionality. Consult originals for technical detail or clarification. Review relevant new and modified sources and keep the index current for additions, changes and removals.
- Preserve originals unchanged. Separate documented functionality from assumptions and proposed enhancements. Never invent endpoints, field identifiers, authentication mechanisms or unsupported capabilities. Report inconsistencies and request clarification when necessary.
- Screen references for sensitive content before committing or pushing. Exclude all references from Pages.
