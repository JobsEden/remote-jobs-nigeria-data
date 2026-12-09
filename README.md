# Remote jobs open to people in Nigeria: December 2026 data

How many remote jobs can someone living in Nigeria actually apply for? This dataset answers that from company job boards. It also shows which kinds of roles Nigerian job seekers apply for most.

It was collected by [RemoteWork](https://remotework.ng), a job board that lists only remote roles open to applicants in Nigeria. The full write-up, with charts, is at **[remotework.ng/remote-jobs-report](https://remotework.ng/remote-jobs-report)**.

## Key numbers

- **Boards:** we found 24,164 public company job boards on 21 applicant tracking systems (Greenhouse, Lever, Ashby, SmartRecruiters, BambooHR, Personio and others) and read 23,173 of them in full.
- **Listings:** 15,222 boards had at least one open listing, 360,017 listings in all, remote and on-site.
- **Open to Nigeria:** **172 listings (0.05%, about 1 in 2,000)** passed every check.
  - 106 were remote and open to someone living in Nigeria: worldwide (86), EMEA (16) or naming Nigeria or Africa (4).
  - 66 were based in Nigeria.
- **Scam flags:** our filters flagged 525 listings as likely scams.
- **Demand:** on RemoteWork in the 30 days to 8 December 2026, customer support was 4.9% of the jobs listed but drew 42% of 12,660 apply clicks.

## Files

| File | What it holds |
|---|---|
| `data/sweep_summary.json` | Totals for the December 2026 sweep of company job boards |
| `data/boards_by_platform.csv` | Boards, listings and passing listings for each applicant tracking system |
| `data/demand_by_role_30d.csv` | Jobs listed and apply clicks on RemoteWork by role group, 30 days to 8 Dec 2026 |
| `data/remotework_live_snapshot.json` | What RemoteWork listed on 8 Dec 2026, by eligibility type, plus 30-day demand totals |

All figures are aggregate counts. There is no personal data and no job text.

## Method

1. **Finding boards.** Company job-board addresses for each applicant tracking system were collected from the Common Crawl index (CC-MAIN-2026-47) and from boards RemoteWork already tracks.
2. **Reading listings.** Every open listing was read through the board's public job feed or API. We did not sign in to anything.
3. **Location rules.** A listing passes only if its own location rules allow someone living in Nigeria to apply:
   - remote and open worldwide;
   - remote across EMEA or Africa;
   - remote and naming Nigeria;
   - or based in Nigeria.
   Remote roles limited to other countries or regions fail. So do listings older than a year, talent pools, and listings that fail scam checks (pay-to-apply, task apps, unpaid "commission only" roles).
4. **Second read.** Boards with at least one passing listing were read again with the full RemoteWork pipeline, and the 172 figure comes from that second read.
5. **Demand.** Apply clicks are presses of the Apply button on RemoteWork job pages, counted once per person per job per half hour, with crawlers excluded. They are grouped into role groups by job title.

**Limits**
- Common Crawl doesn't cover every company, and some applicant tracking systems (Workday, iCIMS, Oracle) aren't in the platform table.
- "EMEA" and "worldwide" come from the listing's own wording. On manual review, a few EMEA roles turned out to be office jobs in one country, so 106 is an upper bound.
- The demand figures come from RemoteWork's own visitors, who are mostly in Nigeria, and are not a sample of all job seekers.

## Citation

> RemoteWork (2026). *Remote jobs open to people in Nigeria: December 2026 data.* https://remotework.ng/remote-jobs-report

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use it freely, and credit RemoteWork (remotework.ng) with a link to the report.
