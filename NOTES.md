# Changed from the plan

Implemented the requested single, self-contained `index.html`, with inline CSS/JavaScript, no build step, no dependencies, and no runtime third-party requests. It contains 28 real question-and-answer exchanges, topic filtering, case-insensitive search, expandable cards, source links, result counts, and an explicit no-results reset. The 138 and 122 headline totals animate in 1.3 seconds; reduced-motion users receive the final values immediately. All 28 cards and final headline values are also present in the initial HTML, before JavaScript executes.

Corrections to the plan's factual assumptions:

- These totals concern the December 1, 2026 **House** interview, not the separate Senate hearing. The question labels therefore identify House chairmen or an unnamed committee interviewer, not a senator. Attributing these questions to senators would misrepresent the source.
- The actual answers include “Not that I recall,” “I don't recall,” and qualified answers. Those exact answer wordings are preserved; the requested “I do not recall” and “I don't know” badges identify categories, not replacement quotations. The page explains this distinction and attributes the headline totals to the committees rather than independently claiming an exact-phrase recount.
- Used six topics supported by the verified exchanges: Megaspeed, national security, personal disclosures, business oversight, customer screening, and H20 export controls. National security includes clearance questions. The plan's topics were examples; no compensation, safety-testing, or lobbying-spend exchanges were invented to fill them.
- Questions are quoted excerpts. Follow-up questions include separate context notes; one interrupted question is joined with an em dash and explicitly identified. OCR spacing and ligatures are normalized. Each card links to its printed transcript page. The sample is editorially selected and explicitly not a complete set or a statistical sample.

Authoring sources, accessed December 6, 2026:

- TechCrunch, “Jensen Huang does not recall”: https://techcrunch.com/2026/12/05/jensen-huang-does-not-recall/
- Committee release, linked by TechCrunch: https://foreignaffairs.house.gov/news/press-releases/chairmen-mast-and-moolenaar-release-complete-transcript-of-jensen-huang-transcribed-interview-0
- Public federal interview transcript, linked by both sources: https://www.scribd.com/document/1104073157/Jensen-Huang-Full-Transcribed-Interview-Redacted
- Sample locations: printed pages 19, 22, 25, 31, 34, 37, 42–45, 49, 51, and 175. Card quotations come directly from this federal record, rather than being reproduced from the TechCrunch article.

Validation: opened and parsed the final HTML in a minimal Node/DOM harness, executed its embedded script, and verified all 28 cards, badge text, question visibility, expand/collapse behavior, every topic filter, case-insensitive search, combined search/topic filtering, clear/reset recovery, and both final counters at 1.3 seconds. Static asset checks pass; there are no local asset dependencies and no fetch, XHR, or WebSocket calls. Page content is present without a framework mount. No images were generated.

# Could not do

None within the implemented scope. The 260 totals are sourced figures, not an independently audited recount; the requested artifact is a 28-exchange sample.

# Omitted for lack of a service

None. No external service, API key, account, renderer, or backend is required for this artifact.
