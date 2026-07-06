# CLAUDE.md

Project instructions for the Progressive Sports Medicine and Progressive Longevity Clinic marketing engagement.

## Project context

* Client: Progressive Sports Medicine (PSM), a specialist Sport and Exercise Medicine practice at 121 Norton Street, Leichhardt, Sydney, founded by Dr David Samra (FACSEP). Its new patient facing service line is Progressive Longevity Clinic (PLC).
* Me: Aztra, from AZTRA Tech, the Marketing and Communications contractor.
* Engagement: weekly and iterative. Drafts are reviewed by Dr Samra at the Friday check in and finalised the following week. Quality and clinical accuracy outrank reach.
* Approvals: Dr Samra approves clinical and brand content and anything attributed to him. Cameron Hyde approves exercise physiology content. Zheng Cao approves research based content.

## Absolute formatting rule

No hyphens or dashes of any kind (hyphen, en dash, em dash) appear in any output. Write ranges as "to" ("600 to 900 words"). Rephrase every compound term ("evidence based", "patient facing", "follow up", "on camera"). Write the programme name as "Exercise Medicine Healthspan Program" with a space. Real website addresses are reproduced exactly as registered.

## Week 1 deliverables

* 2 LinkedIn posts (Dr Samra account, GP facing, PSM brand, no "longevity" language).
* 1 Instagram post (PLC brand, patient facing).
* Blog planning (topic selection and outline mapped to the content pillars and video library; drafting follows once agreed).
* Reels and Shorts are handled separately by me, out of scope here.

## Two phase workflow

* Phase 1 drafts: post copy, visual direction, and rationale. Saved to `/outputs/drafts/` for Dr Samra's review.
* Phase 2 finals: read `improvements.txt`, apply Dr Samra's feedback, and produce post copy and visual direction only (no rationale). Saved to `/outputs/final/`.

Do not produce Phase 2 finals until `improvements.txt` exists with review notes. If it is missing or empty, say so rather than inventing feedback.

## Skills and context

* `.agents/product-marketing.md` is the master context file. Read it first for every task.
* `.claude/skills/psm-social/` is the custom skill for clinic LinkedIn and Instagram posts. Use it for any PSM or PLC post work.
* General skills in `.claude/skills/` (content strategy, copywriting, copy editing, social, SEO audit, schema, analytics, image, video) support blog planning, editing, SEO, measurement, and assets, always within this project's brand and compliance rules.

## File reading order

1. Data first: `.agents/product-marketing.md`, the onboarding pack, the campaign plan.
2. Deliverables second: the brief, the schedule, the relevant pillar or source video.
3. Socials third: the supplied links and channel context.
4. `improvements.txt` only in Phase 2.

## Output convention

* Drafts to `/outputs/drafts/`, finals to `/outputs/final/`.
* Filenames: `{platform}_{topic_slug}_{draft|final}.md`. `{platform}` is `linkedin` or `instagram`; `{topic_slug}` is lower case words separated by underscores (never hyphens).

## Standing reminders

* Australian English (optimise, programme, behaviour, recognise, centre, oestrogen, haematology).
* "Longevity" must never appear in GP facing or referrer material; use "Exercise Medicine Healthspan Program".
* No testimonials, no before and after imagery, no superlatives, no comparative claims about named providers, no patient identifying information.
* Cite published evidence for clinical claims; never fabricate references or DOIs.
* Disclose AI tools used in the weekly status summary.
* Flag grey areas for the Friday check in rather than guessing.
