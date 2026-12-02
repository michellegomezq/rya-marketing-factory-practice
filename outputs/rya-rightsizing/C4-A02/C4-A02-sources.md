Station: email (sources)
Date: 2026-12-02
Asset ID: C4-A02
Status: HUMAN QA PASS — Camila Chocontá — December 2, 2026 (academic approval). NOT READY TO SEND.
Pairs with: C4-A02-copy-v6.md and C4-A02-email.html (text must match exactly)

**Review path:** Michelle uploaded C4-A02 v6 to her personal GitHub. Camila Chocontá confirmed Human QA PASS on December 2, 2026, with no further content or design revisions required for academic submission. Transfer the approved files to the team GitHub and mark C4-A02 Done in the official Content Calendar. Lisa's publication approval is separate, and **the newsletter remains NOT READY TO SEND**.

## Files reviewed
Read: calendar/content-calendar.csv (all rows; C4-A02 in full) · skills/content/email/SKILL.md · context/brand-book.md · context/voice-and-tone.md · context/guardrails.md · context/offer.md · context/personas.md · context/positioning.md · context/marketing-plan.md · playbook/tool-register.md · outputs/README.md · CLAUDE.md.

**Dependency status source:** Michelle's Dec 1, 2026 notes, Camila's Human QA feedback relayed on Dec 2, 2026, and the reference materials Michelle supplied on Dec 2, 2026.

**Reviewed in this session (supplied by Michelle, read as supplied):** `Rya_Rightsizing_landing_page.png` (screenshot of the C2-A04 landing page) · `C2-A09_referral_card.pdf` (the corrected v4 referral card) · `C3-A01-copy-v2.md` (C3-A01 copy, version 2). These are not live pages, and none has a confirmed public URL.

**Not accessible in this Claude session:** the latest team Content Calendar (the team repository returned "not found") · the live or public versions of the three resources · the Canva file · the other output files for the three assets · the campaign hand-off and Lisa's confirmations.

## Dependencies
Statuses are as reported for Camila's Human QA and are not independently verified. The calendar snapshot available in this session is older and still shows C2-A09 and C3-A01 as "Not started", so it was not relied on. **"Done" in the academic calendar does not mean publicly published or approved by Lisa.**

| Asset | Resource | Team calendar status (as reported) | Public URL | Lisa's publication approval | Treatment in draft |
|---|---|---|---|---|---|
| C2-A04 | Home-transition checklist landing page | Done. QA PASS by Nico, Nov 26, 2026 (earlier project records). | None confirmed | Pending | Placeholder link. Not described as live. Description checked against the supplied screenshot. |
| C2-A09 | Referral card | Done. Final academic version v4. Final PDF: C2-A09_referral_card.pdf. Human QA PASS by Camila Chocontá, Dec 1, 2026. Canva: https://canva.link/il6cphwlpti6380. Planned publication Dec 14, 2026. | None confirmed | Pending | Placeholder link. Not described as unfinished or as live. Description updated to match the supplied PDF. |
| C3-A01 | Local rightsizing guide | Done. Planned publication Dec 21, 2026. | None confirmed | Pending | Placeholder link. Not described as live. Description checked against the supplied copy-v2; unchanged. |

- **Not verified:** whether C2-A09_referral_card.pdf is in any repository. This file does not claim that it is.
- **Calendar:** not modified. The latest team calendar could not be read here; statuses are as reported.
- **Send gate:** a resource bullet stays in the sent email only if its public URL is verified live and Lisa has approved its publication. At that point, also confirm the live resource still matches its description. If a bullet is removed, update “three” in the intro line.
- Related, not used: C2-A01 (partner email template, Done), C2-A02 (one-page PDF), C4-A01 (recap post) and C4-A03 (newsletter 3, shares the consent question). No performance data exists in the records, so none was used.

## Resource content checks
Checks against materials Michelle supplied. They are not checks of live pages or public URLs, and the supplied files are not confirmed to be the final published versions.

| Resource | Newsletter description | Material checked | Result | Notes |
|---|---|---|---|---|
| C2-A04 checklist | a simple checklist for preparing a home transition while keeping the older adult involved in decisions | Landing-page screenshot (`Rya_Rightsizing_landing_page.png`) | Supports the description | The page presents a simple, printable home-transition checklist with the parent involved in every decision. A short form (first name, email, consent checkbox) delivers it, and the button reads "Get your checklist". The page FAQ includes a question from real estate professionals about sharing it with clients. |
| C2-A09 referral card | who Rya helps, where we work, and how to arrange a brief introduction with Lisa | `C2-A09_referral_card.pdf` | Supports the description (wording supplied by Michelle) | The PDF has sections "Who Rya helps", "Where we work" and "Getting started", and a closing line to arrange a brief introduction with Lisa. It carries no version label, so "v4" rests on Michelle's statement. It states that Rya does not directly provide transportation or full-service packing, consistent with offer.md. |
| C3-A01 local guide | what families may want to consider first when helping a parent rightsize | `C3-A01-copy-v2.md` | Supports the description (unchanged) | Covers what to decide first, sorting belongings, who can help, families in different places and local support. File header: dated 2026-11-25, status "DRAFT – awaiting review". It carries its own open items (pricing wording, byline, booking URL), so confirm the final text has resolved them before linking. |

**Observations from the content checks:**
1. Referral card audience: the PDF describes itself as a referral resource for real estate professionals and community connectors. **Addressed in copy v6** by rewording the intro line.
2. Checklist link label: the C2-A04 link goes to a form-gated landing page. **Addressed in copy v6** with the label "Visit the home-transition checklist page".
3. Phone format: the PDF's number is formatted 604-902-8211; brand-book.md §14 and the newsletter use 604.902.8211. **Open; no change made.**

## URL construction (tracked links)
Each `{{tracked_url_...}}` placeholder in the newsletter is a finished tracked URL, built from a verified public base URL. The separator is never assumed.

**UTM string:** `utm_source=email&utm_medium=newsletter&utm_campaign=C4&utm_content=C4-A02` (email SKILL.md step 11: source = email, medium = email type, campaign = Campaign ID, content = Asset ID).

1. Start from the verified live base URL, exactly as it loads.
2. Set aside any fragment (`#...`) and re-attach it at the very end.
3. If the base URL already has `utm_source`, `utm_medium`, `utm_campaign` or `utm_content`, do not add a second copy. Michelle decides whether to keep or replace them.
4. Separator: no `?` in the base → `?`. A `?` with parameters already present → `&`. Base ends in `?` or `&` → no separator.
5. Append the UTM string, then the fragment.
6. In the HTML, write each `&` in an href as `&amp;`. The plain-text version uses plain `&`.
7. Open every finished link before sending to confirm it loads the right page.

Illustrations only (not real URLs): `https://example.org/page` → `https://example.org/page?utm_source=email&utm_medium=newsletter&utm_campaign=C4&utm_content=C4-A02`; `https://example.org/page?lang=en` → `https://example.org/page?lang=en&utm_source=email&utm_medium=newsletter&utm_campaign=C4&utm_content=C4-A02`.

The footer link uses the known base `https://www.ryarightsizing.com/` (no query string), so `?` is correct there. Email and phone links cannot carry UTM; replies and calls are tracked in the pipeline sheet.

## Claims
| Email # | Element | Exact wording or claim | Context file and section | Approved for public use? |
|---|---|---|---|---|
| 1 | Subject 1 | Thank you, and a few resources for families | Calendar row C4-A02 topic | Pending Lisa's approval |
| 1 | Subject 2 | Resources to share with families you support | Calendar row C4-A02 topic | Pending |
| 1 | Subject 3 | Know a family planning a parent’s next move? | Calendar topic; offer.md Target Audience | Pending |
| 1 | Preview text | A thank-you, resources for families, and how to reach Rya Rightsizing. | Calendar row C4-A02 topic. Does not promise a documented referral process. | Pending |
| 1 | Greeting | Hello {{first_name \| default: "there"}}, | email SKILL.md step 11 (merge fields with fallback). The expression is proposed; the actual syntax and fallback must be configured and tested in the selected email platform. No sending platform has been selected yet. | Not a claim |
| 1 | Thank-you | Thank you for the care you bring to the families you work with. | voice-and-tone.md §2 (follow-up: sincere, personal, brief). A courtesy line, not a factual claim. Assumes recipients work with families (audience per the calendar row). | Pending |
| 1 | Context line | Helping a parent move from a long-time home is a big step, and families often look for someone they can trust. | personas.md Persona 1 (pain points, motivations: trustworthy support); brand-book.md §3. General statement, no statistic. | Pending |
| 1 | What Rya offers and where | Rya Rightsizing offers rightsizing and downsizing support for older adults and their families in North Vancouver, West Vancouver and the Sea to Sky corridor. [VERIFY: service-area boundaries, Lisa to confirm] | offer.md Services and Service Area; brand-book.md §2 and §3; guardrails.md §1. Exact service-area boundaries are still on offer.md's validate-with-Lisa list. Wording kept unchanged and tagged. | Services yes; service-area boundaries pending Lisa's confirmation |
| 1 | Resource intro | Here are three resources you may find useful when supporting families: | Courtesy line, revised in copy v6. The audience is partners supporting families, consistent with the C2-A09 PDF (a referral resource for real estate professionals and community connectors). Valid only if the send gate is met; it is not evidence that any resource is public. If a bullet is removed at send, update "three". | Pending (send gate) |
| 1 | Resource: checklist | a simple checklist for preparing a home transition while keeping the older adult involved in decisions | Checked against the C2-A04 landing-page screenshot supplied by Michelle (see Resource content checks). Calendar row C2-A04 topic. QA PASS (Nico, Nov 26). Not a live page. | Pending (Lisa approval; verified URL) |
| 1 | Resource: guide | what families may want to consider first when helping a parent rightsize | Checked against `C3-A01-copy-v2.md` supplied by Michelle. Description unchanged. File header: 2026-11-25, "DRAFT – awaiting review"; whether it is the final text was not stated. | Pending (Lisa approval; verified URL; confirm final text) |
| 1 | Resource: referral card | who Rya helps, where we work, and how to arrange a brief introduction with Lisa | Checked against the uploaded `C2-A09_referral_card.pdf` (sections "Who Rya helps", "Where we work", "Getting started", and the closing line to arrange a brief introduction with Lisa). Wording supplied by Michelle; the PDF supports it. The "v4" label rests on Michelle's statement. | Pending (Lisa approval; verified URL) |
| 1 | Link labels | Visit the home-transition checklist page · Read the local rightsizing guide · View the referral card | Descriptive link text (email SKILL.md §4). "Visit the home-transition checklist page" reflects that C2-A04 is a landing page with a form (supplied screenshot). | Pending |
| 1 | Referral section | If a family you know may benefit, you can begin with a brief introduction with Lisa. A complimentary consultation, in-home or virtual, is then the next step for the family, held at their pace. | C2-A09 PDF "Getting started" (supplied copy): begin with a brief introduction with Lisa; for families, a complimentary consultation, in-home or virtual, is the next step. The sequence now matches the PDF. "Held at their pace" is brand voice (brand-book.md §4 belief 6). The card is pending Lisa's approval, and **no file documents a full referral process.** | **Subject to Lisa's confirmation** |
| 1 | Permission sentence | Please share a family’s contact details only with their permission. | Spirit of guardrails.md §2 (privacy). Not a documented Rya procedure. | **Unconfirmed assumption, validate with Lisa** |
| 1 | Community policy line | please share these resources only where your organization’s policies allow | marketing-plan.md §3 (community connectors), §6 S2, §12 | Pending |
| 1 | CTA | Contact Rya or refer a family who may benefit [CTA: Lisa to decide wording and primary action] | Calendar row C4-A02 (Intended CTA: "Contact Rya / Refer a family who may benefit"). The wording suggests two actions (contact Rya, refer a family) and is not on the brand-book.md §8 approved CTA list. Preserved as the calendar states it. No replacement proposed. | **Lisa decides final wording and primary action** |
| 1 | Contact details | lisa@ryarightsizing.com · 604.902.8211 · ryarightsizing.com | brand-book.md §14 (business card v3) | Yes, as printed on Lisa's card; confirm she wants them used for partner referrals |
| 1 | Sign-off | With thanks, Lisa Fisher, Rya Rightsizing | brand-book.md §14 (name); voice-and-tone.md §2 follow-up. Sender identity is an assumption. | **Assumption, validate** |
| 1 | Footer: mailing address | {{mailing_address}} [NEEDS CLIENT INPUT] | Not in any context file. Calendar C4-A02 notes ask for it. | **Missing** |
| 1 | Footer: consent line | {{consent_basis_line}} [NEEDS CLIENT INPUT] | Not in any context file | **Missing** |
| 1 | Footer: unsubscribe | {{unsubscribe_link}} [NEEDS CLIENT INPUT] | email SKILL.md step 10; no sending tool chosen (tool-register.md) | **Missing** |

**Deliberately left out:** pricing, starting prices, "three-hour blocks of time or more", the $80 needs assessment, consultation length (30 vs 45 minutes is unresolved), number of clients served, testimonials, performance results, any claim that partners have already referred families, any claim that a resource is public, and Pemberton.

## Consent record
| Recipient group | How they joined | Consent basis | Checked by | Date |
|---|---|---|---|---|
| Real estate professionals | [NEEDS CLIENT INPUT] | [NEEDS CLIENT INPUT: consent basis] | Not checked | Not checked |
| Community connectors | [NEEDS CLIENT INPUT] | [NEEDS CLIENT INPUT: consent basis] | Not checked | Not checked |

Calendar note for this row: "Send only to partners who agreed to email." No partner list or consent record is in the project. Whether recipients who replied to C2-A01 outreach count as consenting is not established here. Check against current CASL guidance.

## Tools and prompts used
- **Writing tool:** Claude (Sonnet 5.5), per playbook/tool-register.md (email: "Claude (drafting only; no sending tool)"). The register's sending-tool entry is empty.
- **Prompt:** the C4-A02 production request and the QA-revision instructions, following skills/content/email/SKILL.md. No recipient data was used.
- **Design:** the HTML uses brand-book.md §11 colours and §12 type, with web-safe fallbacks because email clients do not reliably load web fonts. No images. All visible text is 16 px or larger; the hidden preheader intentionally uses 1 px.
- **File naming:** `C4-A02-copy-v6.md` (the SKILL.md requires a version number; v1 to v5 are kept unchanged) and `C4-A02-sources.md` (no suffix per the SKILL.md). The SKILL.md names no HTML file; `C4-A02-email.html` follows the outputs/README.md rule for unversioned parts. The sources and HTML files are revised in place because the naming rules give them no version suffix.

## Open items
- [NEEDS CLIENT INPUT] Mailing address for the footer
- [NEEDS CLIENT INPUT] Partner list with consent basis per group, and the footer consent wording
- [NEEDS CLIENT INPUT] Unsubscribe method and sending tool
- [NEEDS CLIENT INPUT] Verified public URLs for C2-A04, C2-A09 and C3-A01
- [NEEDS CLIENT INPUT] Lisa's publication approval for C2-A04, C2-A09 and C3-A01
- [NEEDS CLIENT INPUT] Lisa's confirmation of the referral process
- [NEEDS CLIENT INPUT] Lisa's decision on the final CTA wording and primary action
- [CONFIRM] That the supplied screenshot, v4 PDF and C3-A01 copy-v2 are the final versions
- [CHECK AT SEND] Each live, approved resource still matches its description
- [DECIDE] The phone-format observation under Resource content checks (the other two were addressed in copy v6)
- [VERIFY] Service-area boundaries (Lisa to confirm; wording unchanged)
- [NEEDS CLIENT INPUT] Email platform selection (none selected yet); then configure and test the first-name expression and its "there" fallback
- (assumption – validate with client) The permission sentence
- (assumption – validate with client) Lisa Fisher as sender; "we" voice
- (assumption – validate with client) Partner tone is peer-to-peer and warm
- (assumption – validate with client) Monday morning Pacific send time
- Calendar not modified. Statuses are as reported; the latest team calendar could not be read in this session.
- Nothing has been sent, published, committed or marked Done.
