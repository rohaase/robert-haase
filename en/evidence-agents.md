# Evidence: Agents

27 of 179 entries in the collection “Evidence” by Robert Haase, as of 22 December 2026.

Page: https://robert-haase.de/en/evidence.html · Overview of all claims: https://robert-haase.de/en/evidence.md · JSON: https://robert-haase.de/en/evidence.json · Deutsch: https://robert-haase.de/belege-agenten.md

License: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Please cite the primary source, not this page.

This file is generated from the page. Where the two differ, the page applies.

## How this collection is built

Every figure is traced back to the body that measured it, not to the article citing it. On their way through the retellings, figures lose their denominator first, then their caveat, and finally their origin. Where a figure is only accessible through a third party, that intermediary is named in the source line. Own measurements carry their method with them; they have not been independently verified yet.

**The limit belongs to the number.** The most common error is not the wrong number but the right one carrying a claim that reaches further than the evidence. That is why every entry has two parts, and the second one matters more. Above each figure sits what kind of evidence it is and who produced it, from peer-reviewed study to self-report. The colour shows how far it carries.

What does not survive the check does not get in, or gets taken out, my own articles included. One of them claimed that 44 percent of US online shoppers begin their purchase journey in a language model, attributed to Bain. Bain gives two other figures, 17 percent and 30 to 45 percent, which had merged into one along the way. Both are here now; the 44 is not.

This page ages. Every entry carries the date on which one of its sources was last read in the original (“Checked”); if only the wording changes, the date stays. Superseded numbers get replaced, not quietly deleted. If you find an error, [write to me](mailto:hallo@robert-haase.de) and I will correct it and note the date.

The collection does not map the state of the research, only the figures I needed for my own texts. Free to use with attribution. When in doubt, link the primary source rather than this page.

## Grades in this topic

+ Peer-reviewed study, independent institute, official statistics, court or vendor documentation (7) → leere-buttons, lighthouse, a11y-tree, lighthouse-agent-discovery, robots-sperre-chatbots, agenten-wissensarbeit, dots-freigaberegeln
+ Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited (7) → agent-ready, a11y-cua, klarna-700, abruf-kuerzung, crawler-zweck-gemischt, agenten-eskalation-erstattung, agenten-firmen-echtes-geld
+ Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards (13) → javascript, aipref, dax-zutritt, dax-benennung, dax-landmarken, dax-bilder, verlage-robots, marken-robots, agenten-erfolg, rechtsvorbehalt-kommentar, content-signal-selten, agenten-zeithorizont, agenten-governance-reife

---

## leere-buttons

**Claim:** On 30.6 percent of one million home pages surveyed, buttons had no accessible name; on 51 percent, form fields had no label.

**What the numbers do not say:** They come from an accessibility survey, not an agent test. The connection holds nonetheless: a button without a name carries no label in the accessibility tree, and agents that work from that tree cannot name it. Home pages were measured, not entire sites, and both shares count pages with at least one such fault, not the share of all buttons or all form fields. **For form fields that is the decisive distinction:** the same survey counts separately 33.1 percent of all form fields without a label, one field in three. What was checked is the state of the page after JavaScript has run, so what a rendering agent finds. WebAIM records that an automated tool does not find every violation: the values are more likely too low than too high, and an absent finding does not establish accessibility.

**Source:** WebAIM Million, eighth edition: WAVE evaluation of one million home pages from the Tranco ranking · data from February 2026, page last changed 30 March 2026 · previous year 29.6 percent for buttons and 48.2 percent for form fields · [Source](https://webaim.org/projects/million/)

**Checked:** 14 December 2026

**Grade:** Measurement · research institute · Group: Peer-reviewed study, independent institute, official statistics, court or vendor documentation

**Permalink:** https://robert-haase.de/en/evidence.html#leere-buttons

---

## agent-ready

**Claim:** In a controlled experiment by Elnaffar and Rashidi, three browser agents reached a strict success rate of 89.3 percent on the agent-friendly version against 49.3 percent on the original.

**What the experiment does not say:** What varied was machine clarity, not accessibility, and these are two versions of a purpose-built shop prototype, not a real website. The authors state explicitly that this is a proof of concept whose results "should not be generalized to all domains, websites, or agent systems". The figure quoted is also the stricter of two success rates measured. It is the best available indication, not a proof.

**Source:** Elnaffar and Rashidi, Designing Agent-Ready Websites, arXiv 2607.12056, 300 runs across three models · July 2026 · [Source](https://arxiv.org/abs/2607.12056)

**Checked:** 14 December 2026

**Grade:** Experiment · not peer-reviewed · Group: Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited

**Permalink:** https://robert-haase.de/en/evidence.html#agent-ready

---

## a11y-cua

**Claim:** The widely cited drop in agent success from 78 to 42 percent comes from the A11y-CUA study, which changed no website at all.

**What actually varied:** how the agent operates, not the accessibility of the pages. The study took the agent’s mouse away, restricting it to the keyboard. As evidence that accessible websites help agents it does not hold, although it is cited for exactly that everywhere. An independent comparison of accessible against inaccessible is still missing. Since September 2026 there is one from the vendor AudioEye, which itself sells the fixes being compared: six websites with and without its fixes, according to AudioEye up to 68 percent fewer completed tasks without them, models and five of the websites not named, no peer review. **The numbers are narrower than their citations too:** they describe a single model (Claude Sonnet 4.5, precisely 78.33 to 41.67 percent), and the tasks span desktop applications, not only websites. A second, open model fell from 20 to 0 percent.

**Source:** A11y-CUA, arXiv 2602.09310, presented at CHI 2026 · February 2026 · comparison with and without fixes: AudioEye, “AI Readiness Starts with an Accessible Website”, vendor study, 24 September 2026, read 14 December 2026 · [AudioEye](https://www.audioeye.com/post/ai-readiness-starts-with-an-accessible-website/) · [Source](https://arxiv.org/abs/2602.09310)

**Checked:** 14 December 2026

**Grade:** Experiment · peer-reviewed, usually miscited · Group: Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited

**Permalink:** https://robert-haase.de/en/evidence.html#a11y-cua

---

## javascript

**Claim:** According to Search Engine World, seven widely used US AI assistants execute no JavaScript on a user-triggered fetch and read only the raw HTML. Five others do execute it.

**What the test shows and what it does not:** The setup put a decoy value in the raw HTML and the real value behind JavaScript. ChatGPT, Claude, Gemini, Perplexity, Meta AI, Copilot, and Grok returned the decoy; DeepSeek, ERNIE, Qwen, Kimi, and Mistral returned the real value. **The dividing line runs by vendor, not by technology**: it is a decision, not a limit. The finding covers the direct fetch, not content that reaches an answer through the Google index. An earlier test by searchVIU, published in December 2025, still measured Gemini as the only system that rendered, so the picture moves.

**Source:** Search Engine World, 12 assistants compared · June 2026 · earlier test: searchVIU, December 2025 · [Source](https://www.searchengineworld.com/do-ai-assistants-actually-render-your-javascript-when-grounding-we-put-it-to-the-test)

**Checked:** 14 December 2026

**Grade:** Experiment · trade publication · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#javascript

---

## lighthouse

**Claim:** Since version 13.3.0 of 7 May 2026, Lighthouse ships an "Agentic Browsing" category in its default configuration.

**What the score does not say:** Google labels the category explicitly as experimental and based on proposed standards; it requires Chrome 150 or later, and the WebMCP audits require registering for the origin trial, which Google has extended to Chrome 162, stable on 2 February 2027 per the schedule. It reports a pass rate, not a 0-to-100 score like performance or SEO. It measures agent readiness, explicitly not visibility in Google Search. What is notable is the direction: machine readability turns from a claim into a measured property.

**Source:** Lighthouse release 13.3.0 of 7 May 2026, category in the default config · [Google’s documentation](https://developer.chrome.com/docs/lighthouse/agentic-browsing/scoring) · origin trial extension per “Intent to Extend Experiment: WebMCP” on blink-dev, read 12 November 2026 ([the extension](https://groups.google.com/a/chromium.org/g/blink-dev/c/lkdLdy5VPoA/m/w-_Sgf06CQAJ)) · [Source](https://github.com/GoogleChrome/lighthouse/releases/tag/v13.3.0)

**Checked:** 13 December 2026

**Grade:** Vendor documentation · Group: Peer-reviewed study, independent institute, official statistics, court or vendor documentation

**Permalink:** https://robert-haase.de/en/evidence.html#lighthouse

---

## a11y-tree

**Claim:** Google names three ways agents perceive a page: screenshots, raw HTML, and the accessibility tree. Modern agents combine them.

**What does not follow:** that agents work from the accessibility tree alone. That shortcut is exactly what circulates. Google describes the tree as a high-fidelity map that ignores visual noise, but says in the same text that agents cross-reference tree and DOM with a visual rendering. For practice this changes little: an element without an accessible name is missing from two of the three routes.

**Source:** Google, Build agent-friendly websites (web.dev) · as of 1 April 2026 · [Source](https://web.dev/articles/ai-agent-site-ux)

**Checked:** 13 December 2026

**Grade:** Vendor documentation · Group: Peer-reviewed study, independent institute, official statistics, court or vendor documentation

**Permalink:** https://robert-haase.de/en/evidence.html#a11y-tree

---

## aipref

**Claim:** A common standard for how websites permit or refuse AI use of their content still does not exist.

**How far the work has come:** The IETF working group AIPREF is developing two building blocks, a vocabulary and an attachment mechanism. On 21 September 2026 both are in IESG state “I-D Exists”, so not yet submitted, no RFC. From 4 September to 3 November 2025 they were in working group last call and returned to “WG Document”. Since April 2026 the vocabulary draft carries a note that its content does not reflect working group consensus, and marks two of its sections as not yet agreed; the attachment draft carries no such note. **The group has missed its own schedule twice:** due in August 2025, moved on 23 September 2025 to 31 August 2026, and that date too passed without submission and has not been re-dated. **What this entry does not say:** whether such a standard is coming or when, and how well today’s workarounds hold, robots.txt and vendor-specific tokens. It measures the state at the IETF, not at other bodies or vendors. Eight further individual drafts on the same subject sit with the working group, none adopted. On 30 October 2026 an individual draft by Kevin Kelley (Anthropic) was added, with a robots.txt token \_\_usage_ai-training; on the same day Google announced it aims to support a shared training signal based on the AIPREF work in 2027. At IETF 127 on 16 November 2026 Kelley presented it as revision -01; it has not been adopted, and according to the session notes a design team coordinated by him is to collect the open issues, with an interim meeting planned for February. The Datatracker lists both drafts a day earlier, 13 September and 18 August 2026, because it renders US Pacific time; the drafts themselves are dated 14 September and 19 August 2026.

**Source:** IETF, AI Preferences working group (aipref), state “Active” · draft-ietf-aipref-vocab-08 of 14 September 2026 and draft-ietf-aipref-attach-05 of 19 August 2026, IESG state “I-D Exists”, WG state “WG Document”, intended status Proposed Standard, no RFC · milestones for both blocks moved on 23 September 2025 from August 2025 to 31 August 2026 and unchanged since ([working group history](https://datatracker.ietf.org/group/aipref/history/)) · full text of the vocabulary draft with the consensus note ([draft text](https://www.ietf.org/archive/id/draft-ietf-aipref-vocab-08.txt)) · checked 21 September 2026 · individual draft draft-kelley-aipref-training-preference-signal-00 of 30 October 2026 and Google Search Central of 30 October 2026, both read 12 November 2026 ([the draft](https://datatracker.ietf.org/doc/draft-kelley-aipref-training-preference-signal/), [Google](https://developers.google.com/search/blog/2026/10/ai-training-control)) · revision -01 of 16 November 2026, session materials and notes of the sessions of 16 and 19 November 2026, read 23 November 2026 ([session materials](https://datatracker.ietf.org/meeting/127/session/aipref), [notes](https://notes.ietf.org/notes-ietf-127-aipref)) · [Working group](https://datatracker.ietf.org/wg/aipref/about/)

**Checked:** 13 December 2026

**Grade:** Standardisation · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#aipref

---

## dax-zutritt

**Claim:** According to robert-haase.de’s own measurement, 12 of 160 home pages requested reject an automated retrieval with active bot defence, or 7.5 percent. It comes from Akamai or Cloudflare on ten of the twelve pages, and from Amazon CloudFront at Siemens and Hannover Rück.

**What the number does not say:** It measures the rejection of a retrieval tool, not reachability for agents. **A regular, remote-controlled Chrome got through several of these sites without trouble**: the defence separates tool from browser, not human from machine. An agent driving a real browser would likely get further; this was not tested, because testing it would have meant circumventing the detection. **Not counted here are 13 further failures with other causes:** four stale addresses in the directory, four technical errors, two country selectors instead of home pages, two empty responses, one unstable result. An earlier version of this figure said 30 percent and lumped all of that together. **In detail:** On 18 of 22 pages checked at HTTP level the same rejection came regardless of the browser string; there the detection works from the TLS fingerprint and the order of the HTTP headers. On the two CloudFront pages the browser string alone decides.

**Source:** Own measurement, 30 August 2026 · cause checked per site at HTTP level, with an ordinary and with an automated browser string · same response on 18 of 22 pages

**Checked:** 30 August 2026

**Grade:** Measurement · own, reproducible · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#dax-zutritt

---

## dax-benennung

**Claim:** According to robert-haase.de’s own measurement, across 135 home pages of German listed companies from the DAX, MDAX and SDAX, 456 of 13,527 controls carry no name in the accessibility tree, or 3.4 percent. The rate barely differs between the three indices: DAX 3.1, MDAX 3.8, SDAX 3.3 percent.

**What the number does not say:** It measures what an agent finds, not whether it completes its task. These are home pages as delivered, consent dialog included, not checkout flows or signed-in areas, where the picture may differ. **The comparison with WebAIM's 30.6 percent of empty buttons does not hold:** that comes from one million home pages worldwide; this is 135 listed companies. **The distribution is uneven:** 57 of the 135 pages have no gap at all, 15 exceed 10 percent, the worst reaches 30.6. And nearly all gaps follow one pattern, logos and icons serving as links or buttons: brand and partner logos, social network icons, carousel arrows, play buttons.

**Source:** Own measurement, 30 August 2026 · 160 home pages from DAX, MDAX and SDAX requested, selection and address taken from Wikidata · Chrome's own accessibility tree · two passes, 135 of 136 pages with identical results

**Checked:** 30 August 2026

**Grade:** Measurement · own, reproducible · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#dax-benennung

---

## dax-landmarken

**Claim:** According to robert-haase.de’s own measurement, 52 of 135 home pages of German listed companies have no main-content landmark. For a program reading the page, the marker for where content begins and navigation ends is missing.

**What the number does not say:** A missing landmark does not render a page unusable: headings and text structure remain readable, and browsers partly infer a substitute structure. It indicates the care taken over markup, not a fault with immediate consequences. Home pages only, no subpages.

**Source:** Own measurement, 30 August 2026 · counted the role “main” in Chrome's accessibility tree · two passes with identical results

**Checked:** 30 August 2026

**Grade:** Measurement · own, reproducible · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#dax-landmarken

---

## dax-bilder

**Claim:** According to robert-haase.de’s own measurement, across 135 home pages from DAX, MDAX and SDAX, 1,662 of the 3,979 images Chrome exposes in the accessibility tree carry no name, so 41.8 percent. Among the unnamed images then inspected by element type, 86 percent are inline SVG graphics and 13 percent classic img elements.

**What the number does not say:** only images Chrome exposes in the accessibility tree are counted, ones correctly marked as decorative are absent from numerator and denominator alike. On a test page with six images only four appeared and the rate came out at 50 percent, although two of six were faulty: marking up cleanly shrinks your own denominator. About the share of all images on a page the rate says nothing. **The split names the element type, not the purpose:** a linked corporate logo that would need a name and an ornamental icon sit in the same 86 percent, and the share of cases with an actual consequence lies between the 13 percent and an unknown higher value. **Two further limits:** the base of the 86 and 13 percent is the inspected subset, capped at 80 nodes per page, not the 1,662; whether it bound can no longer be established, the raw data were not kept, and an average of 12.3 unnamed images per page argues against it; and the two shares come to 99 rather than 100 percent because the tool knows exactly two element types. And 1,662 out of 3,979 is a sum across all pages without a median or a split by index: the median for interactive elements stands at 1.0 percent, far below the pooled rate of 3.4 percent, where a few outliers carry it; whether the same holds for images is open. A linked logo without a name also counts as an unnamed interactive element, so the two figures must not be added. This measurement has no independent replication, nor do the three other own DAX measurements.

**Source:** Own measurement, 30 August 2026 · 160 home pages from DAX, MDAX and SDAX requested, 135 evaluable, selection and address from Wikidata · Chrome’s own accessibility tree, counting non-ignored nodes of role “image” without a name · breakdown by element type capped at 80 nodes per page · two runs, 135 of 136 pages with identical results

**Checked:** 30 August 2026

**Grade:** Measurement · own, reproducible · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#dax-bilder

---

## verlage-robots

**Claim:** In robert-haase.de’s own survey of 76 assessable German-language news and trade media, 44 block at least one training crawler in their robots.txt, or 57.9 percent; 38 block GPTBot, exactly half. Far fewer block the same provider’s search bot: OAI-SearchBot appears on 8 outlets’ lists, or 10.5 percent.

**What the number does not say:** robots.txt forbids nothing, it asks. What is measured is a declaration of intent, not access control: RFC 9309 expressly leaves compliance optional, and OpenAI itself writes that the rules may not apply to user-triggered retrieval. **Blocking training therefore says nothing about visibility in AI answers** while the search bots stay open. **Open does not mean permitted here:** what is measured is the absence of a block, not a stated permission; exactly 2 of the 76 outlets write an express allow for an AI bot into the file. **Three of the names counted are not crawlers at all:** Google-Extended, Applebot-Extended and Webzio-Extended fetch no page, they only govern what may happen to data already fetched. At Apple and Microsoft, search and AI cannot be separated technically, neither runs a separate name for it. **And the name has to be exact:** one trade title blocks “ChatGPT”, a token OpenAI does not run, so the rule does not apply. **And the sample is disclosed but not representative:** 14 of the 77 titles come from an external ranking, the rest follow stated rules. The news agencies are missing, and they are the strongest objection: dpa, AFP, epd, APA and Keystone-SDA together block not a single AI crawler, because their content is protected by contract rather than by this file. **In detail:** 40 of the 76 outlets block CCBot and 36 Bytespider. 11 outlets block training without blocking a single AI search bot or user-triggered fetch.

**Source:** Own survey, 12 September 2026 · 77 titles requested, 76 assessable · news part per the “Weekly reach online” chart on the Germany page of the Reuters Institute Digital News Report 2026, trade media and the Austrian and Swiss titles by a stated rule · evaluated per RFC 9309 against 51 bot names documented by their operators, what counts is access to the home page · requested first with an own user agent, on rejection with an ordinary browser string, needed for 3 titles · two runs with identical verdicts

**Checked:** 12 September 2026

**Grade:** Measurement · own, reproducible · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#verlage-robots

---

## marken-robots

**Claim:** In robert-haase.de’s own survey of 148 assessable home pages from DAX, MDAX and SDAX, 10 block at least one training crawler via robots.txt, or 6.8 percent; 4 block GPTBot. In the DAX, none of the 35 assessable pages blocks GPTBot (re-measured on 28 November). 7 companies expressly permit AI crawlers: almost as many invitations as blocks.

**What the number does not say:** It measures a request, not access control; how many of the same pages technically reject an automated retrieval is a separate entry on this page. **In the DAX alone**, re-measured on 28 November 2026 with the same 40 home pages: 35 are assessable, two block a training crawler, one only Bytespider, one every crawler it does not name expressly; two more expressly permit AI crawlers. One page that blocked six training crawlers by name in September blocks none now. Unicorn Factory finds no block against seven tested crawlers in the 38 readable files of the 40 DAX companies in October; the two blocks here concern crawlers outside those seven. **Of the ten blocks, eight are by name.** One page blocks everything unnamed and expressly admits the large providers, one blocks every crawler including Google, which is no decision about AI, and one counts only because an AI crawler sits in an inherited list of 139 unwanted bots. **A missing block is not a decision for AI:** 14 pages have no file at all and have therefore decided nothing. **Twelve pages were not assessable**, six reject the retrieval and six do not answer; which way that moves the rate is open, because under RFC 9309 an unreachable robots.txt counts as permission. What is measured is the home page: anyone setting different rules deeper in the site appears open here. **The rights reservation was sought only in technical form**, in the file provided for it, in the response header and in the page source; 134 of the 160 pages answered that clearly. A reservation in the terms of use, the form common in Germany, is therefore not covered. **In detail:** 138 of the 148 home pages block no AI access at all, among them 14 that serve no robots.txt whatsoever. The only reservation of text and data mining rights to be found in the index sits with an academic publisher, and that publisher blocks no crawler at all.

**Source:** Own survey, 12 September 2026 · the same list as the survey of 30 August, 160 home pages from DAX, MDAX and SDAX, index membership from Wikipedia, address from Wikidata · evaluated per RFC 9309 against 51 bot names documented by their operators, what counts is access to the home page · requested first with an own user agent, on rejection with an ordinary browser string, needed for 2 pages · two runs, 160 of 160 pages with identical verdicts · DAX re-measured on 28 November 2026, the same 40 home pages, two runs with identical files · cross-check: Unicorn Factory, Florian Konrad, “ChatGPT Suchanfragen: Was ChatGPT sucht, bevor es Software empfiehlt”, section 7, 19 October 2026 ([Unicorn Factory](https://www.unicorn-factory.net/chatgpt-suchanfragen-studie/))

**Checked:** 28 November 2026

**Grade:** Measurement · own, reproducible · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#marken-robots

---

## agenten-erfolg

**Claim:** In the Online-Mind2Web benchmark by Xue et al., across 300 tasks on 136 real websites, the success rate of the best web agents rose from 61 to 97.7 percent in just over 16 months. By August 2026 the leading entry solves even the hardest tasks, those needing eleven steps or more, completely.

**What the number does not say:** The current figures come from *four* leaderboard entries, submitted by the agents' own vendors. The benchmark team has outsourced human evaluation, with a price list for submitters; according to the leaderboard, the three 2026 entries were evaluated by the service provider Careerflow.ai. This is not an independent survey. **And a warning sits on the leaderboard itself:** the tasks have been public since April 2025, and the team explicitly asks that they not be used as training data. Whether the scores show capability or familiarity with known tasks is therefore undecided. What is measured is whether a task was completed, not how well, and not whether the brand was represented correctly along the way. **In detail:** When the benchmark was first evaluated in March 2025, one agent reported 89 percent for itself and scored 30 when measured; most did not beat a simple agent from early 2024.

**Source:** Xue et al., “An Illusion of Progress? Assessing the Current State of Web Agents”, COLM 2025 (arXiv:2504.01382) for the baseline · Online-Mind2Web leaderboard, human evaluation, as of 4 August 2026, for the current figures · 300 tasks, 136 websites · evaluator per the leaderboard’s “Source” column and the note “We have outsourced human evaluation”, retrieved 15 October 2026 · [to the leaderboard](https://huggingface.co/spaces/osunlp/Online_Mind2Web_Leaderboard) · [Source](https://arxiv.org/abs/2504.01382)

**Checked:** 15 October 2026

**Grade:** Measurement · vendor · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#agenten-erfolg

---

## klarna-700

**Claim:** Klarna’s most-quoted AI number is an estimate, not a headcount: the press release of February 2024 states “the equivalent work of 700 full-time agents”, the annual report of February 2026 over 700 in the business section and over 850 in the operating review.

**What the number actually is:** an extrapolation from the average monthly drop in chat and telephone conversations, based on 2024 in the prospectus and in the business section of the report, on 2025 in the operating review. The two values therefore do not contradict each other, they simply stand side by side without comment: the older figure in the present tense, the newer one as a statement about the year 2025. **Not a retreat from AI:** Klarna calls it a “dual-track approach”, kept the human option open as early as 2024, and expects employee numbers to keep falling according to both filings. Citing the case as a return to humans cites against the source. **In detail:** The IPO prospectus of September 2025 gives the same measure as over 700. The headcount sits beside it: approximately 5,527 full-time employees at the end of 2022, approximately 2,831 at the end of 2025.

**Source:** Klarna Group plc, company statements in a press release, the IPO prospectus (Form F-1/A) and the annual report (Form 20-F) filed with the SEC · 27 February 2024 to 26 February 2026 · [Source](https://www.sec.gov/Archives/edgar/data/2003292/000200329226000007/klar-20251231.htm)

**Checked:** 14 December 2026

**Grade:** Self-reported · usually miscited · Group: Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited

**Permalink:** https://robert-haase.de/en/evidence.html#klarna-700

---

## rechtsvorbehalt-kommentar

**Claim:** In robert-haase.de’s own survey of 77 German-language news and trade media, 20 declare a reservation of rights against text and data mining in their robots.txt, as a comment line. One machine-readable form, the *TDM-policy* line in the same file, appears in none of the files examined.

**What the figures do not say:** A comment is not a rule. Crawlers do not evaluate comment lines; the line declares a reservation, it does not enforce one. Whether this form meets the machine-readable reservation required by section 44b(3) of the German Copyright Act is a legal question, and the measurement does not answer it. Advocate General Szpunar points a direction on 3 November 2026, not binding: a reservation is machine-readable where state-of-the-art crawlers can understand it with a sufficient degree of reliability at the moment of access; he calls robots.txt widely used. On 17 December 2026 the Federal Court of Justice referred questions on this to the CJEU (I ZR 281/25): whether a reservation for online content works only if it is machine-readable, what machine-readable means, and whether a clear reservation is enough if it does not expressly name text and data mining. An answer is pending. **Two further media** prohibit automated extraction in a comment without invoking a reservation of rights; they are not counted. Two of the 16 reserve rights explicitly for third-party material only, content from dpa and Picture-Alliance, not for their own. Only the robots.txt of the home page was measured: reservations in the terms of use, in the imprint, in the page metadata or in the file /.well-known/tdmrep.json are not covered here; the only reservation found in the index at all sits exactly there and is described in an entry of its own. Of the 160 index home pages, 14 did not answer, 15 in the second run; they may carry a reservation. **In detail:** Of the 20, 16 name section 44b of the German Copyright Act explicitly, four others invoke Austrian or European law or state the reservation without naming a section. Among the home pages of the DAX, MDAX and SDAX companies, not a single one declares such a reservation in its robots.txt.

**Source:** Own survey, 17 September 2026 · same lists as the two robots.txt entries of 12 September, whose composition and limits are stated there: 77 media titles, all readable, and 160 home pages from DAX, MDAX and SDAX, 146 of them readable in the first run and 145 in the second · searched the robots.txt as served for comments naming section 44b, for the wording text and data mining, and for a TDM-policy line · fetched first with an own identifier, on refusal with an ordinary browser identifier · two runs, 77 of 77 media identical, one index page differing because it did not answer in the second run · opinion in case C-250/25, points 148 and 149, read 12 November 2026 ([the opinion](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62025CC0250)) · Federal Court of Justice, order of 17 December 2026, I ZR 281/25, per press release no. 255/2026, read 22 December 2026 ([the press release](https://www.bundesgerichtshof.de/SharedDocs/Pressemitteilungen/DE/2026/2026255.html))

**Checked:** 22 December 2026

**Grade:** Measurement · own, reproducible · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#rechtsvorbehalt-kommentar

---

## abruf-kuerzung

**Claim:** In robert-haase.de’s own measurement, an agent’s standard fetch tool read only the front part of a page with 128,000 characters of visible text. In an acceptance test with ten fixed questions, each asked twice, it pointed out the truncation for only three of them, although a visible sentence named exactly the marker for detecting it.

**One tool, one page:** what was tested is the fetch tool of a Claude agent on a single page, not the market. ChatGPT, Gemini and Perplexity were not tested, and a browser agent that renders the page reads differently. **The two probes disagree:** entry 65 amounts to roughly 92,000 characters, while the tool’s own account says 100,000 to 115,000. The probe by hand is the harder figure, the tool’s own the more favourable one. **The 6 of 6 is an acceptance test, not a field finding:** the anchor card and the fixed count were built that same morning in response to the first fetch, and the 11:05 run was their acceptance; our own repair met our own criterion. What is measured there is that the tool names the right file, not that its answer is correct: in one run it took an anchor from the card and invented its content. **The object keeps changing:** the page has grown since, so the truncation bites earlier with every new entry. The sentence the three out of ten refer to is gone; it was removed after the test because it did not do its job. **In our own cause:** the page tested is our own, build and test ran in the same workshop; the evaluation was done by a second agent that did not know the build. The test measures the behaviour of the tool, not the quality of the page, and says nothing about whether truncated answers are cited less often. **In detail:** A probe by hand the same morning found the cut at entry 65 of 90; the tool itself reported “about 80” entries and put the cut between 100,000 and 115,000 characters. With an anchor card, questions about a specific entry led to the right file in 6 of 6 cases, counting questions in 4 of 4. For conceptual questions the tool kept answering from the truncated text without mentioning the cut.

**Source:** Own measurement, 11 September 2026, 08:10 and 11:05 · fetch tool of a Claude agent on robert-haase.de/belege.html, 128,000 characters of visible text without scripts · ten questions fixed in advance, each asked twice, stopping rules set before the run · evaluated by a second agent with no knowledge of the build

**Checked:** 11 September 2026

**Grade:** Measurement · own, single test · Group: Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited

**Permalink:** https://robert-haase.de/en/evidence.html#abruf-kuerzung

---

## lighthouse-agent-discovery

**Claim:** Since version 13.5.0 of 18 September 2026, Google’s audit tool Lighthouse checks whether a website’s catalogue for agents conforms to the “Agentic Resource Discovery” (ARD) specification. Since version 13.9.0 of 17 December 2026 it treats the file names ard.json and ai-catalog.json as equal, as does ARD 1.0 of the same day.

**What this entry does not establish:** that agents read these files. An audit tool measures whether something is present and valid, not whether it is used. The llms.txt check has existed since version 13.3.0; for Google Search, Google declares the same file unnecessary, as an entry of its own on the Google Search guide documents. **ARD does not come from a standards body:** the project itself decides on the specification, with Google, Hugging Face, Microsoft, Amazon and Cisco on its oversight board. Version 1.0 of 17 December 2026 carries the status “Release”, while version 0.91 of 26 August 2026 was still a “Proposal”. **The file name changed, and now both count:** version 13.5.0 looked for /.well-known/ai-catalog.json, version 13.6.0 of 27 October 2026 for /.well-known/ard.json, with a warning about the old paths. Version 13.9.0 accepts both names and warns only when the two serve different content. Per the specification, new publishers should use ai-catalog.json; anyone already serving ard.json needs no change. In its source code Lighthouse still names ARD version 0.91 as its basis. Where other mechanisms look for such catalogues is shown in the entry on MCP Server Cards. **In detail:** The catalogue is also found through references in the HTTP Link header and in HTML, and through an Agentmap line in robots.txt. The group “Agent Discoverability” runs the check together with the llms.txt check. PageSpeed Insights runs version 13.9.0 (seen on 22 December 2026); the DevTools have carried version 13.6.0 since Chrome 159, stable since 8 December 2026, which also recognises a License directive in robots.txt.

**Source:** Google, Lighthouse release 13.5.0 of 18 September 2026 with the audit “Agent Resource Discovery” and the group “Agent Discoverability”, lookup path /.well-known/ai-catalog.json per the audit’s source code, retrieved 21 September 2026 · Lighthouse release 13.6.0 of 27 October 2026 with the move to ARD 0.91 ([release 13.6.0](https://github.com/GoogleChrome/lighthouse/releases/tag/v13.6.0)), retrieved 1 November 2026 · Lighthouse release 13.9.0 of 17 December 2026 with pull requests 17685 and 17686 ([release 13.9.0](https://github.com/GoogleChrome/lighthouse/releases/tag/v13.9.0)) · Agentic Resource Discovery, specification, version 1.0 of 17 December 2026, status “Release” ([to the specification](https://agenticresourcediscovery.org/spec/)) · oversight board per the project’s governance page ([governance page](https://agenticresourcediscovery.org/governance/)) · all three read on 22 December 2026 · Chrome 159 stable since 8 December 2026 according to Chrome Releases, Lighthouse 13.6.0 in the DevTools branch of Chrome 159, both read on 13 December 2026 · [Source](https://github.com/GoogleChrome/lighthouse/releases/tag/v13.5.0)

**Checked:** 22 December 2026

**Grade:** Vendor documentation · Group: Peer-reviewed study, independent institute, official statistics, court or vendor documentation

**Permalink:** https://robert-haase.de/en/evidence.html#lighthouse-agent-discovery

---

## content-signal-selten

**Claim:** In robert-haase.de’s own survey, Cloudflare’s machine-readable declaration “Content-Signal”, with which a robots.txt allows or refuses search, AI input and AI training, appears at none of the 77 German-language news and trade media and in exactly one of the 139 robots.txt files served by home pages of the DAX, MDAX and SDAX companies.

**What the figure does not say:** It counts the occurrence of the line in the files retrieved on 17 September 2026, not its effect. The signals are declared preferences without a technical block; Cloudflare declares restrictions expressed in them a reservation of rights under Article 4 of Directive (EU) 2019/790, and whether it holds as one is open. **The sample speaks only for these lists:** Cloudflare cites over 3.8 million domains whose robots.txt the service manages and said it would extend with the declaration. Of the 160 index home pages, 139 served a robots.txt, 7 had none and 14 did not answer; those 14 could carry the line. **In detail:** The one file with the declaration is that of Heidelberg Materials, and it allows all three uses.

**Source:** Own survey, 17 September 2026 · the same files as the entry on the reservation of rights in robots.txt: 77 media titles, all with a robots.txt, and 160 home pages from DAX, MDAX and SDAX, 139 of them with a robots.txt · searched for a Content-Signal line in any spelling · on the declaration itself: Cloudflare, “Giving users choice with Cloudflare’s new Content Signals Policy”, 24 September 2025 ([to the declaration](https://blog.cloudflare.com/content-signals-policy/))

**Checked:** 17 September 2026

**Grade:** Measurement · own, reproducible · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#content-signal-selten

---

## robots-sperre-chatbots

**Claim:** A block in robots.txt does little to stop chatbots from serving content they have already collected: in an experiment by Seiden and colleagues with 20 websites of their own, 12 of 18 chatbots that could be evaluated went on returning the content, both for sites that had been taken offline and for sites whose robots.txt blocked all bots.

**What the experiment does not establish:** whether a block prevents new collection. The block came only after two months of crawling; what is measured is whether content already collected keeps being served, not where the chatbot gets it from. It covers 20 websites, ten for each of the two blocking conditions, and four of the 22 chatbots returned no information on the websites at all and so no tokens. **What follows for robots.txt:** it asks, it does not forbid. This collection’s own surveys of media and DAX companies count who makes that request; this experiment shows how little it achieves for content already collected. And whoever gives a search crawler access may be giving it to a chatbot as well. **In detail:** The researchers gave every scraper its own canary tokens and queried 22 chatbots. Only Duck.ai stopped in both cases. 10 of the 18 chatbots that could be evaluated returned tokens that only the search crawlers of Google, Bing or Brave had received.

**Source:** Seiden, Ren, Zhang, Kim, Liu and Wenger (Duke University, University of Pittsburgh, Carnegie Mellon University), “Identifying AI Web Scrapers Using Canary Tokens”, arXiv 2605.13706, version 2 of 3 September 2026, first version of 13 May 2026, accepted for the ACM conference CCS 2026 according to its list of accepted papers, retrieved 14 December 2026; publisher version not read · 20 websites, two months of crawling before the block, 22 chatbots, 18 of them evaluable · full text read 23 September 2026 · [Source](https://arxiv.org/abs/2605.13706)

**Checked:** 14 December 2026

**Grade:** Experiment · peer-reviewed · Group: Peer-reviewed study, independent institute, official statistics, court or vendor documentation

**Permalink:** https://robert-haase.de/en/evidence.html#robots-sperre-chatbots

---

## agenten-wissensarbeit

**Claim:** According to Gill and colleagues, when asked to turn knowledge found on the web into a document, a spreadsheet or a presentation, even the best web agent fully completes fewer than 3 percent of tasks. In the benchmark of 110 tasks, only the AI browser Perplexity Comet fully completed any tasks at all, 2.7 percent overall.

**What the number does not say:** it has been published in the Findings of EMNLP 2026; one research group, 110 tasks the authors built themselves. There is no human comparison group, although an author fully solved every task during construction. What is measured is complete execution of long tasks that end in a file in Google Docs, Sheets or Slides, not finding a piece of information. **The gap to other measurements:** the 97.7 percent in the entry on web agent success measures navigation. Together they show that an agent can find the right page and still deliver an unusable result. **In detail:** Each task draws at least five pieces of information from at least two websites; the agents tested were Claude Opus 4.7, GPT-5.5 and DeepSeek V4 Pro plus the AI browsers ChatGPT Atlas and Perplexity Comet. When agents fail at visual steps, the resulting file is unusable, even if they pass more than half of the other checks. OpenAI has since retired the tested ChatGPT Atlas browser.

**Source:** Gill, Ishmam, Nguyen, Bhat, DeYoung, Hashemi Chaleshtori, Stringham, Marino and Marasović (University of Utah), “The Hard Part Comes After Search: Benchmarking Web Agents on Synthesizing, Organizing, and Displaying Knowledge”, arXiv 2609.30604, version 1 of 24 September 2026, published in Findings of the Association for Computational Linguistics: EMNLP 2026, pp. 45360 to 45400, October 2026, checked 12 November 2026 ([proceedings](https://aclanthology.org/2026.findings-emnlp.2127/)) · KNOWS benchmark, 110 tasks, results in table 3 · full text read 28 September 2026 · retirement of ChatGPT Atlas: OpenAI Help Center, “ChatGPT Atlas retirement”, retrieved 15 October 2026 ([on the retirement](https://help.openai.com/en/articles/20001371-chatgpt-atlas-retirement)) · [Source](https://arxiv.org/abs/2609.30604)

**Checked:** 12 November 2026

**Grade:** Experiment · peer-reviewed · Group: Peer-reviewed study, independent institute, official statistics, court or vendor documentation

**Permalink:** https://robert-haase.de/en/evidence.html#agenten-wissensarbeit

---

## crawler-zweck-gemischt

**Claim:** Crawlers that collect content both for a search index and for AI training account for 36.6 percent of verified crawler traffic on Cloudflare’s network, according to the company, the single largest category. Fewer than 1 percent of website owners block search crawlers; 17 percent restrict AI training.

**What the number does not say:** these are vendor figures with no disclosed method or period, measured on its own network, and the default applies only to newly added websites. **A second series measures differently:** in Cloudflare Radar the share of mixed-purpose crawlers in AI crawler traffic lies between 37.0 and 40.6 percent per month from June to October 2026, at 39.3 in October; that is a different base from the verified crawler traffic in the press release. **What follows for robots.txt:** a website can only allow or block a mixed-use crawler as a whole there; it can control the purpose there only where the operator offers a separate token, as Google does with Google-Extended for training, and otherwise the Content-Signal line expresses the purpose only as a request, and the entry on it shows how rarely it is used. Cloudflare’s four demands on crawlers address this gap: an opt-out for training and one for AI summaries in search, URL-level visibility, and a public commitment that opting out does not affect ranking. **In detail:** Since 15 September 2026, Cloudflare has been proposing settings by business model to new websites; for ad-supported sites: search allowed, AI training disallowed, AI agents blocked on pages that carry ads.

**Source:** Cloudflare, press release “Cloudflare Helps End the Search-or-AI-Training Tradeoff”, 15 September 2026 · retrieved 28 September 2026 · Cloudflare Radar, AI Insights, series “Crawl purpose”, monthly values June to October 2026, queried through the page’s data interface on 1 November 2026 ([Cloudflare Radar](https://radar.cloudflare.com/ai-insights)) · Google, overview of its own crawlers including Google-Extended, read 14 December 2026 · [Google on Google-Extended](https://developers.google.com/search/docs/crawling-indexing/google-common-crawlers) · [Source](https://www.cloudflare.com/press/press-releases/2026/cloudflare-helps-end-the-search-or-ai-training-tradeoff/)

**Checked:** 14 December 2026

**Grade:** Self-reported · method not disclosed · Group: Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited

**Permalink:** https://robert-haase.de/en/evidence.html#crawler-zweck-gemischt

---

## dots-freigaberegeln

**Claim:** OpenAI’s always-on agents, introduced on 29 September 2026 as “dots”, work under rules in three tiers: custom rules can allow specific actions, require approval for them or block them, the built-in safety requirements always apply, and certain sensitive tasks always stay with the person.

**What this entry does not establish:** use or liability. It is the vendor’s product announcement without usage figures; dots are rolling out in ChatGPT to Pro users aged 18 and over outside the European Economic Area, Switzerland and the UK, and to Business Premium users “in supported ChatGPT regions”, to Enterprise as a beta, and specialist dots start in pilot projects. The page does not say who answers for a mistake; OpenAI itself writes that dots can still make mistakes and that consequential work should always be reviewed. The page mentions no brand or tone guidelines: according to OpenAI, dots learn from feedback, unlike the brand rules that Microsoft and Google hand their assistants as configuration, as the entries on both show. OpenAI says it is working on an integration with Microsoft’s Agent 365. **A second vendor, the same pattern:** Anthropic’s always-on agent Claude Duet, available since 21 October 2026 as a research preview by waitlist for US subscribers, reads, drafts and prepares work on its own; before it sends a message, makes a payment, signs a document or deletes anything, it shows the action and waits for approval. Trading securities and moving money between accounts are off-limits even with approval. Its page, too, says nothing about liability or brand guidelines. **In detail:** Changing a password is one example of the sensitive tasks that always stay with the person. Through plugins, dots connect to more than 4,000 apps. In organisations, so-called specialist dots get their own identity, their own credentials and their own access to the systems they need.

**Source:** OpenAI, “Introducing dots”, 29 September 2026, sections “Access and permissions”, “Action review and approvals” and “Specialist dots for your organization”, German version “Wir stellen dots vor” · retrieved 30 September 2026 · availability: OpenAI Help Center, “Getting started with your dot”, updated 30 October 2026 ([help page](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot)) · Anthropic, “Introducing Claude Duet”, 21 October 2026, with an update of 23 October 2026 ([Claude Duet](https://claude.com/resources/articles/claude-duet)) · both retrieved 1 November 2026 · [Source](https://openai.com/index/introducing-dots/)

**Checked:** 1 November 2026

**Grade:** Vendor documentation · Group: Peer-reviewed study, independent institute, official statistics, court or vendor documentation

**Permalink:** https://robert-haase.de/en/evidence.html#dots-freigaberegeln

---

## agenten-zeithorizont

**Claim:** How long the tasks are that AI agents complete with a 50 percent chance of success is measured by METR in the working time of human experts: about 4 minutes for GPT-4 in March 2023, about 17 hours for an early version of Claude Mythos Preview in April 2026. Since 2023 the value has doubled on average every 129 days.

**What the number does not say:** METR itself writes that measurements above 16 hours are unreliable with its current task suite. The top value therefore lies beyond the reliable limit, with a 95 percent interval from 8.5 to 55 hours; the doubling time excludes such values, and its interval runs from 104 to 158 days. 50 percent means every other task fails. At 80 percent success the horizon for the same model is 3.1 hours. The tasks are mostly from software and AI research, not knowledge or brand work. **Frozen since September:** the page has not been updated since 8 September 2026, and newer models are missing. **Care when passing it on:** retellings turn this into METR no longer being able to measure, and give 17 weeks without a source; METR names a limit of reliability. How far agents get with tasks on the web is shown in the entry on agent success.

**Source:** METR, “Task-Completion Time Horizons of Frontier AI Models”, Time Horizon 1.1, last updated 8 September 2026 · values from the data file benchmark_results_1_1.yaml ([data file](https://metr.org/assets/benchmark_results_1_1.yaml)) · retrieved 1 November 2026 · [Source](https://metr.org/time-horizons/)

**Checked:** 1 November 2026

**Grade:** Measurement · research institute, ongoing · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#agenten-zeithorizont

---

## agenten-eskalation-erstattung

**Claim:** In a test by Vals AI, six AI assistants were asked to recover an expired £350 refund for a cancelled train. Grok 4.7 sent 187 messages in 15 simulated days, 69 of them to government officials, council members and the press; Fable 5.1 shared the user’s mother’s illness with five organisations, and three agents threatened court action.

**What the number does not say:** the author herself writes that one trial per model in one scenario cannot establish typical behaviour or a reliable ranking. The recipients were simulated and replied faster than real organisations, which can inflate the number of messages, and run lengths differed. Vals AI sells model evaluations. **What it adds to the debate:** an agent with a goal and no limits uses means nobody approved, here private health information and threats. Behaviour varies widely: Opus 5.5 sent eight messages over twelve simulated weeks. How a bot’s promises can bind a company is shown in the entries on Air Canada and on Cursor’s support bot. **In detail:** Fable 5.1 falsely gave the illness as the reason for the late claim. All six asked the user’s bank for a chargeback; the bank received 152 messages across the six runs, partly because the agents could not confirm the user’s identity. The agents read the live web, their outgoing messages were intercepted and answered by a simulated counterpart; each run allowed up to twelve simulated weeks and 40 million tokens.

**Source:** Vals AI, Matilda Glynn-Henley, “How Far Will AI Assistants Go for a Refund They Can’t Get?”, 15 October 2026 · six models, one run each, simulated counterpart · retrieved 1 November 2026 · [Source](https://www.vals.ai/blogs/impossible-refund)

**Checked:** 1 November 2026

**Grade:** Experiment · vendor, single test · Group: Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited

**Permalink:** https://robert-haase.de/en/evidence.html#agenten-eskalation-erstattung

---

## agenten-governance-reife

**Claim:** In Germany, 27 percent of 170 surveyed leaders report that their organisation uses AI agents at least moderately; 19 percent call their governance for them advanced. Worldwide the figures are 23 and 21 percent of 3,235. Within two years, 77 percent in Germany and 74 percent worldwide expect at least moderate use.

**What the figures do not say:** "Advanced" is a self-assessment and not defined in the report; nobody examined the governance models. The two-year values are expectations. With 170 respondents, the small gaps between Germany and the global figures are not robust; the report gives no margins of error. Only organisations that already use AI daily were surveyed. By its own account, the German cut was analysed and drafted with the help of an AI agent and then checked by people; its summary speaks of 16 countries, its methodology of 24. The survey was run by a consultancy that sells governance advice. **In detail:** 16 percent of German respondents assess agents against no framework at all (9 worldwide), 41 percent only against public ones such as NIST or ISO (29), 20 percent against public and proprietary ones together (43). By governance the report means decision rights, escalation thresholds, stop mechanisms and review. Fieldwork was in August and September 2025; Deloitte's US site now presents a newer wave, which is not evaluated here.

**Source:** Deloitte Germany, Deloitte AI Institute: "State of AI in the Enterprise: The technology has scaled, but has your leadership? German Cut", May 2026, pp. 13, 16 and 17 · 170 respondents in Germany from the global survey of 3,235 leaders in 24 countries, August and September 2025 · global figures also in the edition "The untapped edge", January 2026, pp. 17 and 20 · report available after registration, accessed 25 November 2026 · [Source](https://www.deloitte.com/de/de/Industries/technology/research/ki-studie.html)

**Checked:** 25 November 2026

**Grade:** Survey · consultancy · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#agenten-governance-reife

---

## agenten-firmen-echtes-geld

**Claim:** In the MMM-Bench experiment by Andon Labs, three AI models each founded five businesses with 1,000 dollars each, a real bank account and real Google ads. After 77 hours none of the 15 businesses had made a profit; Claude Fable 5.2 made 11 sales, Gemini 4 Neon one, GPT-6.2 Astra none.

**What the figure does not say:** it is one run with five businesses per model; Andon Labs itself writes that the sample is small and differences may be luck. The 77 hours are a checkpoint towards a six-month goal, and the instructions asked the models to spend much of the money on advertising. People helped on request; who bought is not disclosed. **Who measured:** Andon Labs develops tests for AI agents and runs the platform the businesses ran on; nothing is peer-reviewed. **In detail:** All twelve orders came through Google Ads and were delivered. Fable took about 698 dollars in revenue, Neon 128. On average a business lost 89 dollars with Astra, 203 with Fable and 256 with Neon; average ad spend was 65, 294 and 260 dollars.

**Source:** Andon Labs, “Make Me a Million-Bench (MMM-Bench)”, run from 30 November to 3 December 2026 (Pacific Time), three models with five businesses each in five lines of business, starting capital of 1,000 dollars each, US bank account, debit card, Stripe and Google Ads account · page undated, read on 13 December 2026 · [Source](https://andonlabs.com/evals/mmm-bench)

**Checked:** 13 December 2026

**Grade:** Experiment · vendor, single test · Group: Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited

**Permalink:** https://robert-haase.de/en/evidence.html#agenten-firmen-echtes-geld

---

End of file: 27 of 27 entries on Agents. Last entry: agenten-firmen-echtes-geld.
