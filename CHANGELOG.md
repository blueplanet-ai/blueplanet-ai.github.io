# Change log

## Site-wide

### 27 December 2026 — links to sister sites
- **Home page:** the About section and a new footer column link to Blueprint Museum and Little Blue Atlas, Chuhee Lee's two 3D model sites. No report content changed.

### 4 November 2026 — section bar on every report
- **Section bar:** all ten reports now share one pinned bar of section shortcuts. It is built by `assets/report-opener.js` from each page's "In this report" list, appears once that list scrolls away, marks the section being read and hides again near the top. Short bar labels come from `data-short` on the contents links. Added to Agentic AI and the Consumer, Media and Learning, Physical AI, Trip Discovery, One cabin several people, the In-Car AI Assistant Benchmark, the terminal benchmark and What people do on the move.
- **Mega Trends and the Mobility Product Outlook:** their own sticky bars are replaced by an "In this report" list and the shared bar, so all reports match.
- **Mobility Product Outlook:** the region lens is removed (it only dimmed two columns in the comparison tables). "Where the new products are" now shows interactive OpenStreetMap maps (Leaflet 1.9.4) instead of flat latitude–longitude plots; in dark mode the map tiles are darkened with a CSS filter.
- **Other files:** `.gitignore` now ignores Python caches.

### 3 November 2026 — Physical AI and the Rider's Cabin rewritten as a 2026–2031 outlook
- **Replaced** `physical-ai-cabin/` with `physical-ai-outlook/` (no year in the address; the old address is not redirected). New title: "Physical AI Outlook 2026–2031". The October edition covered what physical AI is and how it reaches the car's cabin; this edition is a five-year forecast of physical AI across factories and warehouses, homes and care, and farms, construction, energy and defense, with work, value capture and daily life as the impact lenses.
- **Cabin and driving material** is no longer in the report; it is covered by the Mobility Product Outlook, the In-Car AI Assistant Benchmark and One cabin, several people. Driving appears only as a proof point.
- **Corrections to October figures:** Unitree listed on 19 August, not in July; the IFR 2025 figures are "more than 600,000" installs and China 59%; Gartner's humanoid prediction is "fewer than 20 companies going live in production" by 2028.
- **Other files:** home page (publication card, Start here, map cell, refresh list, What changed), feed, sitemap, README and the 404 list updated; related-report cards on three reports and the cross-links in One cabin, several people now use the new title; `tools/og-cards.json` and `tools/make-covers.py` carry the new social card and cover (columns of squares stepping down).
- **Research:** three-model round (Claude, Gemini, ChatGPT) on one written brief; Gemini's figures that no source supported were dropped. The annual refresh moves from October to November 2027.

### 3 November 2026 — new Shifts report: Trip Discovery Outlook 2026–2031
- **New page** `trip-discovery/`: a forecast of how AI answers and agents, social video and new devices change how people discover, plan and book trips, and decide during them, through 2031, built on the report template (opener, 60-second takeaways, at-a-glance infographic, nine chapters, method and references). Central case "Answers up front, brands at checkout": AI answers, mostly Google's, lead discovery and planning, while travel brands and platforms keep the booking, the payment and the service. Six shifts, the forces that slow them, four scenarios with signposts, the US, Europe and East Asia as three setups, and a short check of how past forecasts fared. 63 references. Includes Alphabet and Booking Holdings third-quarter 2026 results; Expedia, Airbnb, Tripadvisor and Trip.com follow in an update.
- **Home page:** added as the lead publication and "Latest"; added as 04 in Start here (later rows renumbered); the Travel / Shifts map cell now links to it; added to the refresh list (Nov 2027); "What changed" entry added and the oldest row dropped. Media and Learning moves to a standard card with its portrait cover.
- **Other files:** feed, sitemap, README and the 404 list updated; `tools/og-cards.json` gains the report's social-card figures; `tools/make-covers.py` gains the report's cover (four stations on one path, one per role in a booking).
- **Research:** started on 19 October as a study of today's gap between stated and measured AI use for trips and was rescoped before publication to a five-year forecast; that study's verified figures form chapter 1. Claude researched the baseline; Gemini and ChatGPT answered the same written brief; Claude ran its own search and checked their sources; an independent reviewer checked the figures. The method section lists corrections and figures left out.

### 2 November 2026 — Agentic AI and the Consumer rewritten as a 2026–2031 outlook
- **Replaced** `agentic-consumer-2027/` with `agentic-consumer-outlook/` (no year in the address, so later editions keep the link). Title: "Agentic AI and the Consumer Outlook 2026–2031". The October 2026 edition (a 2027 outlook built on current statistics) is condensed into one baseline chapter; the new report is a five-year forecast with a delegation ladder, five shifts, a mobility chapter, three scenarios and signposts. The cover is unchanged.
- **Research:** Claude, Gemini and ChatGPT answered the same written brief; Claude compared the three files, opened the primary pages behind new figures and ran a second pass on automotive, track record, UK regulators and expert views. Unverified items are listed on the page and left out of the text.
- **Link updates only (no restyling):** home page (cards, map cell, refresh list, "What changed"), feed, sitemap, README, 404 list, `tools/og-cards.json`, `tools/make-covers.py` key, and the "Continue down the map" cards and reference entries in the Mega Trends, Trip discovery, Media and Learning, Shared cabin, Mobility, Physical AI and In-Car benchmark pages. The old address is not redirected.

### 1 November 2026 — theme control: System / Light / Dark
- **Fix:** once a reader clicked the old light/dark button, the saved choice overrode the device setting for good, with no way back to "follow the system" (seen in Safari: the site stayed in one theme after the Mac or iPhone changed). The button is replaced by a three-way control: System (monitor), Light (sun), Dark (moon). System clears the saved choice, so the site follows the device again, live.
- **Behavior:** the selected mode is filled and exposed with `aria-pressed`; a previously saved "light" or "dark" keeps working; an invalid saved value is treated as System; other open tabs update when the choice changes. Icon-only, 32 × 34 px buttons, right-aligned at the end of the nav on every page (on report pages at phone width it wraps to its own row). It borrows each page's tokens, so no color tokens changed; dark mode is unchanged.
- **Files:** `assets/theme.js`, `assets/theme.css`, `DESIGN.md` (Page furniture). No page markup, report content, findings or figures changed.

### 1 November 2026 — new Shifts report: Media and Learning Outlook 2026–2031
- **New page** `media-learning-outlook/`: a forecast of how AI, wireless communication and consumer devices change how people in the US use media for entertainment and self-directed learning through 2031, built on the report template (opener, 60-second takeaways, at-a-glance infographic, nine chapters, method and references). Central case "Ask to know, scroll to watch": AI answers become the first stop for information and learning, while entertainment stays in feeds and apps with AI built in. Six shifts, the forces that slow them, four scenarios with signposts, and a short check of how past forecasts fared. 58 references.
- **Home page:** added as the lead publication and "Latest"; added as 03 in Start here (later rows renumbered); the Entertainment / Shifts map cell now links to it, the first report in that column; added to the refresh list (Nov 2027); "What changed" entry added and the oldest row dropped. The terminal benchmark moves to a standard card with its portrait cover.
- **Other files:** feed, sitemap, README and the 404 list updated; `tools/og-cards.json` gains the report's social-card figures. Covers (a point inside rings of squares) are generated by the build script and committed with the page.
- **Research:** started as a US video benchmark and was rescoped before publication to a forecast. Claude gathered expert forecasts, papers and news; Gemini and ChatGPT answered the same written brief; every figure used was checked at the source and again by an independent reviewer, and the method section lists corrections and figures left out. The research round changed the central case.

### 1 November 2026 — infographic export tool
- **`tools/export-infographics.py`:** hides the reading-progress bar (`.rp`) before each screenshot, so re-exports no longer show it across the masthead. Pages now load from a local web server on 127.0.0.1 instead of from disk, so root paths such as `/assets/...` resolve as on the live site. If Google Fonts can't be reached, the tool uses locally installed Newsreader, Saira and IBM Plex Mono and prints a warning for any family that is missing. No PNGs re-exported; no findings or figures changed.

### 31 October 2026 — Daily brief on the site
- **New page** `brief/`: the daily brief's public digest (one to three news stories each weekday, selected and summarized automatically by the `daily-brief` job). Shows the latest edition with its date, each story's section, headline, one-line summary, a "Why it matters" line set apart as interpretation, and an outbound link to the publisher's article; below it, the last 60 days, each expandable in place and linkable as `/brief/#YYYY-MM-DD`. The credit line comes from the digest. Labeled "Automated news · not research" and kept apart from the reports. If the latest digest cannot be loaded the page says "No digest today"; past days hide if the list cannot be loaded.
- **Home page:** a compact "Daily brief" strip above "What changed" (dashed side-project style) with up to three headlines, the edition date, the credit line and a "More →" link; it stays hidden if the fetch fails or the digest is empty. "What changed" entry added and the oldest row dropped; footer link added.
- **Data:** fetched in the browser from the public Cloud Storage bucket (`digest/latest.json`, `digest/index.json`, `digest/YYYY-MM-DD.json`); nothing is committed daily. The name "Daily brief" and the "Why it matters" label avoid the site's "Signals" research layer.
- **Other files:** sitemap gains `/brief/`; footer link from Method and the eight reports. No feed entry. No findings or figures changed.

### 24 October 2026 — Gate Games linked from the site
- **Home page:** Gate Games, a side project, is linked from the Travel / Signals map cell (quieter dashed style, own hover preview with a Play link, passed through to the phone list) and from a small card under the Opportunities brief; "What changed" entry added and the oldest row dropped.
- **The terminal benchmark:** a third "Continue down the map" card links to the game.
- **Media:** light and dark screenshots of the game in `media/`, switched with the theme toggle as well as the system setting. The game lives in its own repo (`blueplanet-ai/gate-games`) at `/gate-games/`. No findings or figures changed.
- **DESIGN.md:** "What changed" holds four rows, matching the page. Sitemap `lastmod` and the report's `dateModified` updated; no feed entry for the game.

### 23 October 2026 — The terminal benchmark: full names for codes
- **Hover expansions:** airport codes, region tags (NAM, EUR, APAC, ME) and acronyms (ACI, IATA, CAA, PUP and others) on `terminal-benchmark/` are wrapped in `<abbr>` and show their full name on hover or tap, in a tooltip that reuses the In-Car AI Assistant Benchmark's `.tip` style; a dotted underline marks them. 144 codes in all; text inside links and citations is unchanged.
- **Airport key:** the Method section gains a table of the 28 airports by region (code, airport, city), linked from the scope paragraph; the report's change log notes the update. No findings or figures changed.

### 23 October 2026 — new Signals report: The terminal benchmark
- **New page** `terminal-benchmark/`: a global benchmark of what people do in airport terminals and what 28 leading airports offer for that time, built on the report template (opener, 60-second takeaways, at-a-glance infographic, four chapters, method and references). A 16 by 7 matrix of activity measures by region, filled only from data collected in the last ten years and rated by how well each cell is measured: 20 of 112 cells have a measure, 3 are strong, and Latin America and Africa have none. Chapter 3 lists 27 featured services, each checked on an operator or official page in October 2026.
- **Home page:** added as the lead publication and "Latest"; added as 07 in Start here (the brief moves to 08); the Travel / Signals map cell now also links to it; "What changed" entry added and the oldest row dropped to keep the count unchanged. What people do on the move moves to a standard card with its portrait cover.
- **Other files:** feed, sitemap, README and the 404 list updated; `tools/og-cards.json` gains the report's social-card figures. The cover (the matrix drawn as dots) is generated by the report's own build script and committed with the page; `tools/make-covers.py` is not changed. The infographic PNG was exported with the reading-progress bar hidden; `tools/export-infographics.py` does not hide `.rp`, so a re-export with the tool as is may show the bar across the masthead.
- **Research:** Claude, Gemini and ChatGPT answered the same research prompts independently; their answers were compared and every figure and service used was checked at the source. They are credited on the page, and the method section notes the problems found in each input.

### 21 October 2026 — new Signals report: What people do on the move
- **New page** `on-the-move/`: a US benchmark of what people do while traveling, built on the report template (opener, 60-second takeaways, at-a-glance infographic, three chapters, method and references). A 13 by 13 matrix of modes and states by activity measures, filled only from US data collected in the last ten years and rated by how well each cell is measured; cells with no source are left as gaps. 11 of 169 cells have a measure, 2 are strong; buses, trains, subways and planes in flight have none.
- **Home page:** added as the lead publication and "Latest"; added as 06 in Start here (the brief moves to 07); the Travel / Signals map cell now links to it; "What changed" entry added.
- **Other files:** feed, sitemap, README and the 404 list updated; `tools/og-cards.json` gains the report's social-card figures. The report's cover is the matrix drawn as dots and is committed with the page; `tools/make-covers.py` is not changed.
- **Research:** Claude, Gemini and ChatGPT were used as a research team and are credited on the page. Findings from older studies and from unsourced model output were excluded; the page lists what was left out and why.

### 18 October 2026 — content fixes from the site audit
- **Physical AI and the Rider's Cabin:** all 24 headquarters shown on the map are now cited (references 78-101); Figure AI is shown in San Jose; Apollo Go Q2 rides are worded "at least about 0.9 million"; the edition is marked as updated 14 October.
- **Agentic AI and the Consumer:** first-person wording replaced with "the author".
- **Mega Trends Outlook 2040:** "notes" became "sources reviewed" in captions and charts.
- **Mobility Product Outlook:** a note says some statements look past 2031 and will be revisited at the October 2027 refresh.
- **Home and Method:** numerals in descriptions; clear wording that one-time briefs are not refreshed.
- Sitemap `lastmod` and each page's `dateModified` set to match.

### 18 October 2026 — site polish: spelling, type, contrast, theme toggle
- **Spelling and typography:** American spelling throughout (about 140 changes); straight quotes became curly on four pages; money in prose is spelled out ("3 billion dollars") while tables, charts and labels keep bn/m/tn; report `<title>`s end with the author name; the home `og:title` is plain and `og:type` is set; footers say "any company or organization named"; full report names are used in cards, lists, references and the Method table. "U.S." in official study names is left as published. No findings or figures changed.
- **Type scale:** Mega Trends rem sizes and the 14.5 px, 12.5 px and sub-12 px sizes on Mega Trends, Mobility and Physical AI moved onto the 12-24 px scale.
- **Contrast (light mode only):** `ink-2` is now #344145 and `ink-3` #4E5B5F; small teal labels and numerals use the new `--signal-text`. Other light-mode text fixes: `--warn` is #9A4A1F, `--s4-ink` is dark on the mid-teal score cells, Mobility's Europe and China text and Mega Trends' flag, T1 and T2 colors reach 4.5:1. Dark mode is unchanged.
- **Home:** the About text is updated; a "What changed" strip lists the three latest updates.
- **Back link:** "← All publications" above the header on every report and Method.
- **Dark mode contrast (at your request):** dark `ink-3` is #8C9A9D everywhere, score-cell and Mega Trends badge text now reach 4.5:1 in dark too. Only text colors changed; backgrounds and fills are as before, apart from Mega Trends T1 and Benchmark score-cell text.
- **Infographics:** the six at-a-glance PNGs and social previews were re-exported to match the text changes.
- **Structure and accessibility:** `<main>` added to four reports; Method gets a visible keyboard focus ring.
- **New:** theme toggle (`assets/theme.js`, `assets/theme.css`), branded `404.html`, JSON-LD on every page, and a "Headline finding" line under each at-a-glance infographic (existing summary text, not new claims).

### 18 October 2026 — first opportunity brief: One cabin, several people
- **New page** `shared-cabin/`: the first Opportunities brief, built on the report template (opener, 60-second takeaways, at-a-glance infographic, seven chapters, method and references). It answers the eight template questions, sizes the shared-cabin problem in the US against congestion, distraction, phone integration, EV charging and in-flight entertainment, and lists concepts from the US, Europe, China, Korea and Japan.
- **Home page:** the brief is the new lead publication and "Latest"; added as 06 in Start here; the Mobility / Opportunities map cell now links to it; the Opportunities section shows the filled eight-question card instead of the placeholder; not added to the follow list because it is a one-time brief and will not be refreshed.
- **Shared code:** `assets/report-opener.js` gains the `opp` (Opportunities) icon, the same drawing as on the home page. `tools/make-covers.py` gains a `shared` motif drawn from the brief's comparison (hours a year per person: passenger, congestion, flying); other covers are unchanged. `tools/og-cards.json` gains the brief's social-card figures.
- **Cross-checked before release:** the brief was fact-checked against primary sources. Corrections: occupancy is worded as average vehicle occupancy (DOE words it per trip; FHWA tables the same figures as mileage-weighted), the AFEELA 1 is marked cancelled (March 2026), the Hyundai 20 million target is attributed to Pleos Connect, the USDOT $21.80 is labelled all-purpose with the $20.10 personal rate shown, the unverifiable AirConsole four-million claim was removed, the Li Auto voice figures were corrected to the Chinese-language source (front passengers above 72%, rear above 44%; the English trade report had attributed the 72% to the driver), and two US examples were added (Apple Vehicle Motion Cues, Chrysler Pacifica rear screens). The credit line now mentions the cross-checks. Absolute claims ("nobody counts its cost", "the whole answer does not exist") were bounded to the sources reviewed, the dollar value of passenger time is labelled illustrative, the average-speed flag no longer claims NHTS implies about 20 mph, the passenger-hours range was widened to 70 to 104 (speeds of 25 to 37 mph), and the congestion comparison now says comparable in scale rather than larger. Added: evidence labels (Shipped, Reported, Company claim, Announced, Patent, Cancelled) on the concept table; the 35% passenger-screen finding and the University of Michigan one-in-three estimate are worded as narrowly as their sources allow; and an "Illustrations to spark your own ideas" block with three author's illustrations and six questions for any solver, labelled as not validated. The brief is now about 14 minutes. A further pass added a note that the time value is unlike congestion's measured cost, a "who may ask for what" rule and question, a gentler-drive-modes pairing in the family wedge, and a labelled idea for content-platform payments.
- **Author's framing added after a further review:** a labelled coordination-problem framing in the Summary, a list of hypotheses on why no whole answer exists yet, a table of tests that would weaken the case, a user/buyer/distributor question, and a line that passenger hours are exposure, not unmet need. The $0.47 to $0.69 trillion value-of-time figure was moved from the size table to the arithmetic note, labelled illustrative. Reading time is now about 16 minutes.
- Feed, sitemap and README updated. Infographic PNG and social preview exported with `tools/export-infographics.py shared-cabin`.

### 17 October 2026 — infographics re-exported on the Sage ground
- The five "at a glance" PNG infographics were re-exported with the Sage paper ground and the 12 px type floor, so they match the pages. They are taller than before (roughly 50 to 190 px at 2x) because of the type-scale change. The social preview images are unchanged: they use the dark design, which did not change.

### 17 October 2026 — design system document
- Added `DESIGN.md` at the repository root: tokens, type scale, accessibility rules, page furniture, map method and the pre-PR checklist. No site files changed.

### 17 October 2026 — sage paper tone, readability and polish
- **Paper tone (light mode).** The page ground changes from the near-white grey-green to a soft sage paper: ground #EBF0E6, cards and bars #F4F7F0, second surface #E0E7DA, rules #CDD6C6 and #B3BFAB. Colour tokens only, on all seven pages and in `assets/report-opener.css`. Dark mode and the print stylesheet are unchanged.
- **Small grey text** (`--ink-3`, `--muted`, `--ro-ink-3`) darkens from #6B787C to #5A676B so it keeps at least 4.5:1 on the new surfaces. In a local scan the home page went from 59 to 5 text nodes under 4.5:1, and the report pages from 166–441 to 8–81. The remaining ones are mostly small teal and orange accent labels and numerals, left as designed.
- **Home page map** no longer makes the page scroll sideways at tablet widths (it overflowed at 712 and 768 px). The map now scrolls inside its own frame.
- **Type scale.** Page text and labels set in CSS no longer go below 12 px, and sizes snap to 12, 13, 14, 15, 16, 18, 20, 22 and 24 px. Chart labels drawn by script, SVG text and `em` sizes are unchanged.
- **Skip link and browser theme colour** on every page (`theme-color` follows light and dark).
- **Polish.** A very faint paper grain behind the light-mode ground; a quiet fade between pages in browsers that support cross-page view transitions; a thin reading-progress bar on the five reports; the "How topics are found" figure draws once when it scrolls into view. Grain is off in dark mode and in print, and the figure animation and page fade are off with reduced motion.
- Physical AI cabin: the "Where the players are based" panels now sit on a simplified inline basemap (land and country borders, Natural Earth public domain, about 60 KB, no external requests) projected with the same function as the pins; follows light and dark tokens.
- Static PNG infographics and social previews were not re-exported and still show the previous ground colour. Re-run `tools/export-infographics.py` to update them.

### 17 October 2026 — home page eyebrow
- The line above the headline now reads "Independent research · AI, Mobility, Experience" (was "Technology, Mobility, Travel").
- Matching wording in the home page's search description and social-card description, the audience line under the intro ("For people building products in AI, mobility and experience") and the RSS feed description. The headline, intro paragraph, map domains and method-page thesis are unchanged.

### 17 October 2026 — Mobility Product Outlook: Zoox diagram legend
- The "seat touchscreen" legend overlapped the vehicle outline in the Zoox cabin diagram. It now sits in its own row below the diagram. No data changed.

### 17 October 2026 — Mobility Product Outlook retitled 2026–2031
- The title and horizon label change from 2026–2036 to 2026–2031, matching the Shifts layer (one to five years). Updated on the report, home page, feed, README, social card and infographic, in the Physical AI reference list and in the "Continue down the map" cards on the other reports.
- The report text is unchanged. Passages that look beyond 2031 (the framework's 2030–2036 view, the 2031–2036 technology timings, adoption by 2036) are to be reviewed at the October 2027 refresh. The page URL is unchanged.

### 17 October 2026 — chapter openers, "Continue down the map", refreshed images (visual refresh, part 3 of 3)
- Every numbered chapter now opens the same way: an outlined numeral, the title in Newsreader, a one-sentence thesis and a "Chapter n of N" progress bar. Agentic AI (8 chapters), Physical AI (6), the benchmark (5) and the three Parts of the Mobility Product Outlook use it; the Mobility Part intro sentences are the theses.
- Mega Trends: each trend header now shows the numeral in the trend's colour, the existing thesis, the author's four scores and total, and one headline figure. The headline figure is the trend's first key figure moved up, so no figure was added or changed.
- The other chapter theses restate each chapter's own text and add no new figures. Chapters keep their previous headings (numbering moved into the numeral); anchors and ids are unchanged.
- New **Continue down the map** block at the end of every report: three related reports with cover, layer and research question, plus a "Follow new editions" band (RSS, LinkedIn). Next refresh dates stay on the home page only, so they are updated in one place.
- Infographic PNGs and 1200×630 social previews re-exported for all five reports (`tools/export-infographics.py`).
- Styles are in `assets/report-opener.css` (`.co`, `.rn`, `.rn-follow`). Printing hides the follow band.

### 17 October 2026 — "How this research is made" page
- New page at `/method/`: independence, how topics are chosen, source order, how AI is used, the Fact / Interpretation / Hypothesis labels used in each report's 60-second summary, scoring scales, refreshes and corrections, licence and citation. Written only from practice already stated on the site.
- Linked from the home page About section and footer, and from every report's footer. Added to `sitemap.xml`.

### 17 October 2026 — home page: Start here, research questions, compact Opportunities
- New **Start here** section under the hero: the five reports in reading order (forces, then shifts, then signals), each with its layer and its scope as stated in the report. Also linked from the top bar and footer.
- Each publication card now shows the report's one-line research question, the same wording as in the report opener.
- Screen readers now hear which report a "Read the report" link opens (map preview and Latest strip); the card-level duplicate is hidden from them because the whole card is already the link.
- Opportunities is compacted while no briefs are published: one short block listing the questions every brief will answer. The full template returns once briefs are published.
- New section order: hero and Latest, Start here, the map, publications, how topics are found, Opportunities, About, Follow.
- Headline and intro unchanged.

### 17 October 2026 — report openers and 60-second summaries (visual refresh, part 2 of 3)
- Every report now opens with the same block: the site's top bar (replacing the "All publications" strip), the report's cover, layer and domain tags, the title in Newsreader, the existing standfirst, a one-line research question, a scope list (taken from each report's former "stamp" box), byline, reading time (not shown for the benchmark), data-as-of date, next refresh and a link to the change log, plus **Cite** (copies the citation), **Share**, **Infographic (PNG)** and **References** buttons and a "Cite as" line.
- New **The report in 60 seconds** band on every report: three takeaways, each restating text already in the report's summary with its source linked, and labelled **Fact**, **Interpretation** or **Hypothesis**. No figures were added or changed.
- An "In this report" contents list on the Agentic AI, Physical AI and benchmark pages. Mega Trends and the Mobility Product Outlook keep their sticky section bars; on Mega Trends the ranking panel moves from the hero to just below the 60-second band.
- Report titles and section headings now use Newsreader, matching the home page; small headings, labels and data stay in Saira and Plex Mono.
- Anchors added for linking: each report's change log (`#changelog`) and references (`#refs`); Mega Trends and Mobility Product Outlook references are numbered anchors (`#ref-N`); five benchmark sections now have ids.
- The Agentic AI and Physical AI pages had no suggested citation; their "Cite as" lines follow the format used on the other three reports.
- Shared styles and script: `assets/report-opener.css`, `assets/report-opener.js`. Printing hides the top bar and buttons and prints the 60-second band in light colours.

### 17 October 2026 — editorial home page, icon set and report covers (visual refresh, part 1 of 3)
- Home page redesigned as an editorial front page. Titles and section headings now use Newsreader; Saira stays for labels, navigation and data. No copy was rewritten except the map's empty cells ("Coming" is now "Planned"; the Mobility opportunity cell reads "First brief in progress").
- New top bar with section links and a Follow link.
- New hero image: an editorial illustration of a rider on a train, generated with Gemini and labelled "AI-generated illustration (Gemini)". It replaces the "route" pictogram. Its request and settings are recorded in `media/prompts.md`, which will list every AI-generated item on the site.
- The home page social preview (`og-image.png`) now uses the same image, with the title and the same label.
- New drawn figure, the "journey line": car, rail, robotaxi and plane, with a shaded band for attention that is free to spend as people move from driving to riding, labelled as illustrative, not to scale. It opens "How topics are found".
- A "Latest" strip under the hero, built from the first publication card.
- One icon set (24 × 24 grid, 1.6 stroke) for domains, layers, lenses and reader actions, used in the map, filters, tags and lenses.
- Map: layer icons on each row; pointing to a report shows a preview (cover, description, data-as-of date) beside the map on wide screens; on phones the map becomes a stacked list by layer, with the same domain filter.
- Publications: lead story plus a list, each with cover art. Reading time is shown for the four research reports (estimated from rendered text at 230 words a minute, excluding tables and references); none is shown for the benchmark.
- Cover art for every report (`<report>/cover.svg`, `<report>/cover-wide.svg`), drawn by `tools/make-covers.py` from each report's own structure: Mega Trends' seven arcs are sized by each trend's score out of 20; the Mobility Product Outlook has twelve spokes for its twelve dimensions; the benchmark has 21 dots in 7 columns. The Agentic AI and Physical AI covers are abstract. Re-run the script if a score or count changes.
- New "Follow new editions" band (RSS and LinkedIn, with each report's next refresh) and a three-column footer. No email sign-up.
- Report pages are unchanged in this update; they follow in parts 2 and 3.

### 15 October 2026 — at-a-glance infographics, report previews and home page visuals
- Every report now opens with an **At a glance** section: a one-page infographic built in the page from the report's own data, so it follows light and dark themes and fits a phone. Each has a downloadable PNG (`<report>/<report>-at-a-glance.png`). No figures were added or changed; every number is read from data or text already in the report and links back to its source or reference.
- Every report has its own 1200×630 social preview (`<report>/og-image.png`) with matching Open Graph and Twitter tags. The site-wide `og-image.png` stays for the home page.
- Home page: a "route" pictogram in the masthead showing how many reports sit in each layer (counted from the map), domain icons in the map header, lens icons, and a preview image on each report card.
- The infographic PNGs and preview images are static renders. Re-export them whenever a report's data changes: `python3 tools/export-infographics.py [report-folder ...]` (needs Python with Playwright and Chromium). Card figures for the previews live in `tools/og-cards.json`.

### 13 October 2026 — print styles, feed, sitemap and social preview
- Print styles on the home page and all four reports: the page prints as a clean light copy whatever the reader's colour theme, without navigation or filter controls, with wide tables fitted to the page and collapsed sections opened. Source URLs are printed after the links in each reference list. Use the browser's Print → Save as PDF.
- Added an RSS feed (`feed.xml`), `sitemap.xml` and `robots.txt`, linked from the head of every page, with an RSS link in the home page About text.
- Added a favicon (`favicon.svg`, `apple-touch-icon.png`) and a 1200×630 social preview image (`og-image.png`) with Open Graph and Twitter large-image tags on every page.
- Feed items use each report's data-as-of date as the item date. Add an item to `feed.xml` and a URL to `sitemap.xml` whenever a report is added or refreshed.

## Home page

### October 2026 — restructured around "Time and attention on the move"
- New thesis headline: mobility, travel and what people do with their time on the way are treated as one connected space.
- Eyebrow changed to "Independent research · Technology, Mobility, Travel".
- A "so what" line under the thesis for readers who want the point first.
- New map (layers × domains) as primary navigation: Forces, Shifts, Signals and Opportunities against Shared, Mobility, Travel and Entertainment. Existing reports placed; empty cells marked "Coming".
- Report cards tagged by layer and domain, with a domain filter.
- Opportunities section shows the brief template, including a potential-versus-complexity score; no briefs published yet.
- "How topics are found": six lenses (time, attention, state of mind, social context, space, transitions), placed after the reports and opportunities.
- Short author bio added to About.

## Physical AI Outlook 2026–2031 (previously Physical AI and the Rider’s Cabin)

### 3 November 2026 — rewritten as a 2026–2031 outlook
- Replaced the cabin edition with a five-year forecast at a new address; see the site-wide entry for details. Entries below describe the October edition.

### 15 October 2026 — at-a-glance infographic
- New At a glance section at the top (Tesla, Waymo, Baidu and humanoid anchors, the Waymo growth bars, the adoption ranking, Apollo Go, humanoid and venture charts and the three cabin stages, all read from the sections below), with a PNG download and a per-report social preview. No figures changed.

### 14 October 2026 — additions after cross-checking a second draft
- Added Google DeepMind Gemini 4 Argon (13 Oct 2026), Wayve GAIA-3, Winverse AI, ITU-T Recommendation F.748.66, BMW Virtual Factory figures and Qualcomm automotive figures, each with a dated source.
- Added a "traditional automation" row to the related-terms table and a table on ISO 26262 and ISO 21448 (SOTIF) for cabin agents.
- Claims from an AI-generated draft that could not be confirmed (a 2,000 TOPS Snapdragon Ride Flex figure, a BCG definition, "GAIA-4", Winverse as DeepSeek's robotics arm) are not used; this is stated in the page's flags.
- London added to the player map. No existing figures changed.
- Research-assistance credit updated to name Gemini (Google) alongside Claude (Anthropic), consistent with the home page.

### October 2026 edition — first release (data as of 13 October 2026)
- New report under Shifts / Mobility: a definition of physical AI (published definitions plus the author's working definition and a stack diagram), the main players across the stack globally, a ranking of the most-used products by measurable adoption, and applications in the car with the cabin and rider experience as the main lens.
- Cabin section covers who is already there, the separated-versus-unified agent choice, EU and Euro NCAP occupant-sensing rules, a "why not just the phone?" comparison and neutral opportunity angles. Driving and factory uses are covered more briefly.
- Baidu's H1 2026 driverless rides (2026 Interim Report) and Euro NCAP's occupant-monitoring points (protocol v1.2) re-checked against primary documents on 13 October 2026.
- Open flags are listed on the page, including conflicting humanoid shipment counts and an unset refresh date.

## Agentic AI and the Consumer: 2027 Outlook

### 15 October 2026 — at-a-glance infographic
- New At a glance section at the top (the autonomy cliff, AI-referred traffic by sector, car-buyer intent versus action, the 2027 read and the watch list, all read from the sections below), with a PNG download and a per-report social preview. No figures changed.

### 14 October 2026 — research credit
- Research-assistance credit updated to name Gemini (Google) alongside Claude (Anthropic), in the byline, the About text and the credit flag. No figures or conclusions changed.

### October 2026 edition — first release (data as of 11 October 2026)
- New report on how agentic AI changes what consumers trust, delegate, buy and feel through 2027. General-consumer lens, with automotive and mobility as a dedicated section and a US, EU and China comparison.
- Four enterprise-side figures carried over from earlier working research were not confirmed against primary sources and are not used; this is stated on the page.
- Open flags are listed on the page for the author to decide, including the next refresh date.

## Mobility Product Outlook 2026–2036

### 15 October 2026 — at-a-glance infographic
- New At a glance section at the top (headline tiles, the product-definition shift, the top eight of the fifteen-technology ranking, who leads by region, OTA and data-concern by market, and the milestone timeline, all computed from the page's own data), with a PNG download and a per-report social preview. No figures changed.

### October 2026 edition — first public release (data as of 11 October 2026)
- Published as an independent public report on how consumer electronics and customer expectations are redefining the car, for a general audience.
- Part 1: seven lessons from consumer electronics, customer expectations in six markets (US, Germany, China, Japan, South Korea, India; Deloitte 2026), and the wider context linked to the Mega Trends Outlook 2040.
- Part 2: a twelve-dimension product-definition framework, eight real vehicles and platforms that preview it, three clearly labelled illustrative concepts, and a robotaxi and shared-cabin section.
- Part 3: the ranking of fifteen technologies (data as of 3 October 2026), eight deep dives, a US/Europe/China comparison, charts and a schematic map.
- No company-specific recommendations; observations are written for the industry as a whole. Research flags list source conflicts and unverified items.
- Added author, research-assistance credit (several AI models, mainly Claude), licence (CC BY-NC 4.0), disclaimer and next scheduled refresh (October 2027).

## Mega Trends Outlook 2040

### 15 October 2026 — at-a-glance infographic
- New At a glance section at the top: seven trend cards (sourced anchor figure plus the four 1–5 scores), links per trend from the 25 mapped interactions, the four scenarios with the 2026 marker, and near, mid and far milestones, all computed from the page's own data. PNG download and a per-report social preview added. No figures changed.

### 13 October 2026 — method clarification
- Section 02 now defines what each of the four scoring criteria (impact, certainty, speed, breadth) measures. No scores, figures or conclusions changed.

### October 2026 edition — first public release (data as of 1 October 2026)
- Published as an independent public report: seven mega trends for 2026–2040 across society, economy, technology, climate and geopolitics, scored on impact, certainty, speed and breadth.
- Includes near/mid/far horizon outlooks, a 25-link interaction map, a dated milestone roadmap, four scenarios, wildcards, methods and caveats, and 130 references.
- AI-regulation details (EU AI Act timing, US executive order, China labelling rules) omitted because no official source was retrieved; the public page carries a short Known limitations list instead of the working research flags.
- Seventeen headline figures re-checked against official sources on 1 and 11 October 2026. McKinsey adoption figures re-attributed to its *State of AI* survey (25 Aug 2026); Swiss Re wording changed to its stated 49% insured share; IEA export-control exposure stated as per year and outside China.
- Added author, research-assistance credit (Claude, Anthropic), licence (CC BY-NC 4.0), disclaimer and next scheduled refresh (October 2027). Sector implications are written for the industry as a whole, not for any company.
- Research-assistance credit names several AI models (Claude, Gemini, ChatGPT) on this page, the other reports and the home page.

## In-Car AI Assistant Benchmark

### 1 December 2026 — watch-list check (data as of 1 December 2026)
- Rivian: its Q3 2026 earnings presentation (29 October 2026, SEC Exhibit 99.2, slide 8) says Rivian expanded its Volkswagen joint venture, "licensing elements of our AI Voice Assistant technology". No Volkswagen vehicle, fees or timing disclosed. The Rivian entry note is updated, and the open watch-list item on Rivian licensing is replaced by "which Volkswagen Group vehicle first uses Rivian's assistant technology". Sources: Rivian (official) and TechCrunch (trade press).
- VW Group China: CarNewsChina (25 November 2026) reports VW saying a voice assistant has run on CEA models since Q3 2026; VW has not confirmed it is the agentic assistant or that it is on the ID. AURA T6. Entry status and watch-list item updated; scores stay provisional.
- SoundHound: Q3 2026 results (5 November 2026) list OASYS Edge as launched and report a minimum-guarantee agreement with an unnamed tier-one Chinese automotive supplier. No automaker deployment named; watch-list item updated.
- GM: GM's own GM Forward release (21 October 2026) added as a source. The OnStar AI Assistant is still "in the coming months".
- Rechecked with no material change: BMW beyond the iX3, Alexa Custom Assistant on NVIDIA DRIVE AGX, Huawei Active Suggestion 2.0, Mercedes C-Class, Ford and Volkswagen in 2027. Other entries remain as checked to 11 October 2026.
- "Data as of" moved to 1 December 2026 on the page, the home card, the README and the citation. Home "What changed" gains an entry and drops its oldest row. Five sources added to the registry. No scores changed.

### 1 November 2026 — watch-list check (data as of 1 November 2026)
- GM: announced its own assistant, the OnStar AI Assistant ("Hey OnStar"), on 21 October 2026. It reaches the 2027 Cadillac LYRIQ first by over-the-air update, then the Chevrolet Silverado 1500 and GMC Sierra 1500; a unified OnStar app follows in 2027. The GM entry, its use-case row and the watch-list item are updated. Sources: TechCrunch and The Letter Two (21 Oct 2026), both trade press.
- Other watch-list items rechecked with no material change: VW Group China CEA agents, BMW beyond the iX3, SoundHound OASYS Edge, Alexa Custom Assistant on NVIDIA DRIVE AGX, Huawei Active Suggestion 2.0 (still Q1 2027), Mercedes C-Class, Ford and Volkswagen in 2027, and Rivian licensing. Other entries remain as checked to 11 October 2026.
- "Data as of" moved to 1 November 2026 on the page, the home card, the README and the citation. Home "What changed" gains an entry and drops its oldest row. No scores changed.

### 15 October 2026 — at-a-glance infographic
- New At a glance section at the top: headline tiles, the capability index for all entries with the median, average capability by architecture and mean score per dimension, all computed from the benchmark data. PNG download and a per-report social preview added. No scores changed.

### October 2026 edition — first public release (data as of 11 October 2026)
- Published as an independent public report. Added author, research-assistance credit (Claude, Anthropic), licence (CC BY-NC 4.0), disclaimer and next scheduled refresh (mid-January 2027).
- Removed company-specific recommendations; findings are written for the industry as a whole.
- Research-assistance credit updated to name several AI models (Claude, Gemini, ChatGPT).
- The summary chart now ranks all 21 entries, and the routes table covers four architectures.
- Refreshed to 11 October 2026:
  - BMW Launching → Shipping. The assistant has been live in iX3s in Germany since spring 2026, and US deliveries began in September.
  - Rivian Assistant is now on R2 (software 2026.36).
  - Grok extended to Israel and the UAE.
  - VW's ID. AURA T6, the first CEA model, launched on 20 September.
  - The Kia Sorento (India) assistant is powered by SoundHound.
  - Huawei's OTA roadmap and SoundHound OASYS Edge added to the watch list.
  - Toyota re-sourced to its 2022 in-house assistant release.
- No scores changed.

### 27 September 2026 — refresh
- Added use-case highlights: per-company features, verbatim example requests where published, limits, an evidence label, an evidence grid and a shared Google built-in card.
- Added Volkswagen Group China (CEA agentic AI) as the 21st entry, scored provisionally on announced specification.
- Added a fifth archetype, "In-house, pre-generative", and moved Toyota/Lexus into it after official sources confirmed its agent is built in-house and no LLM cockpit assistant has shipped.
- Rescored Ford (no GenAI → shipping), Rivian edge 2→4, Li Auto vehicle control and personalization 4→5, Lucid edge 2→3, Tesla OEM control 4→3 and Toyota OEM control 3→4.
- Corrected NIO personalization 5→4. Removed the Stellantis "brand personalities" claim. Dropped Li Auto "MindGPT 3.0". Restored Huawei "MoLA 2.0" with Huawei's own page as the source.
- Re-sourced to official domains first, with sources labelled by type.

### 12 September 2026 — first compilation
- Assessed 20 assistants across seven capability dimensions plus OEM control of the stack.
