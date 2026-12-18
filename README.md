# Proposal: Free Arabic-First Family Verification Service

**Proposed by:** Abdalraouf Alkabir  
**Date:** 18 December 2026  
**Research base:** Gemini Deep Research, 18 December 2026 — https://share.gemini.google/HUwmhbgPKOat  
**Status:** Public proposal. Figures and costs are research estimates to be independently checked before funding or government submission.

## 1. The problem

AI can now create convincing fake photos, videos, voices, and official-looking announcement papers in seconds. Liars use them to deceive families, impersonate trusted people or institutions, spread false government announcements, and threaten or extort innocent people with manipulated personal images.

In many families, the first reaction is belief and fear. That first minute is where the damage happens: money is paid, a false announcement is forwarded, or an innocent person is judged before anyone checks.

Governments and large institutions should lead the response. This proposal is a practical starting point a small builder can prototype, then hand to universities, fact-checkers, safety organisations, or government partners to scale.

## 2. Core principle

Do **not** build a standalone “AI detector” that claims “100% real” or “100% fake.”

Single detectors are not reliable enough for family safety decisions. They degrade on new generators, screenshots, compression, and WhatsApp forwards, and they can falsely flag real photos. A wrong verdict can harm an innocent person or give false reassurance.

Build a **verification assistant** that shows evidence, uncertainty, and next steps:

- Matches a verified official source or signature.
- Strong signals of manipulation or AI generation.
- No official source found — possible forgery warning.
- Cannot confirm — insufficient technical evidence.

Public message: **“Do not believe immediately, do not forward, and never pay.”**  
Arabic: **«لا تصدّق فوراً، لا تنشر، ولا تدفع أبداً»**

## 3. Layered verification architecture

1. **C2PA Content Credentials** — signed provenance record. Very strong if valid and trusted; absence proves nothing.
2. **EXIF/container metadata** — weak supporting context only; easily stripped or forged. Scrub GPS/device identifiers.
3. **Invisible watermarks** — SynthID and open watermark decoders. Positive hit is strong evidence; no hit proves nothing.
4. **Manipulation localisation** — heatmaps showing likely spliced faces, pasted seals, altered numbers, or edited regions.
5. **Source tracing** — known-fake hash lookup and opt-in reverse image search for public/news media only, never by default for private photos.
6. **Arabic document checks** — OCR, layout, seal, QR-code domain, reference number, dates, ministry titles, and wording consistency.
7. **Official-source verification** — curated government allowlists and national portals. For announcements, this is the strongest real-world proof.
8. **Arabic linguistic red flags** — urgency, payment demands, dialect shifts, title/date errors. A checklist, not an “AI text detector.”
9. **Pixel/video classifiers** — calibrated supporting cue only, deferred until Arabic/compression benchmarks pass.
10. **Human review escalation** — Arabic fact-checkers and digital-safety helpdesks, only with explicit consent and blurred previews.

## 4. Safety and privacy by design

- Zero storage by default; process in memory and delete immediately.
- Blurred previews, quick-exit button, no public gallery, no accounts for basic checks.
- Pre-upload safety gate and hard block for intimate imagery involving minors.
- Anti-extortion guidance in plain Arabic: do not pay, do not send more photos, preserve evidence, cut contact, report to platform/police, use StopNCII for adults and Take It Down for under-18s.
- No external reverse search or commercial API for private media without explicit opt-in.
- Families are never charged; uploads are never monetised.

## 5. MVP priority

**Phase 1**
- Arabic RTL mobile web app, under-60-second family flow.
- Privacy gate, blurred preview, quick exit, anti-extortion hub.
- Official Arabic document verifier: QR/domain checks, OCR/seal extraction, date/phishing rules, pilot government allowlists.
- Provenance layer: C2PA/EXIF checks and watermark verification routes.
- Manipulation localisation and known-fake hash lookup.

**Phase 2, only after benchmarks pass**
- General AI image/video classifiers.
- Face-swap and voice-clone checks.
- WhatsApp bot, if privacy, cost, and abuse controls are proven.

## 6. Evaluation gates

- Unseen-generator tests, Arabic-media tests, screenshot and WhatsApp-compression tests.
- Arabic official-document test set with genuine and forged samples.
- False-positive target: at most 1% for “strong manipulation” on benign compressed photos and genuine decrees.
- Accept many “cannot confirm” results rather than forcing a verdict.
- Red-team tests: metadata stripping, watermark removal, forged seals/QR codes, adversarial edits.
- Quarterly Arabic/English transparency report.

## 7. Estimated costs

Research-modelled direct technology costs, to be verified before funding:

- Free MVP, about 1,500 checks/month: **$0–29/month**.
- Small launch, about 15,000 checks/month: **$122–127/month** direct tech; more with part-time fact-checking, engineering, and legal support.
- Scaled public service, about 250,000 checks/month: **$1,662–1,717/month** direct tech.
- Government/national scale, about 2,000,000 checks/month: **$11,543–16,146/month** direct tech, before staffing.

Human review, commercial APIs, and messaging fees dominate at scale. A seed grant of roughly $15,000–35,000 could fund a six-month pilot, subject to independent costing.

## 8. 90-day build plan

- **Days 1–30:** Arabic PWA, privacy gate, blurred previews, quick exit, client-side provenance/QR/hash checks, anti-extortion hub.
- **Days 31–60:** Arabic OCR and manipulation-localisation workers, official allowlists for pilot countries, watermark integration, zero-storage verification.
- **Days 61–90:** Benchmarks, red-team suite, Arabic document evaluation, controlled pilot. Public launch only if false-positive and safety gates pass.

## 9. Governance

Independent multi-stakeholder coalition: Arabic fact-checkers, digital-safety and family-protection organisations, universities, and privacy lawyers. Governments publish signed announcements, official allowlists, and verification endpoints — without access to citizen uploads or veto over verdicts.

Government-scale version adds signed official communications at source, in-country infrastructure, telecom takedown routes, zero-rated verification channels, 24/7 bilingual response, legal reform, and national media-literacy drills.

## 10. Risks and mitigations

- Criminals testing fakes against the tool: no raw scores, rate limits, layered evidence.
- False reassurance: calibrated wording, “cannot confirm” as a normal result.
- Defamation from false flags: strict false-positive gate, evidence reports, human review.
- Privacy breach: zero storage, on-device checks where possible, blurred previews.
- Political manipulation: independent governance, open methods and benchmarks.
- Model drift: quarterly unseen-generator evaluation and transparency reports.

## 11. Call to action

I am ready to build the free MVP and publish the methods and benchmarks openly. I invite governments, universities, fact-checkers, safety organisations, and funders to help scale it properly — with signed official announcements, Arabic evaluation data, human-review partners, and public funding so families never pay.

Until then, every parent and every family should hear one message:

**Do not believe immediately, do not forward, and never pay. Pause one minute and verify.**
