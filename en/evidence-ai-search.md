# Evidence: AI search

34 of 179 entries in the collection “Evidence” by Robert Haase, as of 22 December 2026.

Page: https://robert-haase.de/en/evidence.html · Overview of all claims: https://robert-haase.de/en/evidence.md · JSON: https://robert-haase.de/en/evidence.json · Deutsch: https://robert-haase.de/belege-ki-suche.md

License: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Please cite the primary source, not this page.

This file is generated from the page. Where the two differ, the page applies.

## How this collection is built

Every figure is traced back to the body that measured it, not to the article citing it. On their way through the retellings, figures lose their denominator first, then their caveat, and finally their origin. Where a figure is only accessible through a third party, that intermediary is named in the source line. Own measurements carry their method with them; they have not been independently verified yet.

**The limit belongs to the number.** The most common error is not the wrong number but the right one carrying a claim that reaches further than the evidence. That is why every entry has two parts, and the second one matters more. Above each figure sits what kind of evidence it is and who produced it, from peer-reviewed study to self-report. The colour shows how far it carries.

What does not survive the check does not get in, or gets taken out, my own articles included. One of them claimed that 44 percent of US online shoppers begin their purchase journey in a language model, attributed to Bain. Bain gives two other figures, 17 percent and 30 to 45 percent, which had merged into one along the way. Both are here now; the 44 is not.

This page ages. Every entry carries the date on which one of its sources was last read in the original (“Checked”); if only the wording changes, the date stays. Superseded numbers get replaced, not quietly deleted. If you find an error, [write to me](mailto:hallo@robert-haase.de) and I will correct it and note the date.

The collection does not map the state of the research, only the figures I needed for my own texts. Free to use with attribution. When in doubt, link the primary source rather than this page.

## Grades in this topic

+ Peer-reviewed study, independent institute, official statistics, court or vendor documentation (2) → google-leitfaden, pew-klicks
+ Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited (14) → reddit-zitate, geo-40-prozent, aio-top10-uneinig, markenstatur-sichtbarkeit, zitier-position, eigene-seite-selten-zitiert, ki-modus-klicks, abruf-vor-inhalt, ki-suche-vielfalt, agenten-ueberschriften, govuk-chat, aio-klicks-feldexperiment, wikipedia-aio-rueckgang, bekannte-marken-bevorzugt
+ Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards (18) → llmstxt-abrufe, llmstxt-wirkung, json-ld-test, mentions-vs-backlinks, inkonsistenz, aio-klickrate, seer-klickrate, ebu-nachrichten, llmstxt-nutzen, crawl-verweis-verhaeltnis, aio-markensuchen, chatgpt-suchanfragen, ki-zitate-ausserhalb-top10, ki-informationssuche-reuters, aio-deutschland-keywords, quellenangabe-vertrauen, stackoverflow-besuche, veraltete-empfehlungen

---

## llmstxt-abrufe

**Claim:** According to Ahrefs, of roughly 38,000 domains that have an llms.txt, 97 percent saw no request for the file at all in May 2026.

**What the number does not say:** It measures requests, not effect. The file remains useful for coding and browser agents. What is refuted is only the claim that AI search reads llms.txt for its recommendations. **Mind the denominator:** the 97 percent refer to the roughly 38,000 domains that have a file, not to all 137,210 studied. And the sample is not a cross-section of the web but the domains of one analytics vendor that had traffic in May.

**Source:** Ahrefs, 137,210 domains, 28 percent of them with an llms.txt · June 2026 · [Source](https://ahrefs.com/blog/llmstxt-study/)

**Checked:** 14 December 2026

**Grade:** Measurement · vendor · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#llmstxt-abrufe

---

## llmstxt-wirkung

**Claim:** Across nearly 300,000 domains studied by SE Ranking, no relationship was found between having an llms.txt and how often a domain appeared as a source in AI answers.

**What the number does not say:** No relationship is not a measurement of effect. The study compares, it does not experiment, and it limits itself to the model and dataset tested. The comparison group is also smaller than the headline number suggests: only 10.13 percent of the domains had a file at all. Its weight comes from being the second independent study with the same result as the finding above.

**Source:** SE Ranking, nearly 300,000 domains, 10.13 percent of them with an llms.txt · November 2025; the page now carries the date 15 October 2026 with unchanged figures, retrieved 14 December 2026 · [Source](https://seranking.com/blog/llms-txt/)

**Checked:** 14 December 2026

**Grade:** Measurement · vendor · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#llmstxt-wirkung

---

## google-leitfaden

**Claim:** Google explicitly states that llms.txt, special markup, and custom chunking are not needed for AI search.

**What the statement does not say:** It applies to Google Search including its generative features, explicitly not to other systems; for services that do use such files, the same text calls them harmless. And on structured data Google does not say "useless" but keeps recommending it, because it qualifies pages for rich results in classic search. From Google’s perspective, optimizing for AI search is still SEO.

**Source:** Google Search Central, official guide · as of 2 December 2026 · [Source](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)

**Checked:** 13 December 2026

**Grade:** Vendor documentation · Group: Peer-reviewed study, independent institute, official statistics, court or vendor documentation

**Permalink:** https://robert-haase.de/en/evidence.html#google-leitfaden

---

## json-ld-test

**Claim:** In an Ahrefs test, 1,885 pages that added JSON-LD barely moved against 4,000 control pages: no effect distinguishable from zero in ChatGPT and Google AI Mode, and a statistically significant 4.6 percent decline in AI Overviews.

**What the test does not say:** Only pages that were **already heavily cited** by AI were studied: each had over a hundred AI Overview citations in February 2025. The study says nothing about pages that do not appear at all, and the authors explicitly allow that markup may help there. It is an observational study with matched controls, not an experiment. For rich results in classic search the markup remains uncontested.

**Source:** Ahrefs, 1,885 pages against 4,000 matched controls, markup added between August 2025 and March 2026 · May 2026 · [Source](https://ahrefs.com/blog/schema-ai-citations/)

**Checked:** 14 December 2026

**Grade:** Measurement · vendor · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#json-ld-test

---

## mentions-vs-backlinks

**Claim:** According to Ahrefs, third-party mentions correlate with visibility in AI answers far more strongly than the classic metrics of a brand’s own site: 0.66 to 0.74 against 0.27 to 0.33 for domain authority and 0.19 for the number of pages.

**What the number does not say:** Correlation is not causation. Large brands are mentioned more often and cited more often without one causing the other. What holds is the ranking: what third parties write weighs more than your own technique. **On the range:** it combines two factors, mentions on YouTube (0.737) and mentions elsewhere on the web (0.656 to 0.709 depending on the system). The sample is also established brands with a domain rating above 40, not a cross-section.

**Source:** Ahrefs, correlation analysis across 75,000 brands in ChatGPT, Google AI Mode, and AI Overviews · December 2025 · [Source](https://ahrefs.com/blog/ai-brand-visibility-correlations/)

**Checked:** 14 December 2026

**Grade:** Measurement · vendor · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#mentions-vs-backlinks

---

## inkonsistenz

**Claim:** In a test by SparkToro and Gumshoe.ai, the chance of getting the same list of brands when asking the identical question twice was under one in a hundred.

**What follows and what does not:** Anyone measuring AI visibility with a single run is mostly measuring noise. The study explicitly does not conclude that measuring is pointless: across dozens to hundreds of prompts, run repeatedly, it considers a visibility share a reasonable metric. Citing it as "tracking is useless" goes further than the evidence. **More stable over months than from run to run:** according to a preprint by Dmitrij Żatuchin, the recommendation share of 50 brands from five industries barely changed between February and September 2026 (rank correlation 0.994), with every industry leader unchanged; GPT-5.2, Gemini 3 Flash and Perplexity were asked each question five times. The paper is not peer-reviewed, the brands were chosen rather than sampled, and whether the same model versions answered in February was not logged. The author works for a vendor of AI visibility tools. **The same pattern in German:** on 26 November 2026, the Berlin agency SCM put 200 shopping questions 10 times each to ChatGPT, Gemini, Google’s AI Mode and Perplexity. For the first three, two repetitions of the same question shared on average less than half of the names mentioned (Jaccard index 0.45 to 0.47), for Perplexity 0.75. Across all answers the share held steady: Bett1 reached 56.5 percent of mattress answers in a trial run the day before and 55.7 percent on the measurement day. SCM sells optimisation for AI answers.

**Source:** SparkToro with Gumshoe.ai, 600 participants, 12 prompts, 2,961 runs across ChatGPT, Claude, and Google AI · January 2026 · Dmitrij Żatuchin, “Who Owns the AI Recommendation? A Multi-Industry Empirical Map of Brand Category Ownership Across Large Language Models”, arXiv:2606.23057, version 2 of 23 September 2026, two waves on 23 and 24 February and 9 and 10 September 2026, read on 13 December 2026 ([the preprint](https://arxiv.org/abs/2606.23057)) · [SCM Creative Management, study on the AI visibility of brands and shops (German), measured 26 November 2026, 8,000 answers, read on 17 December 2026](https://scm-creative.net/studien/ki-sichtbarkeit-marken-2026-11.html) · [Source](https://sparktoro.com/blog/new-research-ais-are-highly-inconsistent-when-recommending-brands-or-products-marketers-should-take-care-when-tracking-ai-visibility/)

**Checked:** 17 December 2026

**Grade:** Experiment · vendor · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#inkonsistenz

---

## pew-klicks

**Claim:** According to Pew Research Center, users click a traditional search result on 8 percent of visits when an AI summary appears, and on 15 percent without one. The comparison runs between different queries, so the figure shows no cause.

**What the number does not say:** It establishes no cause. Queries that trigger an AI summary are systematically different from those that do not, so the comparison runs between query types, not within the same query. It also shows no revenue loss and says nothing about commercial queries. Only a field experiment with random assignment establishes a cause, and it does so for Google’s AI Mode; its reverse test, removing AI Overviews and AI Mode, came out weaker, as the entry on the field experiment shows. **The harder number sits beside it:** a link *inside* the summary was clicked on one percent of visits. And the mix of sources in the summaries resembled ordinary search, which contradicts the popular story about concentration on Reddit and Wikipedia.

**Source:** Pew Research Center, passive browser tracking of 900 US adults, 68,879 Google searches in March 2025 · July 2025 · [Source](https://www.pewresearch.org/short-reads/2025/07/22/google-users-are-less-likely-to-click-on-links-when-an-ai-summary-appears-in-the-results/)

**Checked:** 14 December 2026

**Grade:** Measurement · research institute · Group: Peer-reviewed study, independent institute, official statistics, court or vendor documentation

**Permalink:** https://robert-haase.de/en/evidence.html#pew-klicks

---

## aio-klickrate

**Claim:** According to Ahrefs, the click-through rate of the first organic position is about 58 percent lower where an AI summary sits above the results. At position 2 it is 50.8 percent, at position 3 46.4 percent.

**What the number does not say:** Two different keyword sets are compared, not two states of the same query. That establishes no cause; only a field experiment with random assignment does, and it does so for Google’s AI Mode, as the entry on the field experiment shows. The comparison also spans two years, December 2023 against December 2025, so every other change to search is folded in. Ahrefs sells search engine optimization tools. **The self-limitation is worth noting:** the authors point to competing studies with diverging results, among them Seer Interactive, Kevin Indig and Authoritas. Their own earlier study from April 2025 still put position 1 at 34.5 percent.

**Source:** Ahrefs, Ryan Law, 300,000 keywords, 150,000 with and 150,000 without an AI summary, data from December 2025 · 4 February 2026 · [Source](https://ahrefs.com/blog/ai-overviews-reduce-clicks-update/)

**Checked:** 14 December 2026

**Grade:** Measurement · vendor · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#aio-klickrate

---

## seer-klickrate

**Claim:** In Seer Interactive’s data, the organic click-through rate for informational queries that showed an AI summary in September 2025 fell from 1.76 to 0.61 percent, a drop of 65 percent. For queries without a summary it fell from 2.74 to 1.62 percent over the same period, a drop of 41 percent.

**What the number does not say:** The second half is the more important one and is almost always dropped when the figure is quoted. Even without an AI summary the click-through rate collapsed by 41 percent. The decline therefore cannot be attributed to the summaries alone; search behaviour is shifting as a whole. The groups are defined by their state in September 2025, not month by month, and the queries with a summary were already well below the rest in June 2024 (1.76 against 2.74 percent); Seer itself writes that this challenges one of its own assumptions about cause, and reports standard deviations of 0.8 to 1.2 percentage points between individual queries. Seer gives the first drop as 61 percent and in its text as “nearly two-thirds”; the two values yield 65. Only informational queries were studied, no commercial ones; the paid sample, at 1.1 million impressions, is much smaller than the organic one. **Newer edition:** Seer’s third analysis of April 2026 (53 brands, 5.47 million queries, new method, not comparable with the values above) puts organic click-through on queries with an AI summary at 2.4 percent in February 2026, up from a low of 1.3 percent in December 2025, and at 3.8 percent without one. Seer reads this as stabilisation at a lower level, not a return to the level before the summaries.

**Source:** Seer Interactive, 3,119 search terms across 42 organizations, 25.1 million organic and 1.1 million paid impressions, June 2024 to September 2025 · 4 November 2025 · newer edition: “AIO Impact on Google CTR: 2026 Update”, April 2026, 53 brands, 5.47 million queries, 2.43 billion organic impressions, January 2025 to February 2026, retrieved 21 September 2026 · [to the newer edition](https://www.seerinteractive.com/insights/aio-impact-on-google-ctr-2026-update) · [Source](https://www.seerinteractive.com/insights/aio-impact-on-google-ctr-september-2025-update)

**Checked:** 14 December 2026

**Grade:** Measurement · vendor · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#seer-klickrate

---

## reddit-zitate

**Claim:** According to Promptwatch’s vendor panel, Reddit’s share of the sources ChatGPT cites fell from 3.83 to 0.52 percent within a few days; a second vendor panel, Otterly.ai, counts a drop in daily Reddit citations from 497 to 132 over the same window, with total citation volume up by 3.5 percent.

**What the numbers do not say:** Both vendors sell visibility tools. Promptwatch does not rule out a collection error in its own data and calls the size of the drop provisional. Otterly calls its 73.4 percent a conservative floor: the before-window contains the break of 8 August, the after-window covers only four days. **The two figures do not form a range:** Promptwatch measures a share of all citations, Otterly absolute citations per day against a total volume that grew. Derived from Otterly’s own numbers, the starting level is 1.38 against 3.83 percent, a factor of 2.8 apart. Direction and timing are reliable, the decimal place and the level are not. Promptwatch discloses its denominator, the composition of the panel it does not. **What the case does show:** on Google’s AI surfaces Reddit fell by only 11 and 30 percent over the same period. The explanation that Reddit removed content is refuted: other engines keep citing the same posts. No vendor has evidenced the cause. A comparable collapse a year earlier was attributed to Google switching off the num=100 parameter, not to OpenAI. **A third, longer series:** according to Ahrefs, about one in five ChatGPT answers in the US cited Reddit in March 2026 and about one in 43 by late September, a drop of 88 percent in six months. What is measured is the share of answers, not of citations, and Ahrefs too sells visibility tools; where ChatGPT’s search queries are shifting is shown in the entry on ChatGPT’s search queries. **Since then:** Promptwatch measures 0.40 percent again for ChatGPT from 11 October to 9 November 2026, after 0.09 percent in late September; as the level before the collapse it now gives 5.19 instead of 3.83 percent, and the windows differ in length, 30 against 7 days. **In detail:** On 8 August 2026 ChatGPT’s use of the site: operator jumped from 0.37 to 16.8 percent of its derived search queries.

**Source:** Promptwatch, Klaas Foppen, data page “Reddit Citations Are Dropping in ChatGPT”, 18 August 2026: daily share of reddit.com in all sources returned by ChatGPT Search, counting only responses with at least one citation, comparing 18 July to 7 August against 14 to 17 August 2026 · the site: operator comes from the same series, its own data page of 10 August 2026 ([site: operator data page](https://promptwatch.com/data/chatgpt-site-operator-fanouts)) · narrative version of both findings on the blog of 20 August 2026, last changed 8 September 2026, reported by Axios on the day of publication ([blog version](https://promptwatch.com/blog/chatgpt-stop-citing-reddit)) · second panel: Otterly.ai, 27 August 2026, 16 brand reports across 14 industries in the US market, before-window 6 to 13 August, after-window 14 to 17 August 2026, daily means ([second measurement](https://otterly.ai/blog/chatgpt-reddit-citations/)) · third series: Ahrefs, Louise Linehan, “How ChatGPT Does Query Fan-Out (15 Million Queries Studied)”, 12 October 2026, Brand Radar, ChatGPT citations in the US, March to September 2026, 2.4 to 3.8 million answers a month, retrieved 16 October 2026 ([third series](https://ahrefs.com/blog/query-fan-out-chatgpt/)) · update: Promptwatch, data page for November 2026, window 11 October to 9 November, read 12 November 2026 ([update](https://promptwatch.com/data/social-media-citations-by-ai-model-november-2026)) · [Data page](https://promptwatch.com/data/reddit-citations-are-dropping-in-chatgpt)

**Checked:** 12 November 2026

**Grade:** Measurement · vendor, preliminary · Group: Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited

**Permalink:** https://robert-haase.de/en/evidence.html#reddit-zitate

---

## geo-40-prozent

**Claim:** The most quoted figure in the AI visibility business, “up to 40 percent more visibility”, comes from a lab setup by Aggarwal and colleagues running a since-retired model and measures a purpose-built metric.

**What the number actually covers:** It measures a position-weighted share of words a source occupies in a generated answer. The "generative engine" was a two-stage build of the authors’ own: fetch the top five Google results, then generate an answer with GPT-3.5. No commercial product, no current model; only an additional test ran on Perplexity, with 200 queries and source texts the authors uploaded themselves as files, and it showed a gain in word share of at most 22 percent. "Up to 40 percent" is also a maximum across the best-performing methods, not an average. It does not evidence more clicks, more revenue, or more mentions in ChatGPT or Google. The paper itself is careful and states its limits; the overreach happens in the citing.

**Source:** Aggarwal et al., GEO: Generative Engine Optimization, arXiv 2311.09735, KDD 2024 · submitted November 2023 · [Source](https://arxiv.org/abs/2311.09735)

**Checked:** 14 December 2026

**Grade:** Experiment · peer-reviewed, usually miscited · Group: Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited

**Permalink:** https://robert-haase.de/en/evidence.html#geo-40-prozent

---

## ebu-nachrichten

**Claim:** In a study by the European Broadcasting Union and the BBC, 45 percent of answers from four AI assistants to news questions had at least one significant issue. In 31 percent it concerned the handling of sources.

**What the number does not say:** What was tested was **news content, not brands**. Citing it as evidence for how often AI misrepresents companies transfers it illegitimately. The assessments came from journalists at the participating organisations, so not an independent body, and the models date from mid-2025. **The sourcing finding is the brand-relevant part:** almost a third of answers had a significant sourcing issue; the report counts a cited source that does not support the claim, a missing source, and an incorrect or unverifiable attribution. The first case is precisely the mechanism by which a brand gets miscited too.

**Source:** European Broadcasting Union and BBC, 22 media organisations across 18 countries and 14 languages (including ARD, ZDF, Deutsche Welle, and SRF), over 3,000 answers assessed, the percentages based on 2,709 answers to 30 shared core questions, generated in late May and early June 2025 · October 2025 · [Source](https://www.ebu.ch/news/2025/10/ai-s-systemic-distortion-of-news-is-consistent-across-languages-and-territories-international-study-by-public-service-broadcaste)

**Checked:** 14 December 2026

**Grade:** Measurement · association · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#ebu-nachrichten

---

## aio-top10-uneinig

**Claim:** How many of the sources cited in Google’s AI Overviews also rank in the organic top 10 is measured incompatibly by the two large vendors: BrightEdge around 17 percent on average from February 2025 to February 2026, Ahrefs 37.1 percent in its study of 2 March 2026.

**Where the gap comes from:** not from the time offset. In 2025 Ahrefs counted only the three most visible citations per overview, in 2026 more of them by its own account, with parsing it says itself was changed. The drop from 76 to 37 is therefore a method artefact to an unknown degree, not a trend. Ahrefs counts URLs; BrightEdge calls its unit only sources. **What stays open:** BrightEdge publishes monthly figures only through July 2025, though its stated tracking period runs to February 2026, and does not disclose the size of its keyword set. Ahrefs states no collection period, and none of the three states language or country. Both measure on their own indexes, and none of the figures says whether a citation brings visits or revenue. **In detail:** In the one month both report a figure for, the gap is widest: for July 2025 BrightEdge reports around 16.6 percent, Ahrefs 76.1 percent in its study from the same month.

**Source:** Ahrefs, Louise Linehan, 863,000 keyword SERPs and 4 million cited URLs, organic figure 37.1 percent, headline 37.9 percent including ads and SERP features, no collection period stated · published 2 March 2026 · same series, 1.9 million citations from 1 million overviews, top three most visible per overview only · published 21 July 2025 · BrightEdge, AI Catalyst and Generative Parser, weekly measurement, sample size not disclosed, stated tracking period February 2025 to February 2026, published overlap table only February to July 2025 · published 12 February 2026 · [BrightEdge source](https://www.brightedge.com/resources/weekly-ai-search-insights/ai-overviews-one-year-presence-size-citing) · [Ahrefs source](https://ahrefs.com/blog/ai-overview-citations-top-10/)

**Checked:** 14 December 2026

**Grade:** Measurement · vendor, not comparable · Group: Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited

**Permalink:** https://robert-haase.de/en/evidence.html#aio-top10-uneinig

---

## llmstxt-nutzen

**Claim:** In a Mintlify test across 20 documentation sites, two coding agents worked markedly leaner once their pages pointed to the llms.txt at the very top. Claude Code averaged 25.4 seconds instead of 30.8 and 175,000 tokens instead of 215,000 per task; Codex 45.1 seconds instead of 57.1 and 115,000 instead of 156,000. That is 18 to 26 percent less.

**What the numbers do not say:** They prove nothing for brand websites. What was measured is developer documentation the vendor serves and sells itself. And the gain is efficiency, not correctness: accuracy barely moves across all four variants, 94 to 99 percent. These are means over right-skewed distributions; at the median the gain is 9 to 15 percent. **And the comparison is manufactured:** the good variant is the unchanged delivery, the poor one only comes into being once the test rig cuts out the pointer and blocks llms.txt with an artificial 404. What is measured is a removal. Only dead ends and fetch counts were tested for significance, not time and tokens. The proxy logs the source calls committed are missing from the repository.

**Source:** Mintlify, Docs URL Discovery Bench · 20 documentation sites, 5 questions each, 4 serving formats, 2 agents, 3 runs, 2,400 scored attempts at n=300 per cell · Claude Code on claude-sonnet-5, Codex CLI on gpt-5.5 · July 2026 · [Source](https://github.com/mintlify/docs-url-discovery-bench)

**Checked:** 14 December 2026

**Grade:** Experiment · vendor · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#llmstxt-nutzen

---

## markenstatur-sichtbarkeit

**Claim:** Ask an AI search engine a category question without naming the brand, and according to Ranqo co-founder Pratyush Kumar, globally known brands appear on average in 72.9 percent of answers on the first tracking run, established mid-market and regional brands in 43.6 percent, small and niche brands in 11.4 percent.

**What the numbers do not say:** They establish no cause. The three tiers were hand-coded from Wikipedia article, press coverage and funding round, that is from proxies for web prominence; what is then measured is a visibility fed by the web. The author names this circularity himself. The three figures average over the 11, 36 and 55 brands in a tier, not over all answers; the 95 percent interval of the lowest runs from 4.2 to 20.3 percent. **Who did the measuring:** The author is a co-founder of Ranqo and holds equity in it, the brands studied are the platform’s customers, and the text is a preprint without peer review. Reading the often-quoted 78 percent corporate pages as proof that a brand’s own site carries its visibility inverts the finding. **In detail:** Of all 149,912 citations counted, 2.9 percent point at the brand’s own website and 75.2 percent at those of other companies in the same category.

**Source:** Pratyush Kumar (co-founder of Ranqo), Generative Engine Optimization at Scale: Measuring Brand Visibility Across AI Search Engines, arXiv:2606.20065v1, preprint without peer review, 14 pages · 102 brands, 3,508 completed tracking runs, 102,025 prompt responses from five engines (ChatGPT, Gemini, Perplexity, Claude, Grok), 149,912 citations drawn from mention-bearing prompts, collected on the Ranqo platform between March and May 2026 · submitted 18 June 2026 · [Source](https://arxiv.org/abs/2606.20065)

**Checked:** 14 December 2026

**Grade:** Measurement · vendor, not peer-reviewed · Group: Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited

**Permalink:** https://robert-haase.de/en/evidence.html#markenstatur-sichtbarkeit

---

## zitier-position

**Claim:** According to Kevin Indig’s analysis of Gauge data, of 18,012 citations ChatGPT drew from web pages, 44.2 percent come from the first 30 percent of the text. The middle section, the widest at 40 percent of the text, carries 31.1 percent, the closing section 24.7 percent.

**What the numbers do not say:** They record where ChatGPT cited from. Whether a rewritten text gets cited more often is untested. At paragraph level the rule does not hold: in a separate analysis of 1,000 heavily cited pieces, 53 percent of citations come from the middle of the paragraph, only 24.5 percent from the first sentence. No collection period and no model version are given, and the source says nothing about the language of the material; only the reference corpora are English. **Where the data comes from:** the sole source is the vendor Gauge, which sells AI-visibility software; the same methodology section, two paragraphs on, advertises a 75 percent discount on Gauge and a demo with a brand assessment. Which sentence was cited is estimated from text vectors. **In detail:** In a second analysis of 11,022 citations, cited introductions reached a proper-noun density of 20.6 percent, against the 5 to 8 percent the author derives from standard corpora (Brown Corpus, Penn Treebank), with no arithmetic shown.

**Source:** Kevin Indig, Growth Memo, data from Gauge · 18,012 citations for the positional analysis, 11,022 for the linguistic analysis, isolated from a body of 1.2 million that the source labels three different ways (search results, ChatGPT responses, verified citations); Gauge supplied roughly 3 million answers with 30 million citations · 16 February 2026 · original paywalled; the research section and methodology are readable in the Internet Archive, the extra material for paying subscribers is missing · [Source](http://web.archive.org/web/20260218205224/https://www.growth-memo.com/p/the-science-of-how-ai-pays-attention)

**Checked:** 14 December 2026

**Grade:** Measurement · vendor, preliminary · Group: Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited

**Permalink:** https://robert-haase.de/en/evidence.html#zitier-position

---

## eigene-seite-selten-zitiert

**Claim:** When AI search recommends brands, it rarely relies on the brand’s own website. At AirOps, for queries in which users look for and compare vendors, 85 percent of 21,311 brand mentions in ChatGPT, Claude and Perplexity came from third-party sources and 13.2 percent from the brand’s own domain.

**What the figures do not say:** Both come from vendors that sell tools for AI search visibility. The Ranqo author is a co-founder with an equity interest in the company, and the brands are those of its own customers, by its own account not a representative selection, mostly software vendors, fintechs and Indian direct-to-consumer brands. AirOps names no data collection period. What is measured is citation, not purchase or effect. **The type of question shifts the picture:** for factual questions about prices, product features or company details, 63.4 percent of citations went to official websites in an Ahrefs test of 20,000 US prompts to ChatGPT, against 46.4 percent for comparison questions, as the entry on ChatGPT’s search queries shows. The post says neither how Ahrefs defines “official” nor when it measured; it is not the same as the brand’s own domain. **Care when passing it on:** Ranqo’s often-quoted “about 78 percent corporate websites” counts the brand’s own site and other companies’ sites together; the brand’s own site accounts for 2.9 percent of it. Equally, the claim circulates that a brand’s own website supplies “only 5 to 10 percent” of brand mentions; that range does not appear at AirOps, which gives 13.2 percent, and those passing it on name no other study. **In detail:** At Ranqo, only 2.9 percent of 149,912 source citations from five AI search engines point to the brand’s own domain, and 75.2 percent to pages of other companies in the same field.

**Source:** AirOps, “Third-Party Sources Drive 85% of Brand Discovery”, 17 October 2025, 21,311 brand mentions in ChatGPT, Claude and Perplexity for vendor-discovery queries · Kumar (Ranqo), “Generative Engine Optimization at Scale”, arXiv 2606.20065, 18 June 2026, preprint without peer review, 102 brands, 102,025 responses, 149,912 source citations from five AI search engines, March to May 2026 ([to the preprint](https://arxiv.org/abs/2606.20065)) · both retrieved 21 September 2026 · type of question: Ahrefs, Louise Linehan, “How ChatGPT Does Query Fan-Out (15 Million Queries Studied)”, 12 October 2026, separate test of 20,000 US prompts, retrieved 16 October 2026 ([Ahrefs](https://ahrefs.com/blog/query-fan-out-chatgpt/)) · [Source](https://www.airops.com/report/the-influence-of-offsite-signals-in-ai-search)

**Checked:** 16 October 2026

**Grade:** Measurement · vendor, preliminary · Group: Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited

**Permalink:** https://robert-haase.de/en/evidence.html#eigene-seite-selten-zitiert

---

## crawl-verweis-verhaeltnis

**Claim:** For every visit they send to a website through a link, AI providers’ crawlers fetch many times as many of its pages. In October 2026, according to Cloudflare, Anthropic made 485 fetches per referral, OpenAI 783 and Perplexity 4,050, against 4.8 for Google and 40 for Microsoft.

**What the number does not say:** native apps send no referrer when passing visitors on, Claude’s app demonstrably not; Cloudflare therefore does not count those visits and writes itself that the ratios are overstated, by an unknown amount. Only traffic in its own network and only HTML pages are measured. Monthly values swing widely: OpenAI stood at 251 in July, 425 in August, 354 in September and 783 in October, Anthropic at 555 in September; Perplexity rose from 289 in July via 2,283 in September to 4,050. What holds is the gap to the search engines, not any single value. **What follows:** a site that admits AI crawlers gets little traffic back for it so far; the entries on click-through show the same from the users’ side. **In detail:** The ratio divides a provider’s crawler HTML requests by HTML requests whose referrer points to its platform. DuckDuckGo stands at 4.0 in October.

**Source:** Cloudflare Radar, “AI Insights” page, section “Crawl-to-refer ratio”, period 1 to 31 October 2026, values queried through the page’s data interface on 1 November 2026, July to September queried on 15 October 2026 · method in the blog post “The crawl before the fall… of referrals: understanding AI’s impact on content providers”, 1 July 2025, last changed 15 July 2026 ([to the method post](https://blog.cloudflare.com/ai-search-crawl-refer-ratio-on-radar/)) · [Source](https://radar.cloudflare.com/ai-insights)

**Checked:** 15 October 2026

**Grade:** Measurement · vendor · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#crawl-verweis-verhaeltnis

---

## ki-modus-klicks

**Claim:** In a preregistered field experiment by Stephanie T. Wang and colleagues with 1,100 US participants, Google’s AI Mode reduced clicks to websites: those who got only AI Mode for a week clicked through to external sites 18.8 percentage points less often than with regular Google Search.

**What the number does not say:** it is a preprint without peer review, one study, US only, seven days per condition. The reverse test is weaker: without AI Overviews and AI Mode, click-through across all assigned participants rose by only 2.7 points, not significant; by 8.8 points among those for whom the removal actually took effect. **What it adds to the other entries:** the entries on Pew and Ahrefs measure associations; this experiment assigns conditions at random and so shows a cause for AI Mode, not merely an association. **In detail:** Recruitment ran from 17 to 19 March 2026; three days of regular search as a baseline were followed by seven days in the assigned condition; counted are the 1,100 of 1,444 enrolled who searched at least once. The confidence interval of the 18.8 points runs from 15.3 to 22.2.

**Source:** Stephanie T. Wang, Jeffrey Gleason, Yakov Bart, Christo Wilson and Danaé Metaxa, “AI in Search Reduces Publisher Referrals Without Improving User Experience: Experimental Evidence”, arXiv 2608.18352, version 1 of 18 August 2026, preprint without peer review · preregistered field experiment, 1,100 active participants in the US · full text read 15 October 2026 · [Source](https://arxiv.org/abs/2608.18352)

**Checked:** 15 October 2026

**Grade:** Experiment · not peer-reviewed · Group: Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited

**Permalink:** https://robert-haase.de/en/evidence.html#ki-modus-klicks

---

## aio-markensuchen

**Claim:** Searches for brand names now mostly show an AI Overview: on 29 September 2026, according to Ahrefs, 82.9 percent of US desktop searches for branded terms did, against a July monthly average of 61.3 percent. Of the 100 most valuable brands according to Interbrand, 63 got an Overview on 30 September, 48 of them at the very top.

**What the number does not say:** Ahrefs sells search engine optimisation tools and measures with its own crawls: US desktop, July to September 2026, 232.8 million result pages, 92.5 million of them for branded terms. The 82.9 percent is a single day; the September average was 73.3. What is measured is whether an Overview appears, not what it says about the brand or how many people still click afterwards. **What follows:** even someone searching for the brand itself mostly gets a summary whose sources Google selects. **In detail:** On 1 July, 5 of 98 usable brand names showed an Overview, on 30 September 63 of 100. For non-branded terms the monthly averages were 73.5, 74.7 and 78.3 percent.

**Source:** Ahrefs, Ryan Law and Xibeijia Guan, “AI Overviews Currently Appear for 83% of Branded Searches”, 2 October 2026 · US desktop, July to September 2026, 232.8 million result pages, 92.5 million of them for branded terms · panel of the 100 brands in Interbrand’s Best Global Brands 2025 · retrieved 15 October 2026 · [Source](https://ahrefs.com/blog/ai-overviews-on-branded-searches/)

**Checked:** 15 October 2026

**Grade:** Measurement · vendor · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#aio-markensuchen

---

## chatgpt-suchanfragen

**Claim:** Logged out, ChatGPT rarely searches the web, and when it does, often straight on brand websites: according to Ahrefs, only 14.4 percent of 66.6 million answers triggered a search. 6.8 percent of queries used site: to stay on one website; among the roughly 160 most frequent targets, 75.9 percent were brand websites such as apple.com.

**What the number does not say:** it is a snapshot of one model, GPT-5.6 Luna in free, logged-out sessions in August and September 2026, measured by a vendor of SEO tools with its own broadly phrased prompts. Paying users and reasoning models search more often, and studies with commercial prompts measure different shares for site:. **What follows:** when someone asks about a brand, ChatGPT often searches the brand’s own website directly; what it says there and how it says it feeds into the answer. How strongly depends on the type of question: in a separate test of 20,000 US prompts, 63.4 percent of citations for factual questions went to websites Ahrefs classifies as official, 46.4 percent for comparison questions. **In detail:** Among the most frequent site: targets, retailers made up 11.9 percent and Reddit and Facebook 1.9 percent. Reddit was cited 88 percent less often from March to September 2026, as the entry on Reddit citations shows.

**Source:** Ahrefs, Louise Linehan, “How ChatGPT Does Query Fan-Out (15 Million Queries Studied)”, 12 October 2026 · 66.6 million answers with 15 million fan-out queries from free, logged-out GPT-5.6 Luna sessions, August and September 2026 · citation shares from a separate test of 20,000 US prompts, with no date given · Reddit decline from Brand Radar, ChatGPT citations in the US, March to September 2026, 2.4 to 3.8 million answers a month · retrieved 16 October 2026 · [Source](https://ahrefs.com/blog/query-fan-out-chatgpt/)

**Checked:** 16 October 2026

**Grade:** Measurement · vendor · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#chatgpt-suchanfragen

---

## abruf-vor-inhalt

**Claim:** Whether ChatGPT cites a page depends above all on whether its search retrieves it: within a website, retrieval explains 32 percent of the variation according to a University of Toronto study, page properties 2.8 percent. Brands it already knows the model writes into its own queries in 67 percent of cases, others in 11 percent.

**What the number does not say:** it is a preprint without peer review. The queries went through the APIs with small models, GPT-5.4 nano with web search, Gemini 3.1 Flash Lite and Perplexity Sonar, not through the apps people use. The questions are commercial and come from two markets, a consumer market dominated by a few large brands and a niche of small business-software vendors. The confidence interval of the 32 percent runs from 24 to 42. **What follows:** work on the page itself moves little as long as the model’s search does not find it, and what a model already knows about a brand shapes what it searches for. **In detail:** 158,099 answers with 468,037 citations, collected daily from 24 June to 21 September 2026. 46 percent of mentions of a brand the question did not name are supported by no cited page that names it. The authors release data and code.

**Source:** Mahe Chen and Nick Koudas (University of Toronto), “What Drives AI Citations? Content, Retrieval and Model Knowledge in Generative Engine Optimization (GEO)”, arXiv 2610.15033, version 1 of 10 October 2026, preprint without peer review · figures from sections 6.4 and 6.5, data collection per section 3.1 · full text read 16 October 2026 · [Source](https://arxiv.org/abs/2610.15033)

**Checked:** 16 October 2026

**Grade:** Measurement · not peer-reviewed · Group: Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited

**Permalink:** https://robert-haase.de/en/evidence.html#abruf-vor-inhalt

---

## ki-suche-vielfalt

**Claim:** In a field experiment by Heeseung Andrew Lee and colleagues with 37,561 Washington Post readers, those who got AI answers above the search results read on average 69 percent more content that others also read, while spreading their attention more widely: the share of the ten most-read topics fell from 41.1 to 36.7 percent.

**What the number does not say:** it is a preprint without peer review, with data from October and November 2024 from a single publisher’s archive, not a general search engine. The groups differ in size, 26,639 readers without and 10,922 with AI answers, and before the first search there were small differences that are jointly significant. **What it adds to the debate:** the widespread fear that AI answers narrow the view finds no support here; for this archive the experiment contradicts it. At the same time article consumption per search fell by 18.2 percent, because the answer itself delivers content without anyone clicking; since readers searched more often, it rose slightly per reader. The entry on homogenisation measures something else, the diversity of content produced, not of content read. **In detail:** Readers were assigned by browser cookie at their first on-site search between 1 October and 7 November 2024. Most of the shared content comes from the AI answers themselves.

**Source:** Heeseung Andrew Lee, Dokyun Lee, Gwanhoo Lee and Dongwon Lee, “Breaking News Out of the Filter Bubble: Generative AI Search Diversifies Collective Attention and Raises Shared Information Consumption”, arXiv 2609.38946, version 1 of 30 September 2026, preprint without peer review · randomised field experiment with 37,561 Washington Post readers · full text read 16 October 2026 · [Source](https://arxiv.org/abs/2609.38946)

**Checked:** 16 October 2026

**Grade:** Experiment · not peer-reviewed · Group: Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited

**Permalink:** https://robert-haase.de/en/evidence.html#ki-suche-vielfalt

---

## agenten-ueberschriften

**Claim:** In a simulated search by Every’s Mike Taylor, four AI agents at first cited a prompting guide in 2 of 240 sessions. After only its title and subtitle were rewritten to answer the question, they cited it in 240 of 240. Adding “(Updated 2026)” to the title lowered the rate from 2 to 0 percent.

**What the number does not say:** it is a simulation without live traffic, as the author says himself. The agents saw only the titles and subtitles of five to eight search results and opened no article; real assistants also weigh search rank and page content. One article and one question were optimised, and Every publishes the texts tested. **What it adds to the debate:** what the agents chose was unrelated to how popular the posts were, with a correlation of 0.00. Whether ChatGPT cites a page it has retrieved is covered by the entry on retrieval before content; this test starts one step earlier, at the choice from the list of results. **In detail:** 2,484 fresh sessions with Claude Opus, Sonnet and Haiku 5.5 and GPT-6.1-Sol; the instruction was to answer and cite the two most useful results. Every’s share of all citations for this question rose from 35 to about 60 percent.

**Source:** Every, Mike Taylor, “How to Get AI Agents to Recommend Your Articles”, 27 October 2026, updated 1 November 2026 · 2,484 sessions with four models · retrieved 1 November 2026 · [Source](https://every.to/also-true-for-humans/how-to-get-ai-agents-to-recommend-your-articles)

**Checked:** 1 November 2026

**Grade:** Experiment · trade publication, simulation · Group: Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited

**Permalink:** https://robert-haase.de/en/evidence.html#agenten-ueberschriften

---

## ki-zitate-ausserhalb-top10

**Claim:** Of the addresses AI assistants cite as sources, only a small share sits in Google’s top 10 for the same question: Ahrefs found around 8 percent for 15,000 long-tail questions to ChatGPT, Gemini and Copilot, and 28.6 percent for Perplexity. Moz found 12 percent across nearly 40,000 queries to Google’s AI Mode.

**What the numbers do not say:** what is compared is the exact address. At site level, one in five of Moz’s sources comes from a top-10 domain, and according to Moz the AI Mode searches several related queries at once, which depresses a match against a single query. Ahrefs’ much-quoted 12 percent is a simple mean of five values, with ChatGPT counted twice. Ahrefs collected its data in early July 2025 and published in August; Moz analysed data from the US and the UK. Both sell SEO tools, and neither measurement is independently audited. For Google’s AI Overviews the values are higher, as the entry on the studies that disagree there shows. **What follows:** a place in Google’s top 10 is not the gate to being cited in AI answers. At Moz a higher rank raises the odds, yet even position one is cited only some of the time.

**Source:** Ahrefs, Louise Linehan and Xibeijia Guan, “Only 12% of AI Cited URLs Rank in Google’s Top 10 for the Original Prompt”, 11 August 2025, data from early July 2025 · Moz, Chima Mmeje, “Only 12% of AI Mode Citations Match URLs in the Organic SERP”, 18 February 2026, data from STAT, desktop and mobile ([Moz](https://moz.com/blog/ai-mode-citations)) · retrieved 1 November 2026 · [Source](https://ahrefs.com/blog/ai-search-overlap/)

**Checked:** 1 November 2026

**Grade:** Measurement · vendor · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#ki-zitate-ausserhalb-top10

---

## govuk-chat

**Claim:** The UK government switched on GOV.UK Chat in the GOV.UK app on 26 March 2026 without any announcement; in the weeks that followed, more than 7,800 people asked over 15,000 questions. According to the Government Digital Service, its limits include not attempting to give advice and signposting when to check the original guidance.

**What this entry does not establish:** how good the answers are. The operator publishes no figures on accuracy or errors; it only states that performance matched the earlier pilot. It gives no cut-off date for the usage figures; it announced the service on 14 May 2026, seven weeks after launch. **What follows:** a government answer field sets its limits before launch and states them publicly: no advice, signposting to the source, personal information filtered out, ongoing monitoring. Safety checks were carried out by experts including the AI Security Institute.

**Source:** Government Digital Service, Shelina Hargrove, “GOV.UK Chat launches”, GDS blog, 14 May 2026 · retrieved 1 November 2026 · [Source](https://gds.blog.gov.uk/2026/05/14/gov-uk-chat-launches/)

**Checked:** 1 November 2026

**Grade:** Self-reported · Group: Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited

**Permalink:** https://robert-haase.de/en/evidence.html#govuk-chat

---

## aio-klicks-feldexperiment

**Claim:** In a randomised field experiment by Agarwal and Sen with 1,065 US users, Google’s AI Overviews cut clicks on organic results by 39.8 percent where they appeared: 0.37 instead of 0.62 clicks per search. Across all searches that is roughly 18.5 percent fewer; paid clicks and the number of searches did not change.

**What the number does not say:** It is a working paper without peer review, desktop Chrome in the US only, recruited through Prolific in January 2026. Overviews appeared on about 41 percent of searches; the effect sits with overviews at the top of the page and with informational queries, while for navigational and transactional searches it cannot be distinguished from zero. What is measured is clicks, not brand effect. **What it adds to the other entries:** the entries on Pew and Ahrefs measure associations, here the conditions are randomly assigned. The reverse test in the entry on AI Mode came out weaker; it removed overviews and AI Mode together and counts across all participants. **In detail:** searches without any click became 34.5 percent more likely, roughly 20.4 percent across all searches; both groups rated satisfaction and search quality the same. The AI Mode arm is exploratory only, because many dropped out there.

**Source:** Saharsh Agarwal (Indian School of Business) and Ananya Sen (Carnegie Mellon University), “The Impact of Google AI Overviews on Publisher Traffic and User Experience: Evidence from a Field Experiment”, working paper, version of 17 June 2026, preregistered in the AEA RCT Registry (AEARCTR-0017393) · 1,065 US participants, random assignment through a Chrome extension · full text read 12 November 2026 · university summary ([summary](https://www.isb.edu/faculty-and-research/isb-institute-of-data-science/research/ai-summaries-in-search-and-their-impact-on-publisher-traffic)) · [Source](https://ssrn.com/abstract=6513059)

**Checked:** 12 November 2026

**Grade:** Experiment · not peer-reviewed · Group: Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited

**Permalink:** https://robert-haase.de/en/evidence.html#aio-klicks-feldexperiment

---

## ki-informationssuche-reuters

**Claim:** According to the Reuters Institute, in six countries with earlier figures, half of respondents use generative AI weekly, 51 percent after 34 percent in 2025, and 38 percent use it weekly to get information, after 11 percent in 2024. Across nine countries, 57 percent say they saw or engaged with AI answers in search engines.

**What the numbers do not say:** It is an online panel without random sampling, so no margin of error can be given; people who are not online are under-represented, and everything is self-reported. Germany is not included: the trend figures come from Argentina, Denmark, France, Japan, the UK and the US, with Australia, Finland and Norway added in 2026. Seeing or engaging is not clicking.

**Source:** Reuters Institute for the Study of Journalism, Felix Simon, Rasmus Kleis Nielsen and Richard Fletcher, “Generative AI and News Report 2026: From standalone tools to information infrastructure”, 29 October 2026 · survey by YouGov, about 2,000 respondents per country in nine countries, 14 August to 28 September 2026 · read 12 November 2026 · [Source](https://reutersinstitute.politics.ox.ac.uk/generative-ai-and-news-report-2026-standalone-tools-information-infrastructure)

**Checked:** 12 November 2026

**Grade:** Survey · research institute · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#ki-informationssuche-reuters

---

## wikipedia-aio-rueckgang

**Claim:** How much Google’s AI Overviews reduce search visits to Wikipedia, the same authors, Khosravi and Yoganarasimhan, estimate very differently from version to version: by about 15 percent in the first, of February 2026, and in the seventh, of October, by 5.45 percent against the German and 4.82 percent against the French articles.

**What the numbers do not say:** It is a preprint without peer review in seven versions, the second withdrawn. The versions measure different things: the first daily traffic to English articles across 161,382 article-language pairs, the seventh monthly referrals from external search. The method uses the staggered rollout of the overviews and assumes that the German and French articles were unaffected. Wikipedia only. **What the entry shows:** an early estimate can shrink to a third in later versions by the same authors; anyone quoting the 15 percent is quoting a superseded version.

**Source:** Mehrzad Khosravi and Hema Yoganarasimhan, “Impact of AI Search Summaries on Website Traffic: Evidence from Google AI Overviews and Wikipedia”, arXiv 2602.18455, version 1 of 5 February 2026 and version 7 of 25 October 2026, preprint without peer review · abstracts of both versions read 12 November 2026 · [Source](https://arxiv.org/abs/2602.18455)

**Checked:** 12 November 2026

**Grade:** Experiment · not peer-reviewed · Group: Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited

**Permalink:** https://robert-haase.de/en/evidence.html#wikipedia-aio-rueckgang

---

## aio-deutschland-keywords

**Claim:** In Germany, Google shows an AI Overview for more than half of all keywords: 57.9 percent on 6 November 2026 according to SISTRIX, against 20 percent in mid-November 2025. The last ten percentage points up to half took 52 days.

**What the number does not say:** SISTRIX sells search engine optimisation tools and measures with its own crawls. What is counted is a share of keywords, not of queries or clicks; whether it is weighted by search volume, how large the keyword set is and whether it is desktop or mobile, the post does not say. What is measured is whether an Overview appears, not what it says. **What it adds to the other entries:** the entry on branded searches measures US desktop at Ahrefs; this is the German series. **In detail:** 10 percent on 10 June 2025, 20 percent on 15 November 2025, 30 percent on 10 July 2026, 40 percent on 11 September, 50 percent on 2 November 2026.

**Source:** SISTRIX, Johannes Beus, “AI Overviews jetzt bei über 50 % der Keywords”, 6 November 2026, in German · thresholds and dates from the post · read 16 November 2026 · [Source](https://www.sistrix.de/news/ai-overviews-jetzt-bei-ueber-50-der-keywords/)

**Checked:** 16 November 2026

**Grade:** Measurement · vendor · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#aio-deutschland-keywords

---

## quellenangabe-vertrauen

**Claim:** In Stack Overflow’s 2026 developer survey, 78.6 percent call source attribution important or very important when deciding whether to trust an AI-generated answer to a technical question. For 52.1 percent it is very important.

**What the number covers:** It measures an attitude, not whether respondents actually open sources. Respondents are developers who learned of the survey through stackoverflow.com, the blog or the mailing list and opted in; of the 21,149 who gave their gender, 86 percent are men. The methodology page states no limitations. **What sits beside it:** Stack Overflow itself reports 93 percent, counting “somewhat important” (14.0 percent) as well. The publisher runs a question-and-answer site that AI answers can cite as a source.

**Source:** Stack Overflow, Developer Survey 2026, question on how important source attribution is for trusting an AI answer, 13,945 responses; 30,903 valid responses in total from 169 countries, [methodology](https://survey.stackoverflow.co/2026/methodology) · fielded 23 June to 5 August 2026, the page gives no publication date · [Source](https://survey.stackoverflow.co/2026/knowledge/data/knowledge-source-ai)

**Checked:** 14 December 2026

**Grade:** Survey · vendor · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#quellenangabe-vertrauen

---

## stackoverflow-besuche

**Claim:** In Stack Overflow’s 2026 developer survey, 64.1 percent say they visit the site less for simple questions because of AI; 28.9 percent ask fewer questions. Visiting more are 15.9 percent, to verify something such as the source, and 5.7 percent because AI-generated answers lead them there.

**What the number does not say:** It measures what respondents say about their behaviour, not traffic. Multiple choice, 16,985 responses; 26.5 percent contribute less, 21.8 percent see no change. The survey was promoted through stackoverflow.com, the blog and the mailing list, so people who no longer visit are likely underrepresented. The figure runs against the publisher’s own business. **What sits beside it:** For general questions, 82.7 percent in the same survey use a search engine and 69.9 percent ask an AI agent.

**Source:** Stack Overflow, Developer Survey 2026, question on how AI has changed respondents’ Stack Overflow usage, 16,985 responses, [methodology](https://survey.stackoverflow.co/2026/methodology) · fielded 23 June to 5 August 2026 · [Source](https://survey.stackoverflow.co/2026/community/data/so-change)

**Checked:** 14 December 2026

**Grade:** Survey · vendor · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#stackoverflow-besuche

---

## veraltete-empfehlungen

**Claim:** Asked about mattresses and running shoes for Germany, ChatGPT, Gemini, Google’s AI Mode and Perplexity named Casper in 93 of 1,600 mattress answers in a measurement by the agency SCM, although the brand has not sold in Europe since 2020, and the running-shoe chain Runners Point, closed in 2020, in 40 running-shoe answers.

**What the number does not say:** It is a snapshot of a single day, with self-written questions and without logging in; other questions and logged-in users may get other names. What was counted is the mention, not whether an answer said that the brand or chain no longer exists. Eve Sleep, no longer active in Germany since 2018, appeared in 40 answers. **Where the picture comes from:** The answers mostly link to testing sites and media, test.de in 15.3 percent of all answers, faz.net in 13.3 percent. A brand’s visibility tracks its Google search volume most closely (rank correlation 0.64 across 195 brands), a correlation, not a cause. SCM is an agency for visibility in AI answers and sells exactly this optimisation; the press release on the study is labelled as AI-generated, and the numbers here come from the study page with its method and limits.

**Source:** SCM Creative Management, “Welche Marken empfehlen ChatGPT, Gemini und Co.?” (German), measured 26 November 2026, 200 questions on five product categories, 10 times each on four platforms, 8,000 answers, in German for the German market · press release of 8 December 2026 · read on 17 December 2026 · [Source](https://scm-creative.net/studien/ki-sichtbarkeit-marken-2026-11.html)

**Checked:** 17 December 2026

**Grade:** Measurement · vendor · Group: Open method, not independently checked: vendor and own measurements, surveys, cases, law, standards

**Permalink:** https://robert-haase.de/en/evidence.html#veraltete-empfehlungen

---

## bekannte-marken-bevorzugt

**Claim:** AI search names well-known brands more often: in a measurement by Politecnico di Milano, the most-searched fifth of brands appears 1.4 to 2.8 times as often as the average. In the experiment, the same product page ranks 3.21 out of 5 on average with a real brand and 3.65 with an invented one. Rewriting the text for AI gains 0.02 ranks.

**What the numbers do not say:** The measurement shows a correlation, not a cause. Popularity here means Google searches for the brand name in Italy; a brand may also be named more often because it sells more or fits better. Only brands that at least one engine named 5 times are counted; the factor covers mentions and citations with web search on, for the 683 brands with a known website. The questions were asked on a single day, in Italian and with Rome as the location, through the APIs and not through the apps people use. There is no comparison with classic search. **Web search does not change the pattern:** a brand googled 10 times as often appears in 0.87 more answers out of 100 without web search and in 0.89 more with it. **What the experiment shows:** four models rank five product pages without web search, and only the names or the wording on one page are changed. What counts is whether the model knows the brand, not how well known it is: even a less popular real brand ranks 0.19 above the invented one, while between two real brands there is no statistically reliable difference. The gain from rewriting is statistically indistinguishable from zero. The rewrites added no facts, and two of the three variants follow methods from the paper behind the often-quoted 40 percent figure; whether additional figures or sources help, the study did not test. **A better offer can overturn the advantage:** in an experiment by Chu and Hou, also a preprint, three models given identical details always recommend the real skincare brand and never an invented one; with a rating about 0.075 stars better, the invented one wins half the time. **In detail:** 19,200 answers from GPT-5.5, Gemini 3.6 Flash and Perplexity Sonar to 80 shopping questions on insurance, travel, fashion and beauty, and sport, 1,176 brands; the experiment comprises 38,400 rankings on 24 questions, with DeepSeek V3.2 added. The 95 percent interval of the rank difference runs from 0.23 to 0.69. Two vendor measurements point the same way, in the entries on brand stature and on outdated recommendations; that the page itself explains little was also found by the University of Toronto, as the entry on retrieval shows.

**Source:** Giorgio Monaco, Jacopo Lenti and Francesco Pierri (Politecnico di Milano), “The Popular Get More Popular: Auditing Brand Bias in Generative Search”, arXiv 2611.07614, version 1 of 5 November 2026, preprint without peer review · figures from sections 3 and 4 and appendix B; measurement on 14 October 2026, experiment from 28 October to 3 November 2026 · Xi Chu and YuPeng Hou, “Incumbent Advantage: Brand Bias and Cognitive Manipulation Dynamics in LLM Recommendation Systems”, arXiv 2606.17443, version 3 of 10 October 2026, sections 2.1 and 2.3 ([the Chu and Hou preprint](https://arxiv.org/abs/2606.17443)) · both read 22 December 2026 · [Source](https://arxiv.org/abs/2611.07614)

**Checked:** 22 December 2026

**Grade:** Measurement · not peer-reviewed · Group: Preliminary: not peer-reviewed, single test, forecast, self-reported, beta, or usually miscited

**Permalink:** https://robert-haase.de/en/evidence.html#bekannte-marken-bevorzugt

---

End of file: 34 of 34 entries on AI search. Last entry: bekannte-marken-bevorzugt.
