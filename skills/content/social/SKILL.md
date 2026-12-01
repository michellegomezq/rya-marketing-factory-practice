---
name: social
description: Factory station 4 (content line). Turns content-calendar rows assigned to the social station into platform-ready organic posts (single posts, carousels and graphics) in the client's voice. Each post gets a hook, caption, hashtags, CTA, visual brief for the design tool, alt text and AI-disclosure notes, saved in the asset's folder with a sources file. Use when asked for social posts, captions, carousels, a week of social content, platform-specific copy, or to run the social station for a calendar row or week. Not for paid ads (use ad-creative), video or reels scripts (use video-short-form), or planning what to post (use content-calendar).
---

# Station: Social

**Line:** Content · **Needs:** content-calendar, positioning-messaging · **Feeds:** performance-report

**Job:** Turn calendar slots into posts that are ready to schedule.

---

## 1. Inputs

**Required**
- `calendar/content-calendar.csv`: the rows to write, where Station = `social`. Run by Asset ID (e.g. one row) or by week. Use each row's Topic, Format, Channel, Campaign ID, Content pillar, Target audience, CTA, Specs, Notes and Notes for the client.
- `context/voice-and-tone.md`: voice, tone by situation, words to use and avoid, hashtag and emoji rules
- `context/guardrails.md`
- `context/offer.md`: the only source for services, area, consultation and pricing wording
- `context/personas.md`
- `context/positioning.md`

**Use if available**
- `context/brand-book.md`: visual identity (colours, fonts, logo use, photo style) for the visual brief
- `context/marketing-plan.md`: the hand-off block, for the campaign's key message and lead CTA
- The approved strategy outputs for this client (`outputs/<client-slug>/strategy/...`), e.g. the content calendar file and positioning-messaging
- The client's brand-asset folder or design-tool link (from the calendar's Canva link column, the brand book or the user). Note what it holds; never invent assets that aren't there.
- A source asset the post is drawn from (e.g. the blog article or guide in the same campaign)

**Platforms:** write only for the channels in the row's Channel column. If a channel isn't one the client runs, or isn't in `context`, ask before writing.

If personas or positioning are placeholders, say which and write from the calendar row and voice file only, marking persona-specific lines `[NEEDS CLIENT INPUT: personas]`.

---

## 2. Steps

1. **Pull the rows.** List each Asset ID with its date, channel(s), format, pillar, audience and CTA. Stop on any row whose Notes say it's blocked (pending permission, price, or a client question); write it only with the blocked item as `[NEEDS CLIENT INPUT: ...]`.
2. **Set one job per post.** One persona (the row's primary audience), one pillar, one message and one CTA. If the row names two audiences, write for the primary one and make the other feel included.
3. **Pick the tone.** Match the situation in `voice-and-tone.md` (first contact, educational, follow-up or sensitive moment) and the campaign phase (Introduce, Build trust, Invite action).
4. **Write the hook.** The first line must work alone in the feed preview (about 125 characters on Instagram, the first line or two on Facebook). Lead with the reader's real question or situation, not the brand name. Write two options; recommend one.
5. **Write the caption by platform.**
   - Instagram: hook, 2–4 short paragraphs or a short list, CTA, then hashtags at the end. Link in bio; don't paste URLs in the caption.
   - Facebook: hook, shorter body, CTA with the link in the post. 0–3 hashtags.
   - LinkedIn (if used): more professional framing, 3–5 hashtags, link in the post or first comment.
   - Other platforms: follow the row's Specs; if there are none, ask.
   If one row covers two channels, write one master caption and note only the platform differences.
6. **Carousels.** Use the slide count in Specs (default 5–7). Slide 1 = the hook as a headline; middle slides = one idea each, 20 words or fewer on the slide; last slide = CTA and the client's name. The caption adds context and doesn't repeat every slide.
7. **Hashtags.** Mix 3 types: the client's own or local hashtags from `voice-and-tone.md`, 2–4 topic tags, and 1–2 broader tags. Instagram 5–10, Facebook 0–3. Don't use hashtags that turn a sensitive topic into a trend or that the avoid list rules out.
8. **CTA.** Use the row's CTA wording. Only use offer wording that appears in `offer.md`. One CTA per post.
9. **Visual brief.** For the design tool in `playbook/tool-register.md`: format and size (1080×1350 feed, 1080×1080 square, 1080×1920 story), on-image text (exact, short), layout, brand colours and fonts from the brand book, image type (brand asset, stock or AI-generated) and what it shows. Prefer the client's own assets; real people only with written permission.
10. **Alt text.** For every image or slide: describe what it shows and include any on-image text, under 125 characters where possible. No "image of."
11. **AI and sources.** Record which AI tools drafted the copy or made images, and whether disclosure is needed under `guardrails.md`. Fill the row's AI use and AI disclosure columns.
12. **Run the guardrail check** (section 4), fix what you can, list what you couldn't, then present with the review checklist (section 5).
13. **After approval:** save the approved version to the asset folder, set the row's Status to `In review` while the client checks it, and `Done` with the Output link to the folder once approved for publishing.

---

## 3. Output template

Save each asset in its own folder (rules: `outputs/README.md`):
- `outputs/<client-slug>/<Asset ID>/<Asset ID>-copy-vN.md`: the post
- `outputs/<client-slug>/<Asset ID>/<Asset ID>-sources.md`: prompts, tools, image sources, design link
- Images, if produced: `<Asset ID>-slide-1.png`, `<Asset ID>-slide-2.png`, ...

Never overwrite; a revision is `-v2`, `-v3`.

**A. `<Asset ID>-copy-vN.md`** (one file per Asset ID; repeat the Platform block for each channel in the row)

```markdown
Station: social
Date: YYYY-MM-DD
Context used: [list files]
Status: DRAFT – awaiting review

# [Asset ID]: [Topic]

| Field | Value |
|---|---|
| Campaign | [Campaign ID – name] |
| Publish date | [date] |
| Channel(s) | [from calendar] |
| Format | [single post / carousel / graphic / story] |
| Pillar | [exact pillar name] |
| Persona | [primary audience] |
| Phase | [Introduce / Build trust / Invite action] |
| Tone | [situation from voice-and-tone.md] |

## Hook options
1. [option] ← recommended
2. [option]

## Platform: [Instagram]
**Caption**
[hook]

[body]

[CTA]

**Hashtags:** #... #...
**Link:** [link in bio / URL / tracking link]

## Platform: [Facebook]
**Differences from master caption:** [what changes]
**Hashtags:** [0–3]
**Link:** [URL]

## Carousel slides (delete if not a carousel)
| Slide | On-image text | Visual | Alt text |
|---|---|---|---|
| 1 | | | |

## Visual brief
- Size and format:
- On-image text:
- Layout:
- Colours and fonts (brand book):
- Image source: [client asset name / stock / AI-generated]
- Design link: [Canva or tool link]

## Alt text (single image)
[text]

## Open items
- [NEEDS CLIENT INPUT: ...]

## Guardrail check
[Pass / fixed / could not fix, one line each]
```

**B. `<Asset ID>-sources.md`**

```markdown
Station: social
Date: YYYY-MM-DD
Status: DRAFT – awaiting review

# Sources: [Asset ID]

| Item | Detail |
|---|---|
| Copy drafted with | [tool and model] |
| Prompt(s) | [paste or link] |
| Images | [file name – source – licence or permission] |
| AI-generated or altered images | [yes/no – disclosure needed? yes/no – wording] |
| Facts used | [fact – context file it came from] |
| Design file | [link] |

**Calendar columns to update:** AI use: [...] · AI disclosure: [...] · Canva link: [...] · Notes for the client: [...]
```

---

## 4. Guardrail check

- [ ] **Follows `context/guardrails.md`.**
- [ ] **No invented facts.** Services, prices, area, timings and credentials match `offer.md` exactly; gaps are `[NEEDS CLIENT INPUT: ...]`. No statistics without a source in the sources file.
- [ ] **No invented testimonials or stories.** No quotes, reviews or "a client told us" lines unless they're real and approved. Composite or AI-made scenarios are never presented as real.
- [ ] **Privacy.** No identifiable customers, family members, homes or addresses in copy or images without written permission recorded in the sources file.
- [ ] **Voice.** Only words from the use list; none from the avoid list; emoji and exclamation marks within the voice file's limits; reading level as set in `voice-and-tone.md`.
- [ ] **Audience sensitivity.** No fear, guilt, urgency or pressure; no stereotypes; the person at the centre is treated as capable and in charge.
- [ ] **AI disclosure.** AI-generated or significantly altered images are labelled where the guardrails require it; AI use is recorded in the sources file and calendar.
- [ ] **Accessible.** Every image and slide has alt text; on-image text is short and high-contrast; hashtags in CamelCase so screen readers can read them.
- [ ] **Matches the calendar row.** Same pillar, audience, CTA and channel(s); no extra offers or second CTA.

---

## 5. Review checklist (human)

- [ ] Would the first line make this persona stop scrolling, and does it read well on its own in the preview?
- [ ] Does the post do one job: one pillar, one message, one CTA, matching the calendar row?
- [ ] Is every fact something the client has confirmed, and is every image one we have permission to use?
- [ ] Does it sound like the client on this platform, warm and clear, and could the person at the centre read it without feeling talked down to?
- [ ] Can the designer build the visual from the brief without asking questions?
- [ ] Would the client be comfortable seeing this posted under their name today?

When approved: change status to `APPROVED – <date>`, save to the asset folder, update the calendar row (Status, Output link, AI use, AI disclosure, Canva link), suggest a commit message, and send it for client approval before publishing.

---

## 6. Tool slot

**Job:** social copy and scheduling.
**Current tool:** see `playbook/tool-register.md` → social.
**Default:** Claude (this skill) for copy and visual briefs; Canva for graphics and carousels; the platform's own scheduler (e.g. Meta Business Suite for Facebook and Instagram) for scheduling.
**Possible upgrades:** a multi-platform scheduler (e.g. Buffer or Later) if the client adds channels; an image-generation tool for illustrations, with disclosure per `guardrails.md`.
