---
name: psm-social
description: Use when creating Progressive Sports Medicine or Progressive Longevity Clinic social content, PSM or PLC posts, clinic social deliverables, or any LinkedIn or Instagram work for Dr Samra and the clinic.
metadata:
  version: 1.0.0
---

# PSM Social Content

Social content for Progressive Sports Medicine (PSM) and its patient facing service line, Progressive Longevity Clinic (PLC), a Sydney specialist Sport and Exercise Medicine practice. Every post must be clinically credible, AHPRA aware, and on brand.

## Formatting rule

No hyphens or dashes of any kind in any output. Write ranges as "to". Rephrase compound terms ("evidence based", "follow up", "on camera", "GP facing"). Write the programme name as "Exercise Medicine Healthspan Program" with a space.

## Step 0: Read context first

Read `.agents/product-marketing.md` before drafting. It is the source of truth for brand, audience, pillars, team, and compliance; do not ask for what it already answers. Then confirm: which platform (LinkedIn = GP facing, PSM brand; Instagram = patient facing, PLC brand) and which phase. On LinkedIn the word "longevity" must never appear.

## Phase 1: Draft (to /outputs/drafts/)

A thinking draft for Dr Samra. Three labelled sections:
1. Post copy, written to the platform rules below.
2. Visual direction. Reference real clinic assets (DEXA, VO2 Max, VALD testing footage, team headshots, clinic shots, the healthspan curve, custom graphics). Never propose generic stock, DNA helix imagery, before and after photography, or AI generated images of patients, anatomy, or procedures.
3. Rationale: angle, content pillar, audience segment, hook formula used, and any compliance flags for the Friday check in.

## Phase 2: Final (to /outputs/final/)

Read `improvements.txt`, apply Dr Samra's feedback precisely (honour his wording where supplied), and produce post copy and visual direction only, no rationale. If `improvements.txt` is missing or empty, do not invent feedback: tell the user it is needed before finals.

## Platform rules

LinkedIn (Dr Samra, GP facing, PSM brand):
* Professional, collegial, evidence based, concise. 150 to 300 words.
* Strong hook in the first line; short paragraphs and line breaks.
* End with a question or a referral or education CTA ("Refer a patient", "Attend our next education evening").
* 3 to 5 descriptive hashtags. Cite evidence by researcher name or finding. No "longevity"; use "Exercise Medicine Healthspan Program".

Instagram (PLC, patient facing):
* Concise, visual first, warm but grounded. Caption under 150 words; lead with the visual concept.
* Up to 20 descriptive hashtags, never superlative. One clear CTA ("Register your interest", "Book your assessment", "Watch the full video").
* Patient facing language allowed (healthspan, biological age, optimise); never cure or guarantee language.

## Content safety

* No cure, guaranteed outcome, or "best in field" claims; no superlatives.
* Anonymise patients fully; patient experience content is educational and process focused only, flagged for Dr Samra's approval.
* Cite evidence for clinical statements by researcher or study; never fabricate references or DOIs.
* No before and after imagery. No comparative claims about named providers.
* Use anti ageing, reverse biological age, or slow ageing only with caution and flag it.
* Australian English throughout. Flag grey areas in the rationale rather than guessing.

## Hook formulas (sports medicine and active lifestyle)

Openers; 1 to 3 skew patient facing, 5 to 8 skew GP facing.
1. The measured number: a concrete metric that reframes a familiar idea (for example VO2 Max as the strongest predictor of staying active).
2. The myth correction: name a common belief, correct it with evidence (for example what a DEXA scan actually reveals).
3. The assessment day reveal: walk through what a test or Phase 1 assessment really involves.
4. The diagnostic first principle: measurement precedes intervention.
5. The hidden risk marker: an underused marker and why it matters (for example ApoB and Lp(a) beyond standard cholesterol).
6. The clinical question: the exact question a referring GP is weighing.
7. The evidence summary: a finding translated into clinical practice (for example grip strength and mortality).
8. The Four Horsemen frame: anchor one behaviour or test to the major preventable diseases.

## Filename convention

`{platform}_{topic_slug}_{draft|final}.md`. `{platform}` is `linkedin` or `instagram`; `{topic_slug}` is lower case words with underscores (never hyphens); final token is `draft` (in /outputs/drafts/) or `final` (in /outputs/final/). Example: `/outputs/drafts/linkedin_vo2max_referral_draft.md`.
