---
aliases:
  - OSINT
  - Open Source Intelligence
---
# Tools

See [[OSINT Tools]].

# Watched

- Meta de Choc: interview d'une détective qui dit beaucoup utiliser l'OSINT.
- Video from Mr Ethical Hacker on [6 Hidden OSINT tools](https://youtu.be/3EybT8SMEo8?si=X-ruTiFsUeaOeiZe)
- Docu Micode sur l'affaire Gripal
# Infos

OSINT stands for **Open Source Intelligence** — the practice of collecting and analyzing information from publicly available sources to produce actionable intelligence. "Open source" here doesn't mean software; it means anyone can legally access the information without special permissions, hacking, or insider access.

## What counts as OSINT?

The sources are broader than people often realize:

- **The web**: news sites, blogs, forums, social media, leaked databases, archived pages (Wayback Machine)
- **Public records**: court filings, corporate registries, property records, patents, government databases
- **Geospatial data**: satellite imagery (Google Earth, Sentinel Hub), street view, flight/ship trackers (ADS-B Exchange, MarineTraffic)
- **Technical data**: DNS records, WHOIS, IP info, exposed devices (Shodan), certificate transparency logs
- **Media analysis**: photos, videos (extracting metadata, geolocating, verifying authenticity)
- **Academic/grey literature**: research papers, think tank reports, leaked documents

## Who uses it?

Journalists (Bellingcat is the famous example), law enforcement, intelligence agencies, corporate security teams, fraud investigators, threat intelligence analysts, human rights researchers, and increasingly anyone doing due diligence on people or companies.

## How to actually get good at it

**Start with the foundations.** Learn how the internet works under the hood — DNS, IP addressing, how social platforms structure data, how search engines index content. Without this, you're just typing things into Google. Michael Bazzell's _Open Source Intelligence Techniques_ (currently in its 11th edition) is the standard reference; his site inteltechniques.com has free tools too.

**Master advanced searching.** Google dorking (operators like `site:`, `filetype:`, `intitle:`, `inurl:`) is genuinely a skill. Same for searching specific platforms — knowing how to query GitHub, archive.org, or a country's corporate registry effectively separates beginners from competent practitioners.

**Practice on structured challenges.** This is the single fastest way to improve:

- **Sofia Santos' OSINT exercises** and **OSINT Dojo's Sakura Room** on TryHackMe for beginners
- **GeoGuessr** trains your eye for geolocation (road signs, vegetation, architecture, license plates)
- **Quiztime** posts weekly verification puzzles on X/Twitter
- **Bellingcat's online investigation toolkit** and their published case studies — read how they geolocated airstrikes or identified GRU officers, then try to replicate the technique

**Build a methodology.** Good OSINT isn't random clicking. Define your question, plan your sources, document everything as you go (screenshots with timestamps, archived URLs), and separate what you _know_ from what you _infer_. Sloppy work leads to misidentifying people, which causes real harm.

**Learn verification.** Reverse image search (Google Lens, Yandex — Yandex is often better for faces and obscure images, TinEye for finding earliest appearances), EXIF metadata, shadow analysis for time-of-day in photos, cross-referencing claims across independent sources. Assume things are fake until verified.

**Pick up adjacent skills.** A bit of Python for scraping and automation, basic SQL for working with leaked datasets, and command-line comfort will multiply what you can do.

## A few things to keep in mind

OSINT lives in an ethical gray zone. Just because information is _accessible_ doesn't mean collecting and aggregating it is harmless — combining benign data points can deanonymize someone or enable stalking. Most jurisdictions have laws around scraping, computer access, and privacy (GDPR is strict). Get familiar with what's legal where you operate, and develop your own ethical lines early. Serious practitioners think hard about who could be hurt by their work.

Also: stay safe yourself. Use a separate research environment (a VM or dedicated browser profile), a VPN when appropriate, and don't log into your personal accounts while investigating. Sock puppet accounts for social media research are standard practice.

If you want, I can go deeper on any specific area — geolocation techniques, social media investigation, corporate research, or building out a learning roadmap with concrete week-by-week exercises.

# Google dorking

Google dorking (also called Google hacking) is the practice of using advanced search operators to surface information that normal searches miss. The operators have been around since Google's early days, but most people never use them — which is exactly why they're powerful for finding things others overlook.

The technique is legal (you're just searching Google), but using what you find can cross legal and ethical lines fast. More on that below.

## The core operators

**Restricting where to search:**

- `site:example.com` — only results from that domain. `site:gov.uk` works for whole TLDs.
- `inurl:admin` — the URL must contain "admin"
- `intitle:"index of"` — the page title must contain that phrase
- `intext:password` — the body must contain "password"

**Restricting what to search:**

- `filetype:pdf` (or `ext:pdf`) — only PDFs. Common useful filetypes: `pdf`, `docx`, `xlsx`, `csv`, `txt`, `log`, `sql`, `xml`, `conf`, `bak`
- `"exact phrase"` — quotes force an exact match
- `-word` — exclude results containing that word
- `*` — wildcard (one or more words)
- `OR` (capitalized) — match either term
- `()` — group terms

**Time and location:**

- `before:2024-01-01` and `after:2023-01-01` — date range
- `cache:example.com` — Google's cached version (deprecated in normal search but still works via the Wayback Machine for the same purpose)

**Other useful ones:**

- `related:example.com` — sites Google considers similar
- `link:example.com` — pages linking to that URL (largely deprecated, but worth knowing)
- `AROUND(N)` — two terms within N words of each other, e.g. `merger AROUND(5) acquisition`

## How they combine — this is where it gets interesting

Single operators are weak. Stacking them is where dorking becomes a skill:

`site:linkedin.com/in "software engineer" "Tokyo" -recruiter` finds engineer profiles in Tokyo while filtering out recruiters.

`site:example.com filetype:pdf "confidential"` finds PDFs marked confidential on a target domain.

`intitle:"index of" "parent directory" site:example.com` finds exposed directory listings — web servers misconfigured to show their file structure.

`"@example.com" -site:example.com` finds email addresses from a company appearing on _other_ sites (forum posts, leaks, conference attendee lists).

`site:pastebin.com "company name"` checks if a company's name appears on a paste site, often a sign of leaked credentials or data.

## What people actually use this for

**Reconnaissance for security work.** Penetration testers and bug bounty hunters dork target organizations to find exposed config files, backup files (`.bak`, `.old`, `.swp`), exposed admin panels, unintentionally indexed staging environments, and API keys committed to public sites.

**Investigative journalism and OSINT.** Finding documents officials posted but didn't intend to be public, identifying everyone associated with an organization across the open web, locating regional newspaper archives that don't appear in normal searches.

**Due diligence.** Searching for a person's name across court record sites, regulatory filings, and obscure forums in one structured pass instead of dozens of individual searches.

**Academic and competitive research.** `filetype:pdf site:edu "your research topic"` cuts straight to academic PDFs. `filetype:pptx "industry trends 2025"` finds internal-looking decks people uploaded publicly.

## The Google Hacking Database (GHDB)

This is essential to know about. The GHDB, maintained by Exploit-DB at exploit-db.com/google-hacking-database, is a public catalog of dorks categorized by what they find — exposed cameras, login portals, error messages revealing software versions, files containing passwords, vulnerable servers, and so on. It's been running since 2002. Browsing it is itself an education in what gets accidentally exposed online.

A common one to recognize: `intitle:"index of" "passwd"` or `filetype:env "DB_PASSWORD"` — both find files that should never be public.

## Realistic limits

Google actively fights heavy dorking. If you fire off a lot of operator-laden queries, you'll hit CAPTCHAs and eventually temporary IP blocks. Practitioners often rotate between Google, Bing (which has its own operators and indexes some things Google doesn't), DuckDuckGo, Yandex (better for some Russian/Eastern European content and reverse image search), and Baidu (for Chinese content). Each search engine indexes the web differently, so the same dork on different engines yields different results.

Google has also gradually deprecated or weakened some operators (`link:`, `cache:`, `+`). Things that worked in 2015 tutorials may not work today — test rather than trust old guides.

## Ethics and legality — read this part

The operators are just queries. But:

- **Accessing what you find can be illegal.** In most jurisdictions, knowingly accessing a system you're not authorized to access is a crime, even if a misconfiguration left it open. The US Computer Fraud and Abuse Act, the UK Computer Misuse Act, and equivalents elsewhere don't care that Google led you there.
- **Aggregating personal data has its own rules.** GDPR, Japan's APPI, and similar laws apply when you're systematically collecting information about identifiable individuals.
- **If you find something genuinely sensitive** (exposed credentials, leaked customer data, an accidentally-public medical database), the responsible move is to notify the organization, not exploit it. Many run bug bounty programs; even those that don't usually appreciate disclosure.

For learning, practice on:

- Your own domains and infrastructure
- Sites with explicit bug bounty programs (HackerOne, Bugcrowd)
- CTF environments and platforms like TryHackMe and HackTheBox
- Synthetic OSINT challenges from Bellingcat, Quiztime, or OSINT Dojo

## How to get good at it

Pick a real, legitimate research question — _who are the executives at this public company and what conferences have they spoken at_, or _find every PDF the local government has published about a specific zoning issue_ — and try to answer it using only operators. You'll quickly discover which ones map to which problems. Keep a personal cheat sheet of dork patterns that have worked for you. Within a few weeks of deliberate practice, you'll find things on the open web that most people would swear weren't there.

# Searching removed web pages

Good instinct — when a page disappears, there are usually several places to check, not just one. The "Google time machine" you're thinking of is probably **Google Cache**, but that one's largely gone now. Here's the current landscape:

## The main options

**Wayback Machine (web.archive.org)** is the big one. Run by the Internet Archive, it's been crawling the web since 1996 and has hundreds of billions of snapshots. You paste a URL, and it shows you a calendar of every date it captured that page. You can browse historical versions, compare changes between dates, and follow links — clicking a link on an archived page often takes you to the archived version of that link too. This is the first place to check, always.

**archive.today** (also reachable as archive.ph, archive.is, archive.li — the domain rotates) is the second essential tool. It works differently from the Wayback Machine: it's user-driven, meaning pages get archived when someone explicitly saves them, but it captures pages as a near-perfect visual snapshot including JavaScript-rendered content. It also tends to capture sites that block the Wayback Machine, like many news paywalls and some social media. Many journalists use it precisely _because_ it preserves things that disappear from other archives.

The two complement each other. If a page isn't on one, check the other. Both let you submit URLs for archiving yourself — useful when you find something you suspect might disappear.

## Google Cache — mostly dead

Google retired its public cache feature in early 2024. The `cache:` operator and the "Cached" link in search results no longer work for most users. You'll occasionally see references to it in old guides; ignore them. The functionality essentially moved to the Wayback Machine — Google itself now links to web.archive.org from its "About this result" panel for some queries.

**Bing's cache** still works in some cases. When you search Bing, some results have a small dropdown arrow next to the URL that includes a "Cached" link. Hit-or-miss, but worth knowing.

## Lesser-known but useful

**Google's own indexes still hold traces.** Even with the cache gone, searching `site:example.com "specific phrase from the page"` can confirm Google indexed it and sometimes shows the snippet in results. Same with Bing, DuckDuckGo, and Yandex — each indexes the web differently, so a page missing from one might show up in another's snippet.

**Common Crawl (commoncrawl.org)** is a massive open-source web crawl dataset. Less user-friendly — it's designed for researchers — but if a page existed, there's a reasonable chance it's in there. Tools like `cdx-toolkit` make it queryable.

**CachedView.com** is an aggregator that checks multiple archive sources at once (Wayback, archive.today, Google, Bing) for a given URL. Convenient as a first pass.

**Memento Time Travel (timetravel.mementoweb.org)** queries dozens of web archives simultaneously, including national libraries and academic archives that most people don't know exist. If a page genuinely vanished, this catches archives the big two miss — Library of Congress, UK Web Archive, Portuguese Web Archive, Icelandic Web Archive, and more.

**Specialized archives.** For certain content, there are purpose-built archives:

- **GitHub** — even deleted repositories sometimes survive in forks, and commit histories are persistent. For deleted gists, archive.org often has them.
- **Reddit** — Pushshift was the main archive but is now restricted; Unddit/Undelete and Reveddit can sometimes recover removed comments and posts.
- **Twitter/X** — much harder since 2023, but archive.today captured a lot, and the Wayback Machine has many profile snapshots.
- **YouTube** — for deleted videos, check filmot.com (searches video metadata), or try the URL on archive.org which sometimes preserved the page. Recovering the actual video is much harder.

## A few practical techniques

**Reconstruct the URL pattern.** If `example.com/article/12345` is gone, try `example.com/article/12344` and `12346` — site changes sometimes break specific pages but leave neighbors intact.

**Search for the content, not the URL.** Paste a distinctive sentence from what you're looking for (in quotes) into Google. Mirror sites, syndicated copies, and quoted excerpts in other articles often preserve the substance.

**Check RSS readers.** Feedly, Inoreader, and old Google Reader exports often retain full article text long after the original is gone. If you know someone who subscribed to a feed, they may have the content.

**Email newsletters and mailing list archives.** Substack newsletters, marketing emails, and mailing list archives (Google Groups, mailing list archives like marc.info) capture content that later gets deleted from primary sites.

**Browser history and local cache.** If _you_ visited the page recently, your browser may still have it cached. Chrome's `chrome://cache/` was removed years ago, but tools like ChromeCacheView (NirSoft) can extract cached pages from the browser's data directory.

## When nothing works

Sometimes a page is genuinely gone — never archived, never indexed, never quoted. At that point your options are: contact the site owner directly (surprisingly often they have backups), check if the author posted it elsewhere (personal blog, LinkedIn, Medium), or look for academic citations if it was a referenced source (researchers sometimes preserve PDFs of cited web pages in their own archives).

For OSINT work specifically, the lesson most people learn the hard way is: **archive things the moment you find them.** If a page matters to your investigation, save it to the Wayback Machine or archive.today immediately, screenshot it with a timestamp, and ideally save the raw HTML locally. Pages disappear constantly — sometimes coincidentally, sometimes because someone noticed you were looking.

# Removed Reddit posts

Reddit recovery has gotten significantly harder since mid-2023, when Reddit's API changes effectively killed the main archive that everyone relied on. Here's the current state of play.

## The short history (it matters for what works now)

**Pushshift** was the gold standard for years — a third-party project that archived essentially every Reddit post and comment in near-real-time, with a powerful search API. Researchers, journalists, and tools like Removeddit/Ceddit all depended on it. In 2023, Reddit's API changes forced Pushshift to restrict access to verified moderators and academic researchers only. The public API is gone.

This broke most of the well-known recovery tools at once. A lot of guides still floating around the web reference services that no longer work or work in degraded form. Test before trusting.

## What actually works now

**Reveddit (reveddit.com)** is the most useful surviving tool for ordinary users. Paste a Reddit username or thread URL, and it shows you content that was _removed by moderators_ but is still technically present on Reddit's servers — meaning the user who posted it can still see it (called "shadow removal"), but no one else can. It works because Reddit's own API still returns this data in certain contexts. Reveddit is excellent for seeing what mods removed from a thread, but it's less reliable for content the _user_ deleted, and it generally only catches things going forward from when someone first views the thread through the tool.

**Unddit (unddit.com)** is the spiritual successor to Removeddit. It used to pull from Pushshift; post-2023 it relies on a combination of cached data and Reddit's API. It works for some older content and inconsistently for newer content. Worth trying alongside Reveddit — sometimes one has what the other doesn't.

**The Wayback Machine** is genuinely valuable for Reddit. Popular threads — anything that hit the front page or got linked from major sites — are often archived multiple times. Paste the thread URL into web.archive.org and check the calendar. For old.reddit.com URLs (the legacy interface), archives are usually more complete and readable than new Reddit captures. Tip: if you have a new.reddit.com URL, swap it for old.reddit.com before searching the archive — the old interface is what most archivers captured.

**archive.today** captured a lot of Reddit content over the years, often pages that the Wayback Machine missed. Same approach: try both `old.reddit.com/r/...` and `www.reddit.com/r/...` versions of the URL.

**Google Cache is dead** (as covered earlier), but Google's _index_ still helps. Search a distinctive phrase from what you remember in quotes plus `site:reddit.com` — the snippet in search results sometimes preserves text from comments or posts that are now removed, even if you can't click through to read them.

## Username-based recovery

If you're looking for everything a specific user posted (including deleted content):

**Reveddit's user view** — `reveddit.com/user/username` — shows that user's removed content where available. This is the most direct route for tracking a single user's deleted history.

**Camas (camas.unddit.com)** is a search interface that sometimes still pulls older Pushshift-derived data. Hit-or-miss in 2026, but free to try.

**The user's own profile on Reddit** — sometimes content shows as `[deleted]` but mousing over or checking via old.reddit.com still reveals partial info. If a user deleted their account, all their content shows as `[deleted]` by user `[deleted]`, which is essentially unrecoverable from Reddit itself — you need an archive.

## Less obvious sources

**Reddit content gets quoted constantly elsewhere.** A distinctive phrase searched in Google often surfaces:

- Screenshots posted to Twitter/X or other Reddit threads (r/SubredditDrama is a goldmine — it archives drama threads with screenshots)
- Aggregator sites (Bored Panda, BuzzFeed-style listicles, news articles citing Reddit)
- Academic papers that quoted Reddit data before 2023 — many included full comment text
- The "Best of Reddit" style YouTube channels that read threads aloud often preserve content visually

**r/SubredditDrama, r/bestof, r/AgainstHateSubreddits** and similar meta-subreddits frequently include quoted text or screenshots of content that later got deleted. Searching these for a username or phrase is surprisingly effective.

**Discord servers and Telegram channels** sometimes mirror Reddit content in real-time, especially for news, crypto, or fandom communities. If the thread was about a topic with active off-Reddit communities, the discussion may live on there.

**RSS feeds and email digests.** Services like Reddit's own email digest, or third parties like Daily Reddit, captured front-page content. If someone subscribed, they have it.

## What's effectively unrecoverable

- Comments deleted within minutes of being posted, before any archiver saw them
- Content from small subreddits with no traffic — nothing was watching
- Posts in private or quarantined subreddits that archives couldn't access
- Most content from accounts deleted before 2023, unless someone specifically archived it
- Removed content in subreddits that use heavy automod filtering — these get killed before tools can see them

## Practical workflow

When trying to recover a specific deleted Reddit thread:

1. Try the URL on Reveddit first
2. Try the URL on Unddit
3. Try both `old.reddit.com` and `www.reddit.com` versions on web.archive.org
4. Try the same on archive.today
5. Google a distinctive phrase from the thread in quotes with `site:reddit.com`
6. Google the same phrase _without_ the site restriction — see if it was screenshotted or quoted elsewhere
7. Check r/SubredditDrama and similar meta subs if the thread had any drama or notoriety
8. If you have the thread ID, try plugging it into multiple tools — sometimes one's database has it

For ongoing OSINT work involving Reddit, the standard advice now is to **archive proactively**. If a thread or comment matters, save it to archive.today the moment you find it (it handles Reddit better than Wayback for current content), screenshot with timestamps, and consider running a script that periodically captures a target user's posts before they delete.

A note on ethics worth flagging: deleted Reddit content is often deleted for a reason — someone shared something personal and regretted it, doxxed themselves accidentally, or stepped back from something they no longer believe. Recovering it for journalism, research, or genuine investigations is legitimate; recovering it to harass someone or expose private information they tried to retract is not. The tools don't distinguish; you have to.



# Search for more
- Togoda: https://togoda.com/search?query=OSINT
- Google: https://www.google.com/search?q=OSINT
- Google FR: https://www.google.fr/search?q=OSINT
- Yahoo Japan: https://search.yahoo.co.jp/search?p=OSINT
- Brave: https://search.brave.com/search?q=OSINT
- DuckDuckGo: https://duckduckgo.com/?q=OSINT
- Yandex: https://yandex.com/search/?text=OSINT
- Bing: https://www.bing.com/search?q=OSINT
- Reddit: https://www.reddit.com/search/?q=OSINT
- Quora: https://www.quora.com/search?q=OSINT
- Wikipedia: https://www.wikipedia.org/wiki/OSINT
- Internet Archive: https://archive.org/search?query=OSINT
- Anna's Archive: https://annas-archive.se/search?q=OSINT

[Ask AIs](https://tenbin.ai/workspace)
[Ask Perplexity](https://www.perplexity.ai/)
[Ask ChatGPT Search](https://chatgpt.com/?hints=search)
[Ask French SearXNG](https://searx.ox2.fr/search)  ([other SearXNG instances](https://searx.space/))

***
Nodes:
***
Tags:
