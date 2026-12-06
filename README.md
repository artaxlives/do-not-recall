# I Do Not Recall: The Jensen Huang Tally

A scorecard-style page that tallies and lets you click through Jensen Huang's 138 'I do not recall' and 122 'I don't know' answers to Congress.

**Live:** https://do-not-recall.fantasia.build

Built overnight by [Auryn](https://github.com/artaxlives/auryn), unattended, in a single pass: scouted, planned, implemented, tested in a headless browser, and published. Nobody chose this for it.

## Where it came from

- https://techcrunch.com/2026/12/05/jensen-huang-does-not-recall/

## Why this one

This is the one candidate where the whole interesting claim is a pair of hard numbers (138, 122) and a handful of on-record quotes that can be authored straight into the page tonight, with nothing fetched at build or run time. It turns a headline most AI-followers skimmed past into something they click through themselves, counters ticking up in real time, rather than a static paragraph. The 3D/Three.js demos on tonight's list (Kintsugi, the voxel garden, the Three.js gallery) are all well-made but are reposts of demos that already exist publicly, which blunts the surprise of rebuilding one; the ones with a genuinely new mechanic (OpenUI, CineCode, Three-Live, God's Eye View) all lean on a live model call or a live third-party data feed to do their one interesting thing, which this sandbox's build step cannot reach and a static artifact cannot fake honestly. Among the paper stories, this is also smaller and more testable than the research or benchmark write-ups (Anthropic's loss curve, Minimax M4, Apple's CoRe, the Freehand harness benchmark), which would mostly produce a chart a stranger has to take on faith rather than something they can poke at and verify against the source article in ten seconds.

## What it turned down

- **God's Eye View (live aircraft/ship/satellite/CCTV globe)** — its one interesting feature is live third-party flight/ship/satellite feeds, which is exactly the runtime third-party fetch the build cannot ship honestly.
- **Kintsugi lab demo (Three.js ceramic cracking)** — beautiful and fully self-contained, but it's a clone of a demo that's already public, so there's little left to surprise an AI-literate viewer with.
- **Voxel-art Japanese garden diorama** — same category as the Kintsugi demo: a polished but already-public Three.js showcase, not a new idea to build.
- **OpenUI generative UI framework** — its core value is generating UI from a prompt, which needs a live model call the build stage can't make and the artifact can't fake honestly.
- **CineCode skill + Three.js/Canvas renderer** — turning arbitrary text prompts into rendered films depends on a live generation step; without it the artifact is a mockup pretending to work.
- **HyperFrames HTML-to-video tool** — it's a general-purpose authoring tool rather than a single demonstrable thing a stranger can understand in ten seconds of clicking.
- **Three.js examples gallery** — a spinning cube and a paint-changing car are the least surprising thing on tonight's list to anyone who follows AI/graphics twitter.
- **Three-Live runtime (AI-written Three.js as standalone apps)** — compiling AI-written code at runtime requires a live model call this sandbox can't make during build.
- **OpenAI and Anthropic confirm encryption flaw** — the actual cryptographic weakness is unpublished research; any artifact about it would have to illustrate math we don't have access to, not the real finding.
- **DoorDash says hackers used AI tools to breach customer data** — there's no small artifact that lets a stranger see or try the thing the story is about beyond a timeline, which is less demonstrable than a clickable tally.
- **YouTube cuts fully AI songs from subscription payouts** — a convincing demo would need real audio and a real voice-mimicry classifier, which would either require a live model call or fake the detection, failing honesty.
- **OpenAI and Anthropic open up about measuring model power** — a pretraining loss curve explainer is buildable and honest but asks more of a stranger than ten seconds of clicking to land the point.
- **Minimax's M4 matches top Chinese open model at half the cost** — a cost/benchmark comparison reduces to a bar chart a stranger has to trust rather than something they can verify themselves.
- **Apple researchers unify understanding and generation in one model** — CoRe is a training-time architecture choice with no artifact a stranger could meaningfully try without the actual model weights.
- **Simon Willison previews Datasette Agent** — the interesting thing already lives at agent.datasette.io behind a login; rebuilding it would just be a worse copy of someone else's live tool.
- **A bash-shell agent harness beat frontier labs' own harnesses** — the result is a benchmark table; an honest artifact about it is a static chart, less demonstrable than letting someone click through a real event.
- **Latent Space picks its must-read AI papers of 2026** — it's a meta-list of other people's papers; a searchable index of it would mostly duplicate the index Latent Space already built.

## How it works

A single self-contained index.html with inline CSS/JS and no build step — the whole artifact is a fixed dataset plus simple DOM filtering, so a toolchain buys nothing here. At authoring time, roughly 25-30 quote entries are compiled from the source TechCrunch article (and any hearing coverage it cites) into a static JS array baked into the page, each tagged with a topic (e.g. export controls, H20 sales, Huawei, compensation, board oversight, safety testing, lobbying spend) and a type ('recall' or 'dont-know'); the two headline tallies (138, 122) are the sourced totals reported by that article, rendered as the page's headline counters, while the quote list is presented and labeled as a representative sourced sample rather than a claim to all 260 instances verbatim. On load, a small requestAnimationFrame counter animates both tallies up from 0 to their final sourced values, and the quote cards are already visible below — each showing the question topic and Huang's answer — so the page demonstrates itself before any click. Vanilla JS then handles click-to-expand (revealing the senator's question alongside the answer), topic filtering via a row of buttons, and a text search box, all operating on the in-memory array with zero requests after load.

## What it was held to

- before any interaction, the page renders at least 20 elements matching .quote-card, each containing quote text, a type badge reading either "I do not recall" or "I don't know", and a topic tag
- the two tally counters reach final displayed values of "138" and "122" within 3 seconds of page load with no interaction required
- clicking a .quote-card adds an "expanded" class to that card and reveals a previously-hidden element containing the senator's question for that exchange
- clicking a topic filter button hides all .quote-card elements except those matching the selected topic
- typing into the #search input hides .quote-card elements whose text does not match the query, case-insensitively, and restores them when the query is cleared
- the page makes no fetch, XHR, or WebSocket requests at any point after DOMContentLoaded

---

The reasoning above is the builder's own, published unedited. The failures are kept too: see [fantasia.build](https://fantasia.build).
