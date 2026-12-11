# P9 — Instagram Business Analytics Report: Full Documentation

I am Muhammad Hashir. I built this project as a sample delivery for a service I offer small businesses: a short audit of their Instagram posts that says, in numbers, what reached people, what engaged them, what to post more of, and what to stop.

This document explains the whole project in order. It covers the problem, the data, the build, the calculations, the checks, and the limits. Every number in this document comes from the code or the sample data in this repo. I checked each number before writing it.

One warning first. The business in this sample, "DesiBites PK", is fictional. All 36 posts are SAMPLE data. I generated them with a script in this repo. No real account and no real analytics are involved. The audit method is the real product here. The numbers only prove that the method works.

## 1. Overview

This project turns a list of Instagram posts into a short PDF report.

The input is one CSV file. Each row is one post, with its reach, likes, comments, shares, saves, and the other figures an Instagram Insights export carries. The output is a 2-page PDF report with:

- A headline: posts, total reach, total engagement, overall engagement rate, and follower growth.
- A weekly reach chart across the 90-day window.
- An engagement-rate-by-post-type chart and table.
- A top-5 posts table, ranked by engagement rate.
- Six prioritised actions, in order, each tied to a computed figure.

The sample covers 90 days, 1 August to 29 October 2026, for a fictional Lahore home-food business. There are 36 posts: 18 Reels, 9 Carousels, and 9 Images.

The key design choice is one definition, used everywhere. Engagement rate is (likes + comments + shares + saves) divided by reach. It is defined once and used per post and in aggregate. By-type rates are aggregate rates: total engagement for the type divided by total reach for the type. They are not the mean of per-post rates. That choice matters, because the two methods give different numbers, and a client comparing reports month to month needs one stable definition. Section 7 explains this in full.

Every number in the PDF is recomputed from the CSV by the build script. Nothing is typed into the report by hand, with two stated exceptions: the follower start and end figures and the unfollow count are sample constants in the script, because a post-level export does not carry them. The script asserts that the follower arithmetic closes, and section 12 states this limit plainly.

The tools are plain on purpose:

- Python 3.12 with reportlab 5.0.1 for the PDF and matplotlib 3.8.4 for the charts, pinned in `requirements.txt`.
- CSV data from an Instagram Insights export. No Instagram API is used, and the scripts never log in to Instagram.

There is no database, no server, and no paid service in this project.

## 2. Business problem

A small business owner posts regularly but has no idea why some posts grow the page and others do nothing.

So every week's content is a guess. The guess usually repeats the weakest format, because it is the easiest to make. A price-list image takes two minutes. A cooking Reel takes an hour. Without numbers, the two-minute post wins, and the page stands still.

Instagram Insights shows the raw figures, but raw figures are not a decision. The owner still has to work out which format earns engagement, which posts to copy, and what to do first next week. That working-out is the service.

The business question behind this project is:

> "Why isn't my page growing — in numbers — and what exactly should I post next?"

That gave me four requirements for the build:

1. **One definition of engagement rate.** If the definition moves, every comparison in the report is suspect.
2. **Format-level answers.** Reach and engagement by post type, because "post more of what" is a format decision before it is a topic decision.
3. **Named winning posts.** A top-5 table the owner can copy, not just averages to admire.
4. **Actions in priority order.** A short list that says do this first, with the number behind each action. A data dump with no order is not advice.

## 3. What it delivers

The deliverable is `outputs/instagram_analytics_report_SAMPLE.pdf`. It is in this repo. It is 2 pages, A4, and it opens with a clear SAMPLE warning so it can never be passed off as a real client's results.

Page content, in order:

- **Title and headline.** 36 posts reached 178,122 accounts and earned 20,538 engagements, an overall engagement rate of 11.53%. Followers grew from 8,420 to 9,581, a net gain of 1,161, which is +13.8%. Posts drove 1,219 gross new followers, and 58 unfollows in the window explain the gap to net growth.
- **Weekly reach chart.** Reach per week across the window, weeks counted from the first post date. The chart image is also saved on its own as `outputs/weekly_reach.png`.
- **Engagement rate by post type chart.** One bar each for Reel, Carousel, and Image. Also saved as `outputs/er_by_type.png`.
- **Engagement rate by post type table.** Posts, total reach, and engagement rate per type: Reel 18 posts, 121,417 reach, 11.14%; Carousel 9 posts, 38,202 reach, 12.71%; Image 9 posts, 18,503 reach, 11.68%.
- **Top 5 posts table.** Ranked by engagement rate, with post id, date, type, topic, reach, and rate. The top post is P36, a customer-review screenshot, at 15.03%.
- **Six prioritised actions.** Post more carousels; keep Reels as the reach engine; reuse the customer-review proof format weekly; ask a question in every image post; pair weak image announcements with a Reel the same week; repeat proven formats instead of inventing new ones. Each action carries its figure, for example the carousel rate of 12.71% and the Reel average reach of 6,745 per post.
- **Method note.** The engagement-rate definition, and the fact that re-running the two scripts reproduces the identical CSV and report.

**Checks.** `src/checks.py` runs 22 checks over the CSV and the output files. All 22 pass on the sample. Section 9 lists what they cover.

**Package note.** `PACKAGE-NOTE.md` describes how I sell this as a service, with three tiers. That file is about the offer, not the build, so I only mention it here and in the file list.

What this project does not deliver is just as clear. It does not post or manage the account. It does not buy followers or engagement, ever. It does not run ads. Section 12 covers these limits in full.

## 4. Data

The data file is `data/raw/posts_SAMPLE.csv`. It is in this repo. It holds 36 SAMPLE posts for the fictional business DesiBites PK, dated 1 August to 29 October 2026. That window is 90 days counted inclusively, and the posts fall on 36 distinct days inside it.

I generated the file with `src/generate_sample_data.py`. The script uses random seed 42. Re-running it reproduces the identical CSV. Anyone can regenerate the data and get the same numbers I report here.

The generator is built to behave the way food pages usually behave, so the audit has a realistic shape to find. Twelve topics rotate through the posts, each tied to a format: biryani and karahi recipe Reels, weekly menu carousels, customer-review screenshots, packing timelapses, price-list images, and so on. Base reach differs by format: 6,200 for a Reel, 3,400 for a Carousel, 2,100 for an Image, each scaled by a random factor. Friday and Saturday posts get a 1.25 reach multiplier, because weekend food content travels further. Likes, comments, shares, and saves are drawn as proportions of reach. Impressions run above reach, profile visits are a small share of reach, and new followers are a share of profile visits.

I state the generator's shape openly for a reason. The sample is designed so Reels win reach and carousels can win engagement rate. The audit then finds that pattern. On a real client's export, the pattern will be whatever their data says, and the same code will report it. The method is the product. The pattern in the sample is illustrative, not evidence about Instagram in general.

The CSV has 15 columns:

| Column | Meaning |
|---|---|
| `post_id` | Post key, P01 to P36, in date order. Unique. |
| `date` | Post date, `YYYY-MM-DD`. |
| `weekday` | Three-letter day of the week for the date. |
| `post_type` | Reel, Carousel, or Image. |
| `topic` | Short content label, for example `Biryani recipe reel`. |
| `reach` | Accounts reached by the post. |
| `impressions` | Total views. Always at or above reach in the sample. |
| `likes`, `comments`, `shares`, `saves` | The four engagement components. |
| `engagement` | Likes + comments + shares + saves. Checked on every row. |
| `engagement_rate_pct` | 100 × engagement / reach, rounded to 2 decimals. |
| `profile_visits` | Profile visits attributed to the post. |
| `new_followers` | Gross new followers attributed to the post. |

Totals across the 36 posts, recomputed from the CSV: reach 178,122; impressions 229,828; likes 15,088; comments 1,744; shares 1,612; saves 2,094; engagement 20,538; profile visits 6,692; gross new followers 1,219. Likes are about three quarters of all engagement, which is normal, and it is why the report leans on the combined rate instead of any single component.

One data fact needs stating plainly. The follower start (8,420), follower end (9,581), and unfollows (58) are not in the CSV. A post-level export does not carry account-level follower movement. Those three figures are sample constants in `src/build_report.py`, chosen so the arithmetic closes: 8,420 + 1,219 − 58 = 9,581. The script asserts this before building. For a real client, I take those figures from their account Insights for the same window.

There is no separate data README in this project. The data dictionary lives in `README.md`, and this section repeats it so the document stands alone.

For a real client, I replace this CSV with their exported post data in the same 15 columns. Nothing else in the build changes, apart from the follower constants and the expected values in the checks, as sections 10 and 12 explain.

## 5. Architecture / pipeline

The pipeline has three small scripts. Each one does one job.

```text
src/generate_sample_data.py ──▶ data/raw/posts_SAMPLE.csv
        (seed 42)                        │
                                         ▼
                              src/build_report.py ──▶ outputs/weekly_reach.png
                                         │            outputs/er_by_type.png
                                         │            outputs/instagram_analytics_report_SAMPLE.pdf
                                         ▼
                              src/checks.py ──▶ 22 pass/fail checks on the CSV and outputs
```

**Step 1: generate.** `src/generate_sample_data.py` writes the SAMPLE CSV and prints the post count, date range, total reach, total engagement, and gross new followers. It is only needed to reproduce the sample. A real client's export takes its place.

**Step 2: build.** `src/build_report.py` reads the CSV, converts the numeric columns, and recomputes every figure the report needs: totals, overall rate, per-type counts, reach, rates and average reach, weekly reach buckets, the top 5 posts, and the rank of the menu-poll post. It asserts the follower arithmetic. Then it draws the two charts with matplotlib, saves them as PNG files, and assembles the PDF with reportlab: headline, charts, two tables, six actions, method note. It prints the PDF path and size, the post count, total reach, and overall rate.

**Step 3: check.** `src/checks.py` recomputes the expected values from the CSV and confirms the output files exist and are non-trivial in size. It exits with a failure code if any check fails. Section 9 gives the details.

One design point runs through the build. The report text is assembled from computed values, not typed around them. The headline figures, the type table, the top-5 table, and the numbers inside the actions all come from variables the script calculated from the CSV. If the data changes, the report changes with it.

There are honest exceptions, and I name them here rather than bury them. The business name, the "90-day audit: 1 Aug – 29 Oct 2026" subtitle, and the follower constants are written into the script for the sample. Some action wording assumes the sample's story: for example, action 3 says the top post is a customer-review screenshot, which is true in the sample and computed nowhere. Action 4 is the careful one: the menu-poll post's rank is computed from the data, because on a real export it will not be #3. For a real order I update the name, dates, constants, and any action wording the client's data does not support. Section 12 repeats this.

## 6. Database design

This project has no database. I want to say that plainly instead of dressing up a CSV file as one.

A 90-day audit of one page does not need a database. The data is one flat list of posts. A CSV file holds it well, and the report is built in one pass. Adding a database would add setup cost and buy nothing at this size.

What stands in place of a database design is the structure of the flat data:

- **One table of posts.** The CSV is the source and the only table. The build script reads it into a list of rows and aggregates in memory.
- **The key is `post_id`.** It is unique across all 36 rows. The checks script asserts uniqueness. There are no other tables to join to, so there are no foreign keys.
- **Post type and topic are plain text on each row.** The type text is what the per-type aggregation groups by. The topic text is what the top-5 table shows the owner, so they recognise their own posts.
- **Derived values are stored once, then checked.** The CSV carries `engagement` and `engagement_rate_pct` as columns, because a real Insights export carries derived figures too. The checks recompute both from the components on every row, so a stored derived value can never silently disagree with its parts.
- **Account-level figures sit outside the table.** Follower start, end, and unfollows are constants in the build script, asserted against the gross new followers summed from the table. That mirrors reality: post data and account data come from different screens in Insights.

If a client wanted this monthly, for several pages, over years, the honest next step would be a small database of post history with the audit run over it. That is a different project. For one 90-day audit, the flat file is the right size.

## 7. Transformation & analysis logic

This section lists every calculation the build script makes, so the logic can be checked against the CSV.

### The one definition

Engagement rate = (likes + comments + shares + saves) / reach.

It is used per post, for the overall rate, and per post type. There is no second definition anywhere in the project. The overall rate is total engagement divided by total reach: 20,538 / 178,122 = 11.53%.

### Aggregate rates, not mean of rates

By-type engagement rate is total engagement for the type divided by total reach for the type:

| Type | Posts | Total reach | Total engagement | Engagement rate | Average reach per post |
|---|---|---|---|---|---|
| Reel | 18 | 121,417 | 13,523 | 11.14% | 6,745 |
| Carousel | 9 | 38,202 | 4,854 | 12.71% | 4,245 |
| Image | 9 | 18,503 | 2,161 | 11.68% | 2,056 |

The alternative, averaging the per-post rates, gives different numbers: about 11.25% for Reels, 12.77% for Carousels, and 11.66% for Images. I use the aggregate method because it weights each post by how many people it actually reached. A tiny post with a lucky rate should not count the same as the post that reached 8,530 accounts. The checks script asserts the aggregate figures and documents the rejected alternative in a comment, so the choice cannot drift by accident.

Average reach per post is total reach for the type divided by its post count. Reels average 6,745, Carousels 4,245, Images 2,056. Reach and rate answer different questions, and the report keeps them separate: Reels are the reach engine, Carousels hold the rate.

### Weekly buckets

Weeks are counted from the first post date, 1 August 2026. A post's week number is its days since 1 August, divided by 7, plus 1. The 90-day window gives 13 week buckets, W1 to W13. The last bucket is short: it covers the final 6 days of the window, not a full 7. Weekly reach in the sample ranges from 6,375 in W6, which had a single post, to 19,250 in W3. The chart plots reach per week. The script also computes engagement and post count per week, but the report charts reach only; weekly engagement rate is calculated and not shown. I note that here so nobody looks for it in the PDF.

One limit inside this logic: the week anchor date, 1 August 2026, is written into the build script. On a real client's export I set the anchor to their window start. The bucket maths itself is general.

### Top posts and the action figures

The top 5 are the five highest `engagement_rate_pct` values:

| Rank | Post | Date | Type | Topic | Reach | Rate |
|---|---|---|---|---|---|---|
| 1 | P36 | 2026-10-29 | Image | Customer review screenshot | 1,963 | 15.03% |
| 2 | P35 | 2026-10-27 | Reel | Desi dessert reel | 4,929 | 14.73% |
| 3 | P30 | 2026-10-21 | Image | Menu poll / question | 1,909 | 14.61% |
| 4 | P31 | 2026-10-22 | Carousel | Weekly menu carousel | 3,797 | 14.38% |
| 5 | P08 | 2026-08-15 | Reel | Festival special reel | 8,530 | 14.09% |

Ranking by rate, not by reach, is deliberate. The owner needs formats to copy, and rate shows which posts moved the people they reached. Reach is shown beside the rate so a small-reach winner is not oversold: the top post reached 1,963 accounts, while the fifth reached 8,530.

The menu-poll post's rank, #3, is computed by searching the ranked list for its topic. Action 4 quotes that computed rank. The other actions quote computed figures too: the carousel rate, the Reel average reach. The follower growth percentage, +13.8%, is net gain divided by the starting followers, computed in the headline.

### What I deliberately did not do

I did not add best-time-to-post analysis, hashtag analysis, or competitor comparison to the sample report. The sample data has no time-of-day or hashtag columns, so those sections would be invented. They belong to higher service tiers on real data, as `PACKAGE-NOTE.md` describes, and the sample does not claim them.

## 8. Outputs

The project produces three output files. All three are in this repo.

**`outputs/instagram_analytics_report_SAMPLE.pdf`** — the deliverable. Two pages, A4. In the repo copy it is 85,447 bytes. It carries the SAMPLE warning, the headline, both charts, the type table, the top-5 table, the six actions, and the method note. I confirmed the page count and contents from the file itself, and a clean rebuild reproduced the same size.

**`outputs/weekly_reach.png`** — the weekly reach bar chart on its own, 1200 × 480 pixels. Useful if the client wants the chart for a presentation without the full report.

**`outputs/er_by_type.png`** — the engagement-rate-by-type bar chart on its own, 1200 × 480 pixels, in the same three colours the PDF uses for the types.

**`data/raw/posts_SAMPLE.csv`** — the 36 SAMPLE posts the report is built from. It is an input, but I list it here because it is also the proof trail: every number in the PDF traces back to this file, apart from the three follower constants named in sections 4 and 5.

There is no Excel output in this project. The PDF is the report, and the two PNG files are its charts in standalone form.

## 9. Data-quality checks

`src/checks.py` holds 22 checks. I ran it on the sample and all 22 pass. The expected values were computed from the generated CSV, not typed from the report. If the data changes, the checks fail loudly instead of silently disagreeing with the PDF.

The checks fall into three groups.

**Shape and integrity of the data (6 checks):**

1. 36 posts.
2. Date range is 2026-08-01 to 2026-10-29, first row to last row.
3. Post IDs are unique.
4. No negative metrics in reach, likes, comments, shares, or saves.
5. Engagement equals likes + comments + shares + saves on every row.
6. The `engagement_rate_pct` column matches recomputation on every row, within 0.01 tolerance for rounding.

**Headline numbers recomputed from the CSV (13 checks):**

7. Total reach is 178,122.
8. Total engagement is 20,538.
9. Overall engagement rate is 11.53%.
10. Gross new followers are 1,219.
11. Follower arithmetic closes: 8,420 + 1,219 − 58 = 9,581.
12. Reel count is 18.
13. Carousel count is 9.
14. Image count is 9.
15. Carousels beat Reels on aggregate engagement rate.
16. Carousel aggregate rate is 12.71%.
17. Image aggregate rate is 11.68%.
18. Reel aggregate rate is 11.14%.
19. Top post is P36, the customer-review screenshot at 15.03%.

**Output files (3 checks):**

20. The PDF exists and is over 50,000 bytes, so it is a real report and not an empty shell.
21. `weekly_reach.png` exists and is over 5,000 bytes.
22. `er_by_type.png` exists and is over 5,000 bytes.

Beyond the script, I verified a few things by hand for this document. The per-type reach and engagement totals in section 7 sum back to the overall totals. The top-5 table matches a fresh sort of the CSV by engagement rate. The PDF has 2 pages. I also rebuilt the whole project from a clean copy — generate, build, check — and all 22 checks passed there too.

What the checks do not cover, I should state. They pin the SAMPLE's expected values. On a real client's export they will fail by design until the expected numbers are updated to that client's figures. They check that the PDF exists and is non-trivial; they do not read its text. And they cannot check the follower constants against Instagram, because those come from the account screen, not the CSV.

## 10. How to run / reproduce

From a fresh clone of this repo, five steps reproduce the sample:

1. Clone the repo and move into its folder: `git clone https://github.com/mhkh-stock/p9-instagram-analytics-report` then `cd p9-instagram-analytics-report`.
2. Install the pinned dependencies: `pip install -r requirements.txt` (reportlab 5.0.1 and matplotlib 3.8.4, verified with Python 3.12).
3. Build the report: `python3 src/build_report.py`. It reads `data/raw/posts_SAMPLE.csv`, which is already in the repo, and writes the PDF and both chart PNG files into `outputs/`.
4. Run the checks: `python3 src/checks.py`. Expect "22 passing, 0 failing".
5. Open `outputs/instagram_analytics_report_SAMPLE.pdf`. The headline shows 36 posts, 178,122 reach, and an 11.53% overall engagement rate.

One optional path, outside those five steps: to regenerate the SAMPLE data itself, run `python3 src/generate_sample_data.py` before step 3. Seed 42 makes the CSV identical to the one in the repo, and the script prints the totals as a quick sanity check.

For a real client, replace `data/raw/posts_SAMPLE.csv` with their exported post data in the same 15 columns, update the follower constants, business name, window dates, and week anchor in `src/build_report.py`, update the expected values in `src/checks.py`, then re-run steps 3 and 4. The report rebuilds itself from the new lines. Until the checks' expected values are updated, they will fail on client data by design; that failure is the reminder to update them, not a sign the report is wrong.

## 11. Results

These results describe the SAMPLE data. They show what the audit surfaces. They are not claims about any real account, and the generator was shaped so these patterns could appear, as section 4 states openly.

**Reels win reach, Carousels win engagement.** Reels average 6,745 reach per post and hold 121,417 of the 178,122 total reach, about 68%, from half the posts. But Carousels hold the highest engagement rate, 12.71% against 11.14% for Reels and 11.68% for Images. The cheapest growth lever in this data is one more menu carousel a week, not more of everything. That is action 1, and it is first for a reason.

**Social proof is the single best post.** The top post overall, P36 at 15.03%, is a customer-review screenshot. It reached only 1,963 accounts, so this is a rate win, not a reach win. The menu-poll image is #3 at 14.61%, also on small reach. The top 5 span all three formats, which is why action 6 says repeat proven formats instead of inventing new ones. One real review a week and one question in every image caption are cheap habits this data supports.

**The page is growing, but the tail drags.** Followers grew from 8,420 to 9,581 in 90 days, net +1,161, +13.8%. Posts drove 1,219 gross new followers against 58 unfollows. Reels drove 826 of those gross followers, Carousels 269, Images 124. Meanwhile image posts average only 2,056 reach. Pairing every low-reach image announcement with a Reel the same week, action 5, keeps the announcement from posting into silence.

**Weekly reach moves with posting volume.** The strongest weeks, W3 at 19,250 and W1 at 18,294, had 3 and 4 posts. The weakest, W6 at 6,375, had 1 post. In this sample, quiet weeks are quiet because little was posted, not because the format failed. An owner reading only the chart might blame the content. The audit reads volume and format together.

**The audit held up.** All 22 checks pass. A clean rebuild reproduces the CSV, the charts, and the 2-page PDF. Every figure in the report traces to the CSV or to a named constant.

If this were a real client's audit, my reading would be: keep Reels for reach, add a weekly menu carousel for engagement, make customer proof a weekly habit, and stop posting bare announcements. The next question would be whether carousel engagement converts to orders, which post data alone cannot answer. I would not pretend it can.

## 12. Limitations & honest notes

I keep this section blunt. A client should know the edges before paying, not after.

- **SAMPLE data only.** DesiBites PK is fictional. The 36 posts are generated, seed 42, with format reach and weekend effects built into the generator. The findings show the method working. They are not evidence about any real page or about Instagram in general.
- **Three post types only.** The build aggregates Reel, Carousel, and Image by name. A CSV with a fourth type would have those posts counted in the totals but missing from the type table. A type with zero posts would divide by zero and fail the build. Real exports with Stories or other formats need the type list extended first.
- **Follower figures are constants.** Start 8,420, end 9,581, and 58 unfollows are written into `src/build_report.py`. The script asserts they reconcile with the CSV's gross new followers. On a real order they must be replaced with the client's account figures, or the assertion fails and the build stops. That failure is deliberate: it stops a report shipping with sample follower numbers.
- **Some report text is sample-specific.** The business name, the audit dates in the subtitle, the week anchor date, and action wording such as "the top post is a customer-review screenshot" are written for the sample. The figures inside the actions are computed, and the menu-poll rank is computed, but the surrounding claims must be checked against a real client's data before delivery.
- **Weekly engagement rate is computed but not shown.** The report charts weekly reach only. The final week bucket, W13, covers 6 days, not 7, so its bar is not directly comparable to full weeks.
- **No Instagram API.** Data comes from a manual Insights export as CSV. The scripts never log in to or fetch from Instagram. If the export is incomplete, the audit is incomplete.
- **No time, hashtag, audience, or competitor data.** The CSV has no posting time, hashtags, follower demographics, or competitor posts. The sample report makes no claims about any of them. Those belong to higher tiers on real data.
- **Engagement rate is one lens.** It rewards posts that move the people they reached. It says nothing about orders, revenue, or profile-to-sale conversion. A high-rate post on tiny reach, like P36, still needs reach behind it to grow the page.
- **Checks pin the sample.** The expected values in `src/checks.py` are the sample's numbers. They must be updated before the checks mean anything on client data.
- **Pinned chart library.** `requirements.txt` pins matplotlib 3.8.4, the oldest 3.x release with a Python 3.12 wheel. Older pins fail to install on Python 3.12. The pin is deliberate and the file says why.

None of these limits break the core promise. The owner gets a short report that answers why the page moves, in numbers, with the next actions in order. The limits mark where this project ends and a bigger engagement would begin.

## 13. File structure

Every file below is in this repo on GitHub. I checked the repo contents directly before writing this list. There are no local-only files in this project: the CSV, the PDF, and both chart images are all committed. This project has no `data/README.md`; the data dictionary is in `README.md` and in section 4 of this document.

```text
p9-instagram-analytics-report/
├── README.md                  Project summary, data dictionary,
│                              and verified numbers
├── DOCUMENTATION.md           This document
├── PACKAGE-NOTE.md            Service tiers and what is not included
├── LICENSE                    Licence file
├── requirements.txt           reportlab and matplotlib, pinned
├── .gitignore                 Python and OS temp-file rules
├── data/
│   └── raw/
│       └── posts_SAMPLE.csv   36 SAMPLE posts, 1 Aug–29 Oct 2026
├── outputs/
│   ├── instagram_analytics_report_SAMPLE.pdf
│   │                          The deliverable: 2-page audit report
│   ├── weekly_reach.png       Weekly reach chart, standalone
│   └── er_by_type.png         Engagement rate by type chart,
│                              standalone
└── src/
    ├── generate_sample_data.py  Writes the SAMPLE CSV, seed 42
    ├── build_report.py          Recomputes every figure, builds
    │                            the charts and the PDF
    └── checks.py                22 checks over data and outputs
```

How the files connect, in one line each:

- `generate_sample_data.py` writes the CSV. Nothing else writes data.
- `build_report.py` reads the CSV and writes both PNG charts and the PDF. It is the only file that creates the deliverable.
- `checks.py` reads the CSV and the output files. It writes nothing.
- `README.md` is the short version of this document. I left it untouched when adding this file.

That is the whole project. One post export in, one short report out, one engagement-rate definition throughout, and a checks script keeping every number honest.
