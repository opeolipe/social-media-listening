# PRD: Indonesian Cyber-Threat Awareness Dashboard

**Status:** Draft v2, after ChatGPT and DeepSeek reviews (see `docs/review-decisions.md`) for owner review · **Date:** 24 December 2026 · **Working name:** Waspada Siber (placeholder)

A public website, in Indonesian, that shows the cyber threats affecting people in Indonesia now, how reliable each report is, and what an ordinary person should do about it. It is refreshed four times a day and costs at most $50 a month to run.

## 1. Problem

News about scams, breaches and attacks in Indonesia is spread across media, government advisories, X and Threads. Much of it is written for technical readers, and it rarely says what to do next. Family and friends therefore hear about threats late, through forwarded messages they cannot check.

The scale is large. The Indonesia Anti-Scam Centre (IASC) had received [741,545 scam reports by October 2026, and 80% of victims reported more than 12 hours after the incident](https://keuangan.kontan.co.id/news/iasc-terima-741545-laporan-scam-80-korban-lapor-setelah-12-jam). Late reporting makes it harder to stop the money.

## 2. Decisions already made

| Topic | Decision |
|---|---|
| Audience | The owner, family and friends, and the general public |
| Country | Indonesia only in v1; neighbours later |
| Language | Indonesian only |
| Threats | Scams and phishing; data breaches; ransomware and outages; malware and app flaws |
| Sources | News, blogs and advisories; X; Threads |
| Verification | Publish everything, with a reliability label and its source; withhold the accused organization's name on social-only claims |
| Approved news | Antara, CNN Indonesia, CNBC Indonesia, detikcom |
| Freshness | A few times a day |
| Delivery | Web dashboard only |
| Budget | About $50 a month maximum |
| Build | Owner with Claude, in stages, no deadline |

## 3. Goals

1. **Understandable:** a non-technical reader can say what the threat is and what to do within 60 seconds.
2. **Actionable:** every alert has steps to avoid the threat and steps for people already affected.
3. **Honest:** every alert shows its reliability and links to its sources.
4. **Current:** 90% of relevant items from working sources appear within 8 hours of publication.
5. **Affordable:** total running cost never exceeds $50 a month.

## 4. Non-goals for v1

- **Other countries or languages.** Each adds sources, translation and local advice.
- **Notifications, email, Telegram or share buttons.** v1 is dashboard only. Alerts have their own links, so anyone can still copy one.
- **Detecting attacks directly.** The site summarizes public reports; it does not scan networks or visit leak sites.
- **Checking whether someone's data leaked.** That would mean handling personal data.
- **Public accounts, comments or submitted reports.** These need moderation.
- **Instagram, Facebook, TikTok and WhatsApp monitoring.** Outside the chosen sources.

## 5. Users and stories

**Family member or friend (non-technical, on a phone)**
- I want to see today's most important threats first, so I know what to watch for.
- I want plain steps I can follow, so I can protect myself without technical help.
- I want to know what to do if I already clicked or paid, so I can limit the damage quickly.

**Member of the public**
- I want to see whether a claim is confirmed, so I don't panic or spread a rumour.
- I want to filter or search by threat type, so I can check something I just received.
- I want to know when the site was last updated, so I don't mistake a stale page for "no threats".

**Owner**
- I want to correct or hide an alert quickly, so a mistake doesn't keep spreading.
- I want to see source failures and spending, so the site doesn't silently break or overspend.

## 6. How it works

1. **Collect** four times a day from the approved source list.
2. **Filter** for relevance to people in Indonesia.
3. **Group** reports of the same incident into one alert.
4. **Label** reliability with fixed rules based on source type, not AI judgment.
5. **Write** a short Indonesian summary with AI, using only the collected sources.
6. **Attach advice** from an owner-reviewed library, chosen by threat type.
7. **Publish** automatically. Later evidence updates the same alert.

### Reliability labels

| Label shown | Rule | Treatment |
|---|---|---|
| **Dikonfirmasi pihak resmi** | Published by an approved government body, or the affected organization or vendor itself | Normal |
| **Diberitakan media tepercaya** | Reported by at least one approved news outlet | Normal; outlets named |
| **Belum dikonfirmasi** | Only social posts or non-approved sites | Separate section below confirmed reports, warning text, never the top alert |
| **Sudah dibantah** | An official source or approved outlet refutes it | Correction shown first; stays visible for 30 days. Used only when a trusted source publishes a refutation; we do not investigate claims ourselves |

### Safeguards for publishing everything

Auto-publishing unverified claims is the product's largest risk. These rules keep the chosen approach but limit the harm:

- Unverified titles begin with "Dugaan" and say who is making the claim.
- A claim based only on social posts is published without naming the accused organization until approved media or an official source names it. Example: "Dugaan kebocoran data di sebuah bank".
- Every alert, including unverified ones, shows its source and a link. The linked post may itself name the organization, so the alert says that we have not confirmed the claim. If a source breaks the safety rule below, name the platform and time but do not link it.
- Never name private individuals, publish leaked data, or link to leak sites, malware or live phishing pages.
- Unverified alerts leave the main feed after 72 hours without confirmation.
- Every page has a "Laporkan kesalahan" contact, which named organizations can also use to respond.
- The site states that it never contacts readers first or asks for money, OTPs or PINs.

**Legal note (not legal advice).** In April 2025 the Constitutional Court ruled that [corporations and institutions cannot use the ITE Law's defamation article (27A)](https://www.tempo.co/hukum/5-fakta-putusan-mk-soal-uu-ite-lembaga-tak-bisa-laporkan-pencemaran-nama-baik-1374496). Individuals still can, and [the false-information article, 28(3), remains, read as covering physical unrest](https://news.detik.com/berita/d-7891027/mk-kabulkan-gugatan-terkait-uu-ite-ubah-pasal-pencemaran-nama-baik-dan-hoax). Civil claims and the new Criminal Code were not researched. Get a short legal review before public launch.

### Experience principles

The first design is in `design/mockup.html`, with screenshots beside it. All alerts in it are fictional.

- **One main warning first**, with three steps the reader can take now.
- **Emergency help is always one tap away**, for people who already clicked or paid.
- **Everyday Indonesian**, short sentences, and any technical term explained.
- **Three pages only:** Beranda, Darurat, Tentang.
- **Large text by default**, a "Huruf besar" button, and touch targets of at least 44 px.
- **Calm tone:** no countdowns, attack maps or alarming statistics.

## 7. Requirements

### P0: required for public launch

**P0-1 Collection**
- [ ] Runs four times a day; a failed source does not stop the others.
- [ ] Sources can be added, disabled and assigned a trust type without a code change.
- [ ] The same article is never stored twice.

**P0-2 X monitoring**
- [ ] Uses the official API with a fixed list of Indonesian search terms.
- [ ] Stops at the monthly limit; the site keeps working from other sources.
- [ ] Shows our own summary and a link, not a copied post.
- [ ] Rechecks posts behind live alerts daily; removes content derived solely from a post that is deleted or made private.

**P0-3 Grouping and labels**
- [ ] Reports of one incident appear as one alert listing all its sources.
- [ ] Labels follow section 6 and update when stronger evidence arrives.
- [ ] An owner's manual label is never overwritten automatically.

**P0-4 Alert content**
- [ ] Contains: title, threat type, label, summary of at most 80 words, who is affected, "Cara menghindari", "Jika sudah terkena", sources, first-seen and updated times.
- [ ] Shows three separate times: when the claim first appeared, when we published it, and when we last checked.
- [ ] Every fact in the summary is supported by a listed source; unknown details are stated as unknown.
- [ ] Text inside collected posts or articles is treated as data and cannot change the system's instructions.
- [ ] If AI writing fails, the alert shows the source headline, link and standard advice.

**P0-5 Advice library**
- [ ] The owner reviews one advice set for each of the four threat types, plus common scams: fake APK, OTP/WhatsApp takeover, fake bank or courier, illegal loans and investments.
- [ ] AI selects advice but does not invent steps, phone numbers or links.
- [ ] Money-loss advice puts contacting the bank and reporting to IASC first. Contacts are checked against official pages before launch and every three months.

**P0-5b Emergency help**
- [ ] Four clear choices: sent money, installed a suspicious app, gave away an OTP or PIN, lost WhatsApp. Each opens its own page.
- [ ] Each page has steps, tappable official contacts with the number also shown as text, and evidence to save where relevant.
- [ ] Reachable in one tap from every page; the right steps in at most two.
- [ ] A person with incident-response experience reviews every step before launch.

**P0-6 Dashboard**
- [ ] Shows top threats, latest feed, filters for type and label, search, and last successful update.
- [ ] Severity is ranked by fixed rules: how many people may be affected, whether it is active, and possible harm.
- [ ] If the last update is over 12 hours old, a visible warning appears.
- [ ] Search explains that it covers only this site's reports, shows the number found and offers a reset.
- [ ] An empty result says "Tidak ada laporan yang ditemukan", never that people are safe.
- [ ] Each alert has a permanent link.
- [ ] Works at 320 px width and 200% zoom, meets WCAG 2.1 AA, and never uses colour alone for labels.
- [ ] Main content appears within 2.5 seconds on a typical 4G phone.

**P0-7 Owner page**
- [ ] Protected by login; allows editing, relabelling, merging and hiding.
- [ ] A hidden alert disappears publicly within 5 minutes.
- [ ] Shows each source's last success, monthly spend and recent errors.

**P0-8 Trust and privacy**
- [ ] An "about" page explains sources, labels, AI use and limitations.
- [ ] No visitor accounts, advertising trackers or stored social-media profiles.

### P1: soon after launch

- **Threads monitoring.** It was chosen as a source, but it depends on Meta's approval, so launch should not wait for it.
- Trend charts by threat type over 7 and 30 days.
- Simple "Am I affected?" checklists.
- A page of evergreen preparation tips: backups, 2FA, updates, family code word.

### P2: keep possible

- Malaysia and Singapore first, then other neighbours. Store a country and language on every alert from day one.
- WhatsApp sharing, Telegram channel or email digest.
- English version.

## 8. Sources and feasibility

Feeds were tested on 24 December 2026 from a cloud server, which is similar to how the finished job will run.

| Source | Result | Plan |
|---|---|---|
| Antara Tekno, CNN Indonesia Teknologi, CNBC Indonesia Tech, detikInet | RSS works | v1 core; filter, as they are general tech feeds |
| The Hacker News | RSS works | v1; app and malware flaws |
| CISA Known Exploited Vulnerabilities | Data feed works | v1; only products common among consumers |
| Tempo Tekno, BleepingComputer, BSSN | Blocked (403) | Do not bypass; ask for access or rely on coverage |
| CSIRT Jawa Timur, SIPASTI (OJK) | Blocked (403) | Do not bypass; link readers to them only after checking by hand |
| BSSN Honeynet | Did not load | Statistics rather than warnings; not needed for v1 |
| Id-SIRTII | No connection | Retest; find an official route |
| Komdigi | Home page blocked (403) | Find an official route |
| Google News search | Unavailable (503) | Do not depend on it |
| X | Paid official API | v1, strict limit |
| Threads | Free-text search needs approval | P1; apply early |

**Main gap:** no Indonesian government advisory source was reachable automatically. Until that is solved, "Dikonfirmasi pihak resmi" will mostly come from vendors and CISA, or from the owner adding a link by hand.

**X:** the official price is [$0.005 per post read](https://docs.x.com/x-api/getting-started/pricing), with a configurable spending limit. $15 buys about 3,000 reads a month: roughly 65 new posts and 30 rechecks a day. This is a sample, not full coverage. X also [requires deleted or modified posts to be reflected](https://docs.x.com/developer-terms/policy).

**Threads:** public search [needs the `threads_keyword_search` permission; before approval it only searches your own posts](https://developers.facebook.com/documentation/threads/keyword-search). The limit is 2,200 queries per 24 hours.

Feed terms of use must be checked before launch. The site shows its own summaries and links, never full articles.

## 9. Monthly budget

| Item | Limit |
|---|---:|
| X API | $15 |
| AI filtering and writing | $15 |
| Hosting and database | $10 |
| Domain (averaged) | $2 |
| Reserve | $8 |
| **Total** | **$50** |

These are spending caps, not quotes. Real AI and hosting costs will be measured in Phase 1. At 80% of a cap the owner page warns; at 100% that service pauses and the site falls back to feeds and source headlines.

## 10. Proposed technical approach

To be confirmed in a technical design before building:

- **Website and owner page:** Next.js on managed hosting.
- **Collection:** a scheduled Python job, four times a day.
- **Storage:** one managed Postgres database.
- **AI:** Claude API with structured output, using the least expensive model that passes the quality test.
- **Secrets:** API keys stay in the hosting provider's secret storage, never in the repository.

## 11. Success metrics

| Metric | Target | How measured |
|---|---|---|
| Comprehension | 4 of 5 family/friends explain threat and next step within 60 s | Test before launch |
| Finds emergency help | Within 15 s; all testers can state the correct first step | Same test, including one person aged 60+ |
| Label accuracy | 95% or higher | Owner reviews 50 alerts before launch, then 20 a month |
| Unsupported facts in summaries | 0 in the 50-alert launch review | Same review |
| Duplicate alerts | Under 10% | Same review |
| Scheduled runs completed | 95% or higher per month | Job log |
| Correction time after an error is noticed | Under 24 hours | Owner page log |
| Real use | 10 of the owner's contacts use it at least twice in the first month | Ask them directly |
| Cost | $50 or less every month | Provider bills |

## 12. Build phases

| Phase | Result | Exit check | Useful Claude skills |
|---|---|---|---|
| 0. Prepare | Decisions closed, advice drafted, Threads application sent, technical plan | Owner approves plan and advice | `writing-plans`, `ux-copy` |
| 1. Data | Feeds collected, grouped, labelled and summarized; no public site | One-week private trial: owner reviews every alert (at least 50), including planted false claims; section 11 targets met | `web-scraping`, `test-driven-development`, `claude-api` |
| 2. Dashboard | Private site and owner page | 5-person comprehension test passes | `frontend-design`, `dataviz`, `accessibility-review` |
| 3. X and launch | X added, spending caps tested, public release | Security and legal checks done; two weeks of stable private running | `security-review`, `verification-before-completion` |
| 4. Expand | Threads, trends, then neighbouring countries | Based on real use | `write-spec` |

## 13. Risks

| Risk | Response |
|---|---|
| A false claim causes panic or harms someone | Section 6 safeguards, fast hiding, visible corrections |
| AI invents or distorts facts | Source-only writing, fixed labels, reviewed advice, regular sampling |
| Scammers plant posts to get links or false claims onto the site | No links to suspicious sites; social-only posts can never rise above "Belum dikonfirmasi" |
| Sources block access or change format | Independent sources, failure warnings, no bypassing blocks |
| X's small sample misses important posts | News is the base; tune search terms monthly |
| Owner is unavailable | Site keeps labelling safely; stale warning appears if updates stop |

## 14. Open decisions

**Closed on 24 December 2026**
- **D1:** Social-only claims withhold the organization's name, and always show the source.
- **D2:** Approved news outlets are Antara, CNN Indonesia, CNBC Indonesia and detikcom.

**Raised by the reviews (owner)**
- **D8:** Add a WhatsApp share button to version 1? It has no messaging cost, but changes the "dashboard only" decision. *Recommended: yes, for confirmed reports only.*
- **D9:** Keep unverified claims in a separate section, or remove them from version 1? *Recommended: keep separate, then decide using the one-week trial.*

**Before public launch**
- **D3 (owner):** Final name and domain.
- **D4 (owner):** Will the owner be named publicly, or only a contact address shown?
- **D5 (legal):** Is the publishing and correction policy acceptable under current Indonesian law?
- **D6 (research):** Is there an official feed or permission route for BSSN, Id-SIRTII and Komdigi?
- **D7 (research):** Do X's and each feed's terms allow AI summarization for this public use?
