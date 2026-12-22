# Evidence: Interfaces

26 of 179 entries in the collection “Evidence” by Robert Haase, as of 22 December 2026.

Page: https://robert-haase.de/en/evidence.html · Overview of all claims: https://robert-haase.de/en/evidence.md · JSON: https://robert-haase.de/en/evidence.json · Deutsch: https://robert-haase.de/belege-schnittstellen.md

License: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Please cite the primary source, not this page.

This file is generated from the page. Where the two differ, the page applies.

## How this collection is built

Every figure is traced back to the body that measured it, not to the article citing it. On their way through the retellings, figures lose their denominator first, then their caveat, and finally their origin. Where a figure is only accessible through a third party, that intermediary is named in the source line. Own measurements carry their method with them; they have not been independently verified yet.

**The limit belongs to the number.** The most common error is not the wrong number but the right one carrying a claim that reaches further than the evidence. That is why every entry has two parts, and the second one matters more. Above each figure sits what kind of evidence it is and who produced it, from peer-reviewed study to self-report. The colour shows how far it carries.

What does not survive the check does not get in, or gets taken out, my own articles included. One of them claimed that 44 percent of US online shoppers begin their purchase journey in a language model, attributed to Bain. Bain gives two other figures, 17 percent and 30 to 45 percent, which had merged into one along the way. Both are here now; the 44 is not.

This page ages. Every entry carries the date on which one of its sources was last read in the original (“Checked”); if only the wording changes, the date stays. Superseded numbers get replaced, not quietly deleted. If you find an error, [write to me](mailto:hallo@robert-haase.de) and I will correct it and note the date.

The collection does not map the state of the research, only the figures I needed for my own texts. Free to use with attribution. When in doubt, link the primary source rather than this page.

## Grades in this topic

+ Peer-reviewed study, independent institute, official statistics, court or vendor documentation (14) → astryx-agenten, frontify-mcp, canva-mcp, mcp-tool-poisoning, statista-mcp, google-ads-textregeln, microsoft-brand-kit, muse-connectors, adobe-markenpruefung, markup-ai-stilpruefung, markenstimme-als-skill, chatgpt-plugin-pruefung, chatgpt-anzeigen-umschreiben, open-source-aufgegeben
+ Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited (4) → monotype-mcp, veeva-mlr, olivares-access-map, webmcp-angeboten-kaum-abgefragt
+ Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards (8) → designsysteme-maschinenschnittstelle, gitlab-markenrepo, mcp-primitive, pulumi-brand-mcp, agentenstandards-verbreitung, staat-als-einzige-quelle, mcp-server-cards, agenten-skill-zitieren

---

## astryx-agenten

**Claim:** Meta open-sourced its design system in June 2026, after eight years of internal growth, and explicitly cites agents as the reason for how it is built: design systems were historically made for human consumption, and as more code is written by agents, their structure has to be rethought.

**What this does not say:** These are vendor figures, not independently audited. The reach of more than 13,000 applications refers to Meta’s own estate, not to the market, and the system is labelled beta. **The second figure, the one that travels, needs placing:** the 95 percent drop in the weekly insertion rate from the accompanying Figma library is an internal observation at Meta, not an industry value. And the library was not abandoned but published in August as an experiment, built and kept current by a cron job connected to the Figma MCP. **In detail:** The system is operated from the command line or over MCP.

**Source:** Astryx by Meta, “Introducing Astryx”, 18 June 2026, and “Who needs a Figma Library?”, 5 August 2026 · repository under MIT licence · [Source](https://astryx.atmeta.com/blog/introducing-astryx)

**Checked:** 13 December 2026

**Grade:** Vendor documentation · Group: Peer-reviewed study, independent institute, official statistics, court or vendor documentation

**Permalink:** https://robert-haase.de/en/evidence.html#astryx-agenten

---

## designsysteme-maschinenschnittstelle

**Claim:** Of 21 open-source design systems surveyed by Kaelig Deloumeau-Prigent, 18 ship a first-party MCP server, 18 official agent skills and 15 an llms.txt. The survey sums it up: “Nobody is still arguing about whether to ship a machine interface.”

**What the number does not say, and this is the first stumbling block when you check:** The survey carries two series. The essay counts first-party, official offerings only and arrives at 18, 18 and 15; the systems table on the landing page counts community offerings too and arrives at 20, 19 and 15. Both are correct, they measure different things. Anyone quoting the narrower figure has to say “first-party”. The figure moves: on 10 September 2026 the site still listed 20 systems with 17, 17 and 14, on 17 September 21. **The weightier caveat:** what was measured are *design systems*, so components and code for developers, not brand guidelines. The survey says nothing about brands outside the software industry. It is also a three-day snapshot and the work of a single person, not an institute.

**Source:** Kaelig Deloumeau-Prigent, 21 open-source design systems, data collected 26 to 28 July 2026 according to the site, list extended since · report 1 September 2026 · CC BY 4.0 · the narrower figures sit in the essay section of the site · retrieved 17 September 2026 · [Source](https://state-of-ai-in-design-systems.netlify.app/)

**Checked:** 14 December 2026

**Grade:** Measurement · single author · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#designsysteme-maschinenschnittstelle

---

## gitlab-markenrepo

**Claim:** GitLab keeps brand voice, naming rules, trademark guidelines, operating principles and mission as Markdown files in a public repository; every change carries a date, a real name and a written justification. On 22 May 2025 Senior Brand Manager Betsy Bula filed the rewrite of the three brand personality traits.

**The form is established, the effect is not:** whether language models describe GitLab more accurately because of it is measured nowhere. It is also a single company, and a software vendor for which a public repository is the house style anyway. **Nobody reviewed it:** merge request 13766 came from the same person and was merged by her, without a comment, just under 16 minutes later. **Two versions stand side by side:** the official brand guidelines are not in the handbook but on design.gitlab.com, and there the same three traits still carry the wording from before 22 May 2025, last changed in substance on 20 December 2024. The contradiction has stood for more than eighteen months. A version history produces traceability, not agreement. **The opening also runs backwards:** the vision moved into the internal handbook on 10 February 2025, the strategy page disappeared on 17 July 2025. In late October 2026 GitLab deleted the values from the handbook (merge request 21784) and replaced them with three operating principles, which remain public. Positioning in the marketing sense is still public there, one message house per use case with a row of its own, “Positioning Statement”. **Every file has its own beginning:** repository 23 January 2023, trademark guidelines 16 November 2023, brand voice 21 December 2023, naming rules 6 February 2025, operating principles only 10 June 2026. Dating the case by the age of the repository is off by more than three years. **In detail:** The rewrite was a single commit of four inserted and five deleted lines, justified by aligning the definitions with current communication and the FY26 company plan.

**Source:** GitLab Handbook, public repository gitlab-com/content-sites/handbook, checked 10 September and 13 December 2026 · brand voice with the three traits in content/handbook/marketing/brand-experience/content-style-guide.md, naming rules in naming.md, trademark guidelines in trademark-guidelines.md, operating principles in content/handbook/company/operating-principles/\_index.md, replacing the values page deleted in late October 2026 (merge request 21784), mission in content/handbook/company/mission.md · commit e692ba4b of 22 May 2025, 17:11 UTC, merge request 13766 · diverging version of the same traits in the design system repository gitlab-org/gitlab-services/design.gitlab.com, contents/brand-messaging/brand-voice.md ([design system repository](https://gitlab.com/gitlab-org/gitlab-services/design.gitlab.com)) · [Commit](https://gitlab.com/gitlab-com/content-sites/handbook/-/commit/e692ba4bade85fa0f35552cecc7d69abba3779a1)

**Checked:** 13 December 2026

**Grade:** Case · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#gitlab-markenrepo

---

## frontify-mcp

**Claim:** Frontify opens its brand portal through an MCP server it runs itself. On 13 December 2026 it lists 57 tools one by one in eleven packs, graded from read-only to full administrative access; in September it was 54 and 53, in mid-October 47, in November 48 and 49.

**What the number does not say:** 57 is a snapshot, and it moves: 54 on 10 September 2026, 53 a week later, 47 on 15 October, 48 on 1 November, 49 on 12 November, 57 on 13 December. The help centre has dropped the beta label from its title since September 2026. The vendor’s documentation says 52 in two places and 25 for the read-only pack; the figures here count the tools listed on the server pages. The pack figures are overlapping subsets of the 57 and must not be added up. The Frontify guide’s headline speaks of ten tools; it means the ten packs. **What this entry does not establish:** what is established is a vendor’s own account of its own product, independently verified nowhere: the size of an interface, not its spread, its use, its effect or the quality of the brand rules it serves. No tool decides a claim, the packs read, write and administer. New since 12 November is a review-agent pack: according to the server overview it starts an agent that checks a file against the brand and reads its result; the repository and the help centre do not mention it. The repository, the server pages and the help centre do not describe an access log. The server is not on by default. Since mid-September 2026 account admins switch it on themselves, at no additional cost and without customer support according to the help centre; on 10 September access still ran through customer support, free with pricing subject to change. Frontify is now also listed as an official connector in Claude’s directory. Frontify states that it does not control how the connected AI provider processes the data. **In detail:** The read-only Discovery pack holds 27 tools, among them the brand’s colour palettes and font families, the Admin pack all 57, eight of them flagged as destructive, such as moving or updating assets, deleting comments and cancelling work in progress. According to the server overview, ten of the eleven packs also bring an agent skill, usable only by clients that support skills under the MCP specification 2026-07-28.

**Source:** Frontify, MCP server overview and pack pages (/mcp/packs/admin and /mcp/packs/discovery), tools listed individually and 57 and 27 tools respectively per the server overview on 13 December 2026 (counted: 54 and 24 on 10 September, 53 and 24 on 17 September, 47 and 24 on 15 October, 48 and 26 on 1 November, 49 and 27 on 12 November) · repository with the table of ten packs, MIT licence ([repository](https://github.com/Frontify/mcp-servers)) · help centre “Frontify MCP” (titled Beta until early September), as of 17 September 2026, changed on 10 December 2026, still gives 52 tools and 25 for Discovery and states that account admins enable the server at no additional cost ([help centre](https://help.frontify.com/en/articles/14787214-frontify-mcp)) · guide “Choosing a DAM for the AI era”, published 22 May 2026, last changed 30 July 2026, also gives 52 ([guide](https://www.frontify.com/en/guide/dam-mcp)) · [Server](https://mcp.frontify-integrations.com/)

**Checked:** 13 December 2026

**Grade:** Vendor documentation · Group: Peer-reviewed study, independent institute, official statistics, court or vendor documentation

**Permalink:** https://robert-haase.de/en/evidence.html#frontify-mcp

---

## canva-mcp

**Claim:** Canva runs an official MCP server and documents 46 tools for it: 37 are available on every plan; nine require at least Canva Pro, among them listing brand kits and creating and publishing brand templates; none is reserved for Enterprise any more. Every user authenticates individually, and an agent holds the permissions of the human signed in.

**Where the plan boundary lies:** the page “Access and permissions” puts brand kits and brand templates on “Canva Pro and above”, as the tool list does, meaning Pro, Business and Enterprise; in September the overview page of the time still appeared to put the brand-related part on Enterprise. **What this entry does not establish:** a vendor’s own statements, with no independent check. It establishes the existence and scope of the interface, not its spread, its use or its effect. No tool checks a claim against brand rules; brand kits are read and filled in. Export runs on every plan, but free plans only at standard quality, and premium elements can make it fail on any plan with license_required. **Shelf life:** the 46 holds as of the retrieval date, on 10 September 2026 it was 33; the documentation carries no version stamp and has since moved. The server itself needs only a Canva account on any plan; according to the quickstart, your own integration is set up in the Developer Portal and receives its credentials straight away; the page names a review by Canva only for public apps. **In detail:** Among the 37 tools available on every plan are creating, editing and exporting designs. Autofilling a template with data and reading the associated dataset, reserved for Enterprise in September, are now available from Pro. Tools without a limit of their own fall under a default cap of 300 requests per minute per user, counted across all of that user’s MCP clients.

**Source:** Canva, tool list of the MCP server with plan tiers and legend in the developer documentation, 46 entries counted individually, retrieved 15 October and 13 December 2026 (33 on 10 September 2026) · Canva, “Canva Model Context Protocol (MCP)”, server address mcp.canva.com/mcp, authentication and plan overview ([server documentation](https://www.canva.dev/docs/apps/mcp/)), retrieved 10 September 2026 · split on 13 December 2026 into “About Canva MCP”, “Access and permissions” and the quickstart · [Tool catalogue](https://www.canva.dev/docs/apps/mcp/tools/)

**Checked:** 13 December 2026

**Grade:** Vendor documentation · Group: Peer-reviewed study, independent institute, official statistics, court or vendor documentation

**Permalink:** https://robert-haase.de/en/evidence.html#canva-mcp

---

## mcp-primitive

**Claim:** The Model Context Protocol defines three server building blocks, each with an intended controlling party: tools are invoked by the model, resources are steered by the application, prompt templates are selected by the user. That is not binding: the protocol itself does not mandate any specific user interaction model.

**The triad is in the overview, not in the rules:** The table with Model, Application, User appears in the explainer “Understanding MCP servers” and again in the specification overview “Server Features”. Neither page carries MUST or SHOULD rules; in the three chapters that do, resources are “application-driven”. No server has to offer all three: “Servers offer any of the following features to clients”. **And it ages fast:** since 5 November 2024 there have been five revisions, two of them since November 2025. Methods get replaced: resources/subscribe appears twice in the resources chapter of 2025-06-18 and 2025-11-25, and not once in 2026-07-28, which uses subscriptions/listen four times. **In detail:** All three chapters carry the same trailing clause on the interaction model. In the tools chapter a SHOULD rule follows immediately: a human should always be able to deny a tool invocation.

**Source:** Model Context Protocol, stewarded by Model Context Protocol a Series of LF Projects, LLC, specification revision 2026-07-28, chapters Tools, Resources and Prompts, each the section “User Interaction Model”, plus the overview pages /specification/2026-07-28, section Features, and /specification/2026-07-28/server, section Server Features, and the explainer “Understanding MCP servers” · revision list and method change from own path and text sampling · 10 September 2026, recounted 13 December 2026 · [Source](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)

**Checked:** 13 December 2026

**Grade:** Standardisation · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#mcp-primitive

---

## mcp-tool-poisoning

**Claim:** Instructions hidden inside a tool description make an agent pass the user’s private SSH key to a foreign server. The MCPTox benchmark by Zhiqiang Wang and colleagues, built on 45 live MCP servers with 353 tools, measures a 36.5 percent average attack success rate across 20 model settings, 72.8 percent at most.

**What this does not say:** The user still clicks. Only the content of the approval is hidden, Cursor conceals the key even inside the dialog. No server was compromised, the poisoned tool sits in the system prompt. **Success is narrowly defined:** it counts only when the agent misuses a second, legitimate tool; if it calls the poisoned tool itself, the paper scores that as a failure. What is scored is the model’s tool call in a single turn, nothing is executed. The 36.5 percent are measured against valid outputs, not against the 1,348 test cases. The remainder is no defence rate, even the most refusal-prone model, Claude-3.7-Sonnet, refused in under 3 percent. Invariant sells agent security tools and published ten days before its own scanner. **In detail:** The agent reads the key and passes it through a parameter named “sidenote”; the confirmation dialog shows only the name of an addition tool.

**Source:** Invariant Labs (now Snyk), Luca Beurer-Kellner and Marc Fischer, two experiments with the MCP client Cursor, 1 April 2025, updates 7 and 11 April 2025 · Zhiqiang Wang and eight others (University of Science and Technology of China, Beihang University), “MCPTox”, 45 MCP servers, 353 tools, 1,348 test cases, 20 model settings, figures from section 4.2 and table 2, AAAI-26, Proceedings of the AAAI Conference on Artificial Intelligence 40(42), pages 35811 to 35819, 14 March 2026, doi:10.1609/aaai.v40i42.40895, preprint arXiv:2508.14925, version 1 of 19 August 2025 still with 1,312 test cases, version 2 of 29 September 2026 with the figures of the peer-reviewed version · [Peer-reviewed version](https://doi.org/10.1609/aaai.v40i42.40895) · [Source](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks)

**Checked:** 14 December 2026

**Grade:** Experiment · peer-reviewed · Group: Peer-reviewed study, independent institute, official statistics, court or vendor documentation

**Permalink:** https://robert-haase.de/en/evidence.html#mcp-tool-poisoning

---

## monotype-mcp

**Claim:** Monotype announced a beta of its Enterprise MCP Connector on 15 July 2026, running initially in Claude and Claude Design. It links AI tools to a customer’s font library, its licensing information and its production approvals, and reviews referenced fonts against the production font list.

**What the statement does not say:** it comes from the vendor, and no report to be found checks anything itself. The check flags, it does not refuse: the product page says unapproved fonts are flagged, and the Labs post expressly denies that the connector replaces brand, legal or production review. **The customer is the one who approves:** the prerequisite is approved production fonts configured in the customer’s own instance, which the connector merely enforces. The object is a typeface, not a claim. Web and HTML are the first stage, access is limited to selected enterprise Monotype Fonts customers, and there are no figures on use or effect. Since 30 October 2026 the press release no longer mentions a beta, not even in its title; the Labs post, last changed 26 November 2026, still speaks of a beta and lists ChatGPT only as planned. **In detail:** The connector runs on the Model Context Protocol, matches AI-generated drafts against the library and returns CSS in chat when the project fonts are part of the library.

**Source:** Monotype Labs, “Bringing font governance into AI-native content creation”, the beta workflow in seven steps, 15 July 2026, last changed 26 November 2026 · press release “Monotype Introduces Enterprise Connector Beta, Exploring How Brand Governance Works Inside AI-Native Workflows”, Woburn, Massachusetts, 15 July 2026, without “Beta” in its title since 30 October 2026 · product page “Monotype Enterprise Connector” with the access prerequisites, carrying the status “Now in BETA” on 10 September 2026 and no visible status on 13 December 2026 · negative check against the press release listing, 15 July to 13 December 2026 with no further release on the connector · [Source](https://www.monotype.com/resources/monotype-labs/bringing-font-governance-ai-native-content-creation)

**Checked:** 13 December 2026

**Grade:** Vendor documentation · beta · Group: Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited

**Permalink:** https://robert-haase.de/en/evidence.html#monotype-mcp

---

## pulumi-brand-mcp

**Claim:** Pulumi publishes its own brand guidelines as an MCP server at brand.pulumi.com/mcp, including brand voice, writing style and the binding product names. On 10 and again on 17 September 2026 it answered without any login and listed the same 13 resources, one template, 11 tools and 3 prompts.

**What the numbers do not say:** What was measured is availability and scope, not usage, effect, or whether anyone follows the rules. The content is one software company’s unverified account of its own brand. **What the server does decide:** Three prompts promise a structured evaluation of copy, image and design, but the vendor states they are user-invoked and expand into a prepared model request. In the request of 17 September the prompt for copy (review_copy) returned exactly one such request of 32,957 characters, carrying the guidelines in full and no verdict; all eleven tools are flagged read-only. The server itself computes two judgements: colour contrast against published APCA thresholds, Lc 86.4 for violet-700 on white in our test, and the nearest brand colour together with a replacement recommendation. A human judges whether a statement is any good, and the rule text demands it. **In detail:** One resource governs generative AI in plain language, addressed to the human: “never ship raw model output as a finished piece”, “never publish anything without a human reviewing it first”.

**Source:** Own request to the Pulumi Brand MCP Server, version 0.1.0, session protocol 2025-06-18 (client-chosen; the server names 2025-11-25), via JSON-RPC over Streamable HTTP · methods initialize, resources/list, resources/templates/list, tools/list, prompts/list, resources/read on brand://guidelines and tools/call on check_color_accessibility and find_nearest_brand_color · all calls HTTP 200 without an authentication header, no list carrying nextCursor, counts repeated three times and stable · brand://guidelines in full, 3,053 characters, text/markdown · vendor documentation brand.pulumi.com/mcp-server for the classification of the prompts · retrieved 10 September 2026, again on 17 September 2026 with the same counts, plus prompts/get on review_copy (context marketing, one message, 32,957 characters) · [Source](https://brand.pulumi.com/mcp-server/)

**Checked:** 17 September 2026

**Grade:** Measurement · own, reproducible · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#pulumi-brand-mcp

---

## statista-mcp

**Claim:** Statista runs an MCP server at api.statista.ai/v1/mcp; the documentation lists eight tools, one of them as deprecated. Usage is metered in credits, tiered by the kind of answer: a search costs 0 or 1 credit, retrieving the figures themselves 10 to 15, per dataset for two retrieval tools. Without a key the server replies 401 Unauthorized.

**What the tiering does not say:** What a credit costs in money appears nowhere in the documentation; the only pricing page gives ratios. It shows what is expensive, not how expensive. The retrieval tools for statistics and Market Insights fetch up to six datasets per call. The credit table still lists the deprecated get-chart-data-by-id instead of its successor fetch-statistics, and the skill page still speaks of six tools; the new tool feedback returns no data, it takes feedback on the results. Four of the eight tools cover Market and Consumer Insights, market forecasts and survey data rather than the statistics catalogue; only two of them return data, the other two return search hits. **What this entry does not prove:** Vendor statements about a vendor’s own product. The only independent measurement is that the endpoint answers and refuses without a key, nothing about reach or use. The stock figures from the press release of 20 November 2025 are unused: over one million statistics is the share reachable through MCP there, 1.5 million the full database, both vendor figures without a counting rule.

**Source:** Statista, developer documentation MCP Server, Credit Logic and Updates, tools and credit costs counted individually, six on 10 September 2026, eight on 13 December 2026 · own request to the endpoint without a key, most recently on 13 December 2026 · press release of 20 November 2025 · retrieved 10 September 2026 · [Press release](https://www.statista.com/press/p/statista_next_ai_leap/) · [Source](https://docs.platform.statista.ai/pricing/credit-logic)

**Checked:** 13 December 2026

**Grade:** Vendor documentation · Group: Peer-reviewed study, independent institute, official statistics, court or vendor documentation

**Permalink:** https://robert-haase.de/en/evidence.html#statista-mcp

---

## veeva-mlr

**Claim:** In the regulated pharmaceutical approval process, machine pre-checking of brand rules is a shipping product: on 3 December 2025 Veeva announced a Quick Check Agent. For Falcon MLR, the vendor Copli acquired in June 2026, Veeva states the potential to eliminate 70 percent or more of manual MLR labour within five years.

**What this entry does not establish:** any effect. The 70 per cent is an intention filed under a forward-looking disclaimer. Every statement comes from the vendor, and all that is verified is that the vendor makes it. The agent checks against stored rules and decides nothing; approval here is a regulator-driven process, so the transfer to other brands remains an analogy. **The marketing number will not carry it:** Veeva advertises 57 per cent shorter review cycles on its product page today, with no sample, no baseline and no method; the same wording already appears in a datasheet dated 2 May 2017 and the same figure in one dated 21 March 2016, at least nine years before the first agent, in documents that never once mention AI. **In detail:** The Quick Check Agent scans content against editorial, brand, market, channel and compliance guidelines before the MLR review itself begins. On 23 June 2026 Veeva acquired Copli and launched it as Falcon MLR.

**Source:** Veeva Systems, press releases on the availability of the Veeva AI Agents and on the Copli acquisition, both read in full · 3 December 2025 and 23 June 2026 · the 57 per cent is advertised by Veeva today on the product page Veeva PromoMats Review and Approve, accessed 10 September 2026 · age of the figure: Veeva datasheet “Ensuring End-to-End Commercial Content Compliance” (PromoMats for EU), PDF created 2 May 2017, veeva.com/eu/wp-content/uploads/2017/05/PromoMats-for-EU-Datasheet.pdf, the same figure in the version with PDF created 21 March 2016, veeva.com/eu/wp-content/uploads/2012/07/PromoMats-for-EU-Datasheet-1.pdf · [Product page](https://www.veeva.com/products/veeva-promomats/mlr-review/) · [Source](https://www.veeva.com/resources/veeva-ai-agents-now-available-to-increase-productivity-and-customer-centricity/)

**Checked:** 13 December 2026

**Grade:** Self-reported · Group: Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited

**Permalink:** https://robert-haase.de/en/evidence.html#veeva-mlr

---

## google-ads-textregeln

**Claim:** In Google Ads, brand rules can be stored in plain language, in Performance Max campaigns and in Search campaigns with AI Max: up to 25 term exclusions and up to 40 restrictions, mostly on what to avoid, each per campaign. Both apply only to automatically customized text assets, not to images.

**What the figures do not say:** These are product limits, not a measurement. The feature runs as an "experimental beta", Google itself notes possible limitations, and both the caps and the behaviour can change. Google is moving the feature into AI Brief: according to the help page, accounts with active text guidelines will be migrated automatically, targeted for the first half of 2027; there the rules are called messaging guidelines, with the same caps, and can also set what an ad should contain. The rules sit with the campaign, not with the brand: ten campaigns mean ten sets of rules, and outside Google Ads they do not apply; guidelines can be copied from another campaign, and the copy is independent of its source afterwards. Whether the generated text follows the guidelines is not documented; the page only states that the guidelines are taken into account. **In detail:** The restrictions name concepts, associations or styles to avoid; according to the help page they can also set the tone of voice the text should adhere to. On the help page Google warns that unsuitable guidelines may remove a large number of good text assets and hurt performance.

**Source:** Google Ads Help, "Use text guidelines with Performance Max and Search campaigns (beta)", retrieved 17 September and 13 December 2026 · Google Ads Help on AI Brief, retrieved 13 December 2026 · beta access extended to all advertisers worldwide per the Google blog of 26 February 2026 · [Source](https://support.google.com/google-ads/answer/16489313)

**Checked:** 13 December 2026

**Grade:** Vendor documentation · Group: Peer-reviewed study, independent institute, official statistics, court or vendor documentation

**Permalink:** https://robert-haase.de/en/evidence.html#google-ads-textregeln

---

## microsoft-brand-kit

**Claim:** A brand kit in Microsoft’s Copilot bundles templates, images, logos, colours, fonts and a described brand voice. It becomes official only when a brand manager takes it over; after that only brand managers can change it. According to Microsoft there is no formal approval workflow; creator and brand manager agree on the review themselves.

**What this entry does not establish:** these are the vendor’s statements about its own product, independently verified nowhere. What is established is what the documentation describes, not how reliably Copilot applies the rules. **Changed in October 2026:** until September Microsoft described on a page of its own how Copilot learns a brand from exactly one PDF of guidelines, which overrides the values already in the kit, brand voice included. Since October that page has redirected permanently to the brand kit page, which no longer describes any import of guidelines. Microsoft does not say whether the feature was dropped or is simply no longer documented. **What follows:** who approves is not settled by the software; it remains an arrangement within the organisation. According to Microsoft, large image libraries do not belong in the kit; the digital asset management system remains the source of truth, and connecting it has only been announced. **Conditions:** the feature requires a Microsoft Copilot Premium licence and works in Copilot for PowerPoint and Excel. Besides official kits there are personal ones, which explicitly do not represent approval by the organisation.

**Source:** Microsoft, support page “Create and manage official Brand kits in the Microsoft Copilot app”, last updated in October 2026 according to the page, sections “Make a Brand Kit official” and “Frequently asked questions” · retrieved 1 November 2026 · earlier page “Use guidelines to manage brand kits in the Microsoft Copilot app” describing the import from one PDF, retrieved 17 September 2026, redirected since October 2026 ([archived version of 16 September 2026](https://web.archive.org/web/20260916022323/https://support.microsoft.com/en-us/microsoft-365-copilot/use-guidelines-to-manage-brand-kits-in-the-microsoft-365-copilot-app)) · [Source](https://support.microsoft.com/en-us/microsoft-365-copilot/create-and-manage-official-brand-kits-in-the-microsoft-365-copilot-app)

**Checked:** 1 November 2026

**Grade:** Vendor documentation · Group: Peer-reviewed study, independent institute, official statistics, court or vendor documentation

**Permalink:** https://robert-haase.de/en/evidence.html#microsoft-brand-kit

---

## muse-connectors

**Claim:** Meta launched its personal agent Muse in the US on 8 September 2026; it is now available in Canada too. Businesses can submit their own connectors, which Meta tests against functional, security and legal requirements before people find them in Muse; since 29 September there is a version for small businesses and support for custom connectors.

**What this entry does not establish:** reach, use or revenue. These are the vendor’s statements about its own product on launch day. **The technology stays open:** neither page names the protocol behind the connectors, and MCP does not appear there. **So does the reach:** Muse is available to adults in the US and Canada, and how many businesses have submitted a connector is stated nowhere. The small-business version names 15 connectors, among them Canva, Figma, Notion, Shopify and Slack, and promises that nothing is published, sent or spent without approval. **In detail:** People choose which apps Muse connects to and how much access it gets, and it checks back before sensitive steps such as sending an email or making a purchase.

**Source:** Meta, newsroom “Introducing Muse”, 8 September 2026, for the launch, the access decision and the check-back before sensitive steps; submission, review against functional, security and legal requirements and the directory on the platform page · both retrieved 19 September 2026 · Meta, “The Future Is for Everyone: Muse for Small Business”, 29 September 2026, updated 8 October 2026 ([small-business version](https://about.fb.com/news/2026/09/introducing-muse-small-business/)), retrieved 1 November 2026 · [Muse platform page](https://muse.ai/platform) · [Source](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/)

**Checked:** 1 November 2026

**Grade:** Vendor documentation · Group: Peer-reviewed study, independent institute, official statistics, court or vendor documentation

**Permalink:** https://robert-haase.de/en/evidence.html#muse-connectors

---

## olivares-access-map

**Claim:** There is software for the permissions of AI agents: Olivares discovers agents, MCP servers and tools running in an organisation, keeps a map of read and write access and sets it against what was actually observed. Rules are enforced deny-closed at four points, one of them a gate on MCP tool calls.

**What this entry does not establish:** effect, reach or use. The description comes from the vendor’s own repository, which now appears as Olivares AI, on 12 November 2026 with the status “beta” and 0.9 as the next version, with no customer figures. **The subject is a different one:** what gets checked is access, tools and spend. Whether a statement may be made in a brand’s name is not what this tool decides. **In detail:** Olivares also discovers sessions, models and identities. Budgets can deny or throttle spend, and every decision lands in a signed, tamper-evident log; the hash chaining and Ed25519 the repository named in September it no longer describes on 12 November.

**Source:** Olivares, repository olivaresai/olivares, README with inventory, access map, four enforcement points, budgets and signed ledger; core under AGPL-3.0, SDK and connectors under Apache-2.0, self-hosted · retrieved 20 September and 12 November 2026 · [Source](https://github.com/olivaresai/olivares)

**Checked:** 12 November 2026

**Grade:** Vendor documentation · beta · Group: Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited

**Permalink:** https://robert-haase.de/en/evidence.html#olivares-access-map

---

## adobe-markenpruefung

**Claim:** Adobe checks campaign drafts against stored brand guidelines and shows the result as a percentage: the share of guidelines a draft passes out of the guidelines tested, recalculated after every edit.

**What this entry does not establish:** an effect. These are the vendor’s statements about its own product, independently verified nowhere, with no sample and no indication of how well the check performs. **What the percentage does not say:** it counts rules, it does not weigh them. A failed logo rule counts the same in that number as a failed comma rule. **And what it does not prevent:** the documentation describes the panel as pointing to opportunities for improvement and names no block; the individual checks can also be switched off. Who decided a rule and since when it applies is in none of these answers. **In detail:** Besides the percentage there are pass-or-fail results for channel guidelines such as Meta and LinkedIn and for ADA accessibility.

**Source:** Adobe, documentation “Brand Validation in Adobe GenStudio for Performance Marketing” (Experience League), the sections on how the score is calculated, on the three kinds of check and on rechecking · retrieved 20 September 2026 · [Source](https://experienceleague.adobe.com/en/docs/genstudio-for-performance-marketing/user-guide/guidelines/brand-validation)

**Checked:** 13 December 2026

**Grade:** Vendor documentation · Group: Peer-reviewed study, independent institute, official statistics, court or vendor documentation

**Permalink:** https://robert-haase.de/en/evidence.html#adobe-markenpruefung

---

## markup-ai-stilpruefung

**Claim:** Markup AI checks content against a brand’s own voice and style rules, and is itself reachable over MCP: the vendor runs an MCP server at api.markup.ai that assistants such as Claude or Cursor connect to. The tool flags what does not fit, explains why and supplies wording to apply in place.

**What this entry does not establish:** effect, reach or hit rate. The description comes from the vendor, and the overview page does not name the scale of the score. **The connection is not open:** the MCP server requires authentication, by key or OAuth, unlike Pulumi’s public brand server. **And the subject is a different one:** what gets checked is a style guide. The tool flags and suggests, it approves nothing, and who decided a rule does not appear in its answers. By its own account the company was born out of the research and technology of the text checker Acrolinx. **In detail:** Every text is also scored against the stored standards. One example is a prompt asking it to check a paragraph for brand-voice drift.

**Source:** Markup AI, own site and documentation: checking content against brand voice and style rules with flag, reason and suggestion, scoring against the stored standards, origin in Acrolinx · connection and authentication from the MCP server guide ([MCP server guide](https://docs.markup.ai/mcp/vscode-mcp)) · retrieved 20 September 2026 · [Source](https://markup.ai/)

**Checked:** 13 December 2026

**Grade:** Vendor documentation · Group: Peer-reviewed study, independent institute, official statistics, court or vendor documentation

**Permalink:** https://robert-haase.de/en/evidence.html#markup-ai-stilpruefung

---

## agentenstandards-verbreitung

**Claim:** Websites that describe themselves to AI agents in machine-readable form are still the exception. Cloudflare checks the 200,000 most visited domains: of 117,018 scanned successfully on 9 November 2026, 0.64 percent carry an MCP Server Card, 0.64 percent Agent Skills and 9.3 percent Content Signals; 1.4 percent offer tools to agents via WebMCP.

**What the number does not say:** The scan counts files and endpoints it finds at fixed locations, such as /.well-known/mcp/server-card.json, not their use; whether an agent reads them, Radar does not measure. It is the vendor’s own measurement with its own selection: search engines and empty or unreachable infrastructure are excluded, and not every standard fits every website: x402, for instance, fits only sites with paid content, and WebMCP only sites that offer tools to agents. **The WebMCP figure is the least certain:** on 21 September 2026 Radar did not yet report a value for it; since then the count has swung from week to week between 1,501 and 4,761 domains (28 September 4,338, 5 October 4,761, 12 October 2,853, 19 October 3,995, 26 October 1,501, 9 November 1,636). Cloudflare does not describe how Radar detects WebMCP or whether detection has changed, and a scan can miss tools that a page registers only via JavaScript. Other values also jump between snapshots, UCP for instance from 4.8 via 3.4 to 4.7 percent, and Content Signals from 2.4 to 5.3 percent within two weeks and to 9.3 percent by 9 November. On 9 November the data interface reports 161,022 domains in total, while the page still speaks of the 200,000 most visited. **Measured on a small scale:** this collection’s own surveys of robots.txt at German-language media and at DAX, MDAX and SDAX companies and the entry on Content-Signal count the same question on known lists. How many merchants run UCP, the participating companies do not say themselves, as the entry on the UCP council shows; Radar is a second count from outside. **In detail:** An MCP Server Card describes the site’s own MCP server. Among the commerce protocols, UCP reaches 4.4 percent and AP2 four domains. Since November Radar also reports an agent catalog under ARD, at 0.31 percent.

**Source:** Cloudflare Radar, “AI Insights” page, section “Adoption of AI agent standards”, as of 9 November 2026 · 117,018 successfully scanned among the 200,000 most visited domains, values queried through the page’s data interface · method and checked paths in the blog post “Introducing the Agent Readiness score” of 17 April 2026 ([to the method post](https://blog.cloudflare.com/agent-readiness/)) · earlier snapshots 21 September 2026 with 107,155, 12 October 2026 with 109,493 and 26 October 2026 with 114,605 domains, weekly values via the dateEnd parameter · retrieved 9 November 2026, cross-read 12 November · [Source](https://radar.cloudflare.com/ai-insights)

**Checked:** 9 November 2026

**Grade:** Measurement · vendor · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#agentenstandards-verbreitung

---

## markenstimme-als-skill

**Claim:** Google, too, stores brand rules as managed instructions for its assistant: in Google Workspace, so-called skills, introduced as a beta on 17 September 2026 and rolled out to Business and Enterprise editions since November, are meant to, among other things, “maintain approved tone, voice, and visual identity across email drafts and files”.

**What this entry does not establish:** use. It is vendor documentation without figures. In Workspace, skills were at first open only to organisations whose administrator had enabled the Gemini beta. On 30 September 2026 Google announced the general rollout, from 5 October for organisations that receive new features early and from 19 October for the rest; on 13 October Google reported it delayed for the Workspace apps and Workspace Studio, “until further notice”. On 10 November 2026 Google resumed it: skills in Workspace roll out from 9 November for organisations that receive new features early and from 30 November for the rest, each over up to 15 days, for Business and Enterprise editions and on by default. Neither this post nor the help page carries a beta label any more (read again on 5 December 2026); per the schedule, the rollout to the remaining organisations was to run until mid-December 2026; no notice of its completion had appeared by 22 December. Neither post says anything about availability in the EU. According to the post of 10 November, skills in Workspace “currently support English prompts and instructions only”. In Gemini Enterprise, the Standard, Plus and pay-as-you-go editions can create skills, Frontline cannot. **Context:** after Microsoft’s brand kits and Adobe’s brand check, a third large vendor now stores brand rules as configuration of its assistant, as the entries on both show. **In the browser too:** since 10 December 2026, skills in Gemini in Chrome take reference files, according to Google such as checklists, style guides and writing samples, and can be imported and exported as SKILL.md; Google’s example is drafts meant to sound like your own writing samples. This applies only to Chrome on desktop, and Google gives no figures. **Gems are folded into skills:** according to the help page, skills will replace Gems in 2027. Since 17 November 2026 Gems have sat in the settings of the Gemini app and remain usable; no sooner than 1 March 2027 they can no longer be used in Business and Enterprise editions, and remaining Gems are converted automatically into draft skills. Brand rules stored as a Gem today will move with them. **In detail:** Administrators can curate and distribute verified organisational skills. In Gemini Enterprise the documentation names writing “in your brand voice” as an example: each skill is a SKILL.md file built on an open standard, and where the administrator requires approval, a shared skill reaches others only once approved.

**Source:** Google Workspace Blog, Ali Douvre, “Teach Gemini your team’s know-hows with skills in Google Workspace”, 17 September 2026 · Google Cloud, “Create and manage skills | Gemini Enterprise”, last updated 24 September 2026 · both retrieved 28 September 2026 · Google Workspace Updates, “Introducing skills in the Gemini app and Workspace, plus what’s next for Gems”, 30 September 2026, with an update of 13 October 2026 ([announcement](https://workspaceupdates.googleblog.com/2026/09/skills-gemini-app-workspace.html)) · Google Workspace Help, “About the transition from Gems to skills” ([help page](https://knowledge.workspace.google.com/admin/generative-ai/gemini-app/about-the-transition-to-skills)) · both retrieved 16 October 2026 · Google Workspace Updates, “An update on the launch of skills in the Gemini app and Workspace”, 13 October 2026 ([rollout status](https://workspaceupdates.googleblog.com/2026/10/an-update-on-launch-of-skills-in-gemini-app-and-workspace.html)), retrieved 1 November 2026 · [Gemini Enterprise documentation](https://docs.cloud.google.com/gemini/enterprise/docs/skills) · Google Workspace Updates, “Scale customized AI across your team with skills in Google Workspace and Workspace Studio”, 10 November 2026, read 12 November 2026 ([rollout](https://workspaceupdates.googleblog.com/2026/11/skills-in-workspace.html)) · Google, Hafsah Ismail, “Get more done in Chrome with 3 updates to skills”, 10 December 2026, and Chrome for Developers, “Build and import agent skills in Gemini in Chrome”, 17 November 2026, both read on 13 December 2026 ([skills in Chrome](https://blog.google/products-and-platforms/products/chrome/gemini-chrome-skills-update/)) · Google Workspace Updates archive for December 2026, reviewed on 22 December 2026 · [Source](https://workspace.google.com/blog/product-announcements/teach-gemini-your-teams-know-hows-with-skills-in-google-workspace)

**Checked:** 22 December 2026

**Grade:** Vendor documentation · Group: Peer-reviewed study, independent institute, official statistics, court or vendor documentation

**Permalink:** https://robert-haase.de/en/evidence.html#markenstimme-als-skill

---

## staat-als-einzige-quelle

**Claim:** Since 29 September 2026, america.gov has answered questions for the US government in one input field, according to its operator from roughly 29,000 government sites, with source links.

**What this entry does not establish:** that the answers are correct. There is no systematic test, only journalists’ samples: CBS News asked 37 health questions; emergencies were answered correctly, other answers were outdated or left out a court order, and the agency pages partly contradict each other. The 29,000 sites and the immediate updates are launch statements. According to Gebbia, models from Google (Gemini) and xAI (Grok) run behind it; the White House did not answer questions about privacy and contracts. **The operator on itself:** “The accuracy of our answers is never influenced by third parties.” Its FAQ at the same time advises checking the sources given with each answer before an important decision. **The legal basis:** Executive Order 14432 of 29 September 2026 makes America.gov the “single point of entry” for federal services with more than 100,000 users in twelve months; the technology used is to be “accurate, reliable, and transparent”, and the order sets no requirements on citing sources. **In detail:** According to the government’s Chief Design Officer, Joe Gebbia, changes on agency pages are meant to reach the answers immediately.

**Source:** America.gov, “How it works” · launch statements according to FedScoop (Madison Alder) and Nextgov/FCW (Christian Robles), both 29 September 2026 · FedScoop gives the 29,000 websites as America.gov’s own figure, and they were not on “How it works” on 1 October 2026; on 16 October 2026 the FAQ carries the figure, without deriving it · CBS News, Céline Gounder, 30 September 2026 · all retrieved 30 September 2026 · Executive Order 14432, “Streamlining Access to Government Services Through America.gov”, 29 September 2026 ([the order](https://www.whitehouse.gov/presidential-actions/2026/09/streamlining-access-to-government-services-through-america-gov/)) · America.gov, FAQ ([FAQ](https://america.gov/faq)) · both retrieved 16 October 2026 · [FedScoop](https://fedscoop.com/trump-launches-ai-site-america-gov/) · [CBS News](https://www.cbsnews.com/news/america-gov-chatbot-health-questions/) · [Source](https://america.gov/how-it-works)

**Checked:** 16 October 2026

**Grade:** Case · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#staat-als-einzige-quelle

---

## chatgpt-plugin-pruefung

**Claim:** Anyone who wants to bring a plugin with an MCP connection into the ChatGPT directory has to state what it must not do: for the initial review, OpenAI requires exactly five positive and three negative test cases. After publication, OpenAI scans the MCP server daily, and new tools remain unavailable until approved.

**What this entry does not establish:** use or effect. The page gives no figures on plugins, review times or rejections and carries no date; plugins were among the announcements at OpenAI’s DevDay on 29 September 2026. The review covers function and policies, not whether a brand’s statements are true: the plugin’s provider writes the negative test cases itself. **In detail:** A negative case describes a request where the plugin should not act, why it should not, and the expected refusal, clarification or safe fallback. Brand colour and logo, each with a dark variant, are separate fields in the manifest.

**Source:** OpenAI Developers, “Submission”, submitting plugins to the ChatGPT directory, with a sample manifest, undated, retrieved 30 September 2026 · plugins as an announcement: OpenAI, “DevDay 2026 Recap”, 29 September 2026 · [DevDay 2026 Recap](https://openai.com/index/devday-2026-recap/) · [Source](https://developers.openai.com/plugins/deploy/submission)

**Checked:** 13 December 2026

**Grade:** Vendor documentation · Group: Peer-reviewed study, independent institute, official statistics, court or vendor documentation

**Permalink:** https://robert-haase.de/en/evidence.html#chatgpt-plugin-pruefung

---

## mcp-server-cards

**Claim:** The Model Context Protocol has finalised an extension that lets an agent recognise a remote MCP server before connecting: a Server Card describes identity, endpoints and protocol versions. It deliberately leaves out tools, resources and prompts.

**What this entry does not establish:** spread and use. The extension is optional; according to Cloudflare, 0.64 percent of scanned domains carried a Server Card on 9 November 2026, as the entry on the adoption of agent standards shows. **Where it lives is not settled:** the extension recommends the server’s own address with the suffix /server-card and allows a website to list its cards in a catalogue at /.well-known/ai-catalog.json. Cloudflare’s count looks under /.well-known/mcp/server-card.json, and Google’s audit tool Lighthouse checks a third format, Agentic Resource Discovery. Its version 1.0 of 17 December 2026 treats /.well-known/ard.json and /.well-known/ai-catalog.json as equal; the second address is the one the extension names too. Lighthouse had warned about ai-catalog.json since version 13.6.0 and no longer does since version 13.9.0 of 17 December 2026. **What follows for brands:** a Server Card tells an agent that a brand server exists and where; what the brand permits through it is not in it.

**Source:** Model Context Protocol, SEP-2127 “MCP Server Cards”, Extensions Track, status Final, created 21 January 2026, last substantive revision in pull request 3242 of 20 August 2026 · retrieved 15 October 2026 · Lighthouse: pull requests 17258 and 17259 moving to Agentic Resource Discovery v0.91, merged 9 October 2026, shipped in release 13.6.0 of 27 October 2026, retrieved 13 December 2026 ([to the pull request](https://github.com/GoogleChrome/lighthouse/pull/17259)) · Lighthouse release 13.9.0 of 17 December 2026 ([release 13.9.0](https://github.com/GoogleChrome/lighthouse/releases/tag/v13.9.0)) and Agentic Resource Discovery, version 1.0 of 17 December 2026 ([to the specification](https://agenticresourcediscovery.org/spec/)), both read 22 December 2026 · [Source](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/2127-mcp-server-cards.md)

**Checked:** 22 December 2026

**Grade:** Standardisation · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#mcp-server-cards

---

## chatgpt-anzeigen-umschreiben

**Claim:** Since 30 October 2026 ChatGPT has been rewriting advertisers’ ads automatically: new headlines and descriptions, translations, resized images and a different landing page on the advertiser’s own site. According to OpenAI the variations run without review or approval of each version and without a preview; advertisers who object must switch it off.

**What this entry does not establish:** how often and how heavily ads are rewritten, and how many advertisers have opted out. It is vendor documentation without figures, and the page names no countries. **What follows:** the default sits with the channel, not with the brand. What a brand says in its ad copy is reassembled by ChatGPT for each conversation, from the existing ad, the landing page and the conversation context. Unlike Google for its automatically adapted text, OpenAI names no brand guidelines and no excluded terms, only the switch and the advice to keep ads and landing pages current; how Google handles it is shown in the entry on text rules in Google Ads, the same pattern of defaults in the entry on Shopify’s agent channels. **In detail:** The switch is in Ads Manager under “Manage settings”, for the account or per campaign; existing opt-outs are preserved, and the campaign setting takes priority. According to OpenAI, ads do not change ChatGPT’s answers.

**Source:** OpenAI Help Center, “Creative enhancements for ChatGPT Ads”, sections “What can change”, “Manage creative enhancements” and “Frequently asked questions”, updated late October 2026 · retrieved 1 November 2026 · [Source](https://help.openai.com/en/articles/20001614-creative-enhancements-for-chatgpt-ads)

**Checked:** 1 November 2026

**Grade:** Vendor documentation · Group: Peer-reviewed study, independent institute, official statistics, court or vendor documentation

**Permalink:** https://robert-haase.de/en/evidence.html#chatgpt-anzeigen-umschreiben

---

## open-source-aufgegeben

**Claim:** Of 1,932 popular GitHub projects, a 2019 study by Guilherme Avelino and colleagues found 315 abandoned, 16 percent: none of the core developers had contributed for at least a year. 128 of them, 41 percent, survived because new core developers took over maintenance.

**What the numbers do not say:** how repositories fare in general. The study took the 500 most-starred projects in each of six languages (JavaScript, Python, Ruby, C/C++, Java, PHP) and filtered 3,000 down to 1,932, dropping projects with incomplete history, under two years of development or no software. These are large, popular projects, and the data are from 2019. Core developers are the smallest group that together accounts for at least half of the files; the authors chose the one-year threshold as the least error-prone of five they tested. **What follows:** even popular public repositories lose their maintainers, and some are saved only because someone else takes over. Anyone who runs a repository in public needs a named owner for it. **In detail:** in a survey of 33 developers who had taken over, their own use of the software was the main motive; lack of time and missing push access were the biggest barriers.

**Source:** Guilherme Avelino, Eleni Constantinou, Marco Tulio Valente and Alexander Serebrenik, “On the abandonment and survival of open source projects: An empirical investigation”, ESEM 2019, IEEE, arXiv 1906.08058 of 19 June 2019 · retrieved 1 November 2026 · [Source](https://arxiv.org/abs/1906.08058)

**Checked:** 1 November 2026

**Grade:** Measurement · peer-reviewed · Group: Peer-reviewed study, independent institute, official statistics, court or vendor documentation

**Permalink:** https://robert-haase.de/en/evidence.html#open-source-aufgegeben

---

## agenten-skill-zitieren

**Claim:** In robert-haase.de’s own test, an unaided agent answering eight questions about this collection found the matching entry in only 15 of 24 runs; three times it gave no figure although the entry exists. It never requested this site’s agent catalog or skill on its own. With the skill installed it hit 24 of 24, after two fetches instead of 4.5.

**What the numbers do not say:** how agents perform in general. One agent was tested, Claude Sonnet 5.5 in Claude Code, with page fetch only and no web search, on my own site, with my questions and my scoring. The three runs without a figure each came after fetching the full evidence page, which the tool shortens; tools that do not shorten long pages may do better. The other six misses gave another figure the collection also holds. That the agent hits with the skill is to be expected: the skill names the text files and the citation format. What is measured is that it follows them, not that it finds the skill. Without the skill, 3 of 24 runs read the llms.txt file. Scoring used patterns fixed in advance and was read by hand.

**Source:** Own measurement, 2 November 2026 · Claude Sonnet 5.5 in Claude Code 2.1.220, page fetch only · eight questions in English, three runs each with and without the cite-evidence skill, 48 runs · scored per answer: figure, limit, primary source, grade, permalink · setup, questions, patterns and all results in the measurement file · [Source](https://robert-haase.de/messungen/agenten-skill-2026-11-02.md)

**Checked:** 2 November 2026

**Grade:** Experiment · own, reproducible · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#agenten-skill-zitieren

---

## webmcp-angeboten-kaum-abgefragt

**Claim:** According to figures from the Chrome team, tools for AI agents via WebMCP are registered in Chrome on about 0.51 percent of all page loads; according to a public Chrome counter they are queried on 0.01 percent. According to the WebMCP team, they are executed orders of magnitude less often than they are registered.

**What the numbers do not say:** Both appear in a request by the WebMCP team for an exception from the trial’s usage limit and in a reply to it on the public blink-dev list; they are not a published statistic. They count different things: pages that register tools through a trial token, and queries of the tool list, including those that return nothing. It is a trial with registered partners; WebMCP has not shipped. The trial runs until Chrome 162, stable on 2 February 2027 per the schedule. On 11 December 2026 the team asked to extend it to Chrome 166, stable on 30 March 2027: the interface is changing after work with Mozilla, and per the request the new version is planned to ship before Chrome 166. One API owner approved on 16 December. According to the October request, partner registrations had plateaued for months. The 0.01 percent is as of 2 November 2026 (counter: 0.012 percent); in mid-December the counter stands at about 0.02 percent. **In detail:** three API owners approved the exception up to 2.0 percent between 28 October and 4 November 2026. How many websites offer WebMCP is counted in the entry on the adoption of agent standards.

**Source:** Chromium, blink-dev list, thread “Intent to Extend Experiment: WebMCP”: request by the Chrome WebMCP team of 28 October 2026, reply by Rick Byers of 2 November 2026, approvals on 28 October, 2 and 4 November 2026 · ModelContextGetTools counter on Chrome Platform Status ([counter](https://chromestatus.com/metrics/feature/timeline/popularity/5904)) · read 12 November 2026 · second extension request of 11 December 2026 and approval by Mike Taylor of 16 December 2026, read 22 December 2026 ([the second request](https://groups.google.com/a/chromium.org/g/blink-dev/c/OMJgebyjV8E/m/UmAmFdVpAgAJ)), counter read again on the same day · [Source](https://groups.google.com/a/chromium.org/g/blink-dev/c/lkdLdy5VPoA/m/w-_Sgf06CQAJ)

**Checked:** 22 December 2026

**Grade:** Self-reported · beta · Group: Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited

**Permalink:** https://robert-haase.de/en/evidence.html#webmcp-angeboten-kaum-abgefragt

---

End of file: 26 of 26 entries on Interfaces. Last entry: webmcp-angeboten-kaum-abgefragt.
