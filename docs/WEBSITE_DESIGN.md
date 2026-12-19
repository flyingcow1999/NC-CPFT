# Website design

[Portal.png](design-sketches/Portal.png) confirms the access split and page names. A–F serve public visitors. G–L require authenticated users and backend authorization. The six public PNGs show desktop design intent. Values, logos, locations and dates in sample records are illustrative. [Official rules](BUSINESS_RULES.md) control conflicts. [Workbook fields](DATA_SCHEMA.md) below are candidate mappings only.

## Official event details and branding

Use the [sponsor video cover](reference/赞助商视频封面.png) supplied by the project owner for the banner and sponsor credits. Keep the bilingual titles as printed. Cozyla appears in the Chinese title only.

- **Chinese title** — 2026 北卡华人 Cozyla 匹克球友谊赛
- **English title** — 2026 North Carolina Chinese American Community Pickleball Friendship Tournament
- **Dates** — Saturday, November 14 through Sunday, November 15, 2026
- **Venue** — Sanderford Road Park, 2623 Sanderford Rd, Raleigh, NC 27610. The project owner corrected the street number printed on the cover. The cover lists 10 dedicated pickleball courts.
- **Organization logos** — 北卡华人大联盟 (NCCAS, North Carolina Chinese American Society) and 南北卡亚裔匹克球网球协会 (CAPTA, Carolina Asian Pickleball & Tennis Association)
- **Exclusive Title Sponsor** — Cozyla
- **Official Culinary Sponsor** — 大丰收鱼庄 (Good Harvest)
- **Chinese tagline** — 以球会友 · 健康生活 · 团结社区 · 共建更美好的北卡华人社区
- **English tagline** — Play Together · Stay Healthy · A Stronger Community · A Brighter Tomorrow

Use Raleigh local time for schedules and match details, labeled Eastern Time (ET). This is inferred from the venue because the cover prints no time zone. The zone `America/New_York` observes EST (UTC−05:00) on both dates. Confirm how TablDA represents starting times before converting any values.

## Shared presentation

Use the navy background, teal highlights, high-contrast headings, rounded panels and pickleball imagery seen in the sketches. Preserve bilingual branding and textual statuses alongside color. A shows Home, Standings, Schedule, Bracket, Teams and Matches. Selection routes for Teams and Matches are TBD. For desktop and mobile, proposed acceptance checks include stacking cards and filters, retaining readable table headings and keeping the selected team, stage and score visible when scrolling. Exact mobile layouts, assets and breakpoints TBD.

## Page specification template

Apply these fields to each A–L section. Page-specific text below supplies known values. Unspecified details remain TBD.

| Field | A–F | G–L |
|---|---|---|
| Objective and intended users | Page task for public visitors | Page task for authorized users, exact roles TBD |
| Access | Public-safe fields only | Authentication and backend grants |
| Layout and responsive design | Referenced sketch plus desktop and mobile checks | Desktop and mobile layouts TBD |
| Data sources and required fields | Page data notes and [plan](../PLAN.md) | [Candidate mappings](API_GAP_ANALYSIS.md), grants TBD |
| Filters, interactions and navigation | Page-specific selections and destinations | Permitted actions and routes TBD |
| Acceptance criteria | Page checks below and approved data only | Verify authorized scope and denial outside it |

## Page A — Tournament Overview

Source — [NC-CPFT 2026 Tournament Portal-1.png](design-sketches/NC-CPFT%202026%20Tournament%20Portal-1.png)

Introduce the event with a title, date and location banner. Show four cards for teams, groups, events per fixture and stages. Below, place overview and formats left, latest results and upcoming matches center, progress and venue image right. Include View All Results and View Full Schedule.

**Data** — Team Matches day, time, participants, stage, courts, status and side wins. Use the official event details above. Progress source, result ordering and limits TBD.

**Acceptance** — Progress follows R2–R3. Label the five events per team match. Schedule opens C. Results destination TBD.

## Page B — Group Standings

Source — [2026 Pickleball Tournament Standings-2.png](design-sketches/2026%20Pickleball%20Tournament%20Standings-2.png)

Switch Group A/B using tabs. Highlight the selected tab, top three ranks and points column. Show Rank, Team, MP, W, L, PF, PA, Diff and Pts above a legend and group format panel.

**Data** — Teams only. Filter 抽签分组, display Group名次 and 名称. MP, W, L and Diff candidates are Match,Total, Match,Won,Total, Match,Lost,Total and Match,Total,PD respectively. Row 16 covers all group-stage games. Rows for MP/W/L include knockout play per snapshot §5.3. Withhold them from group-only standings unless verified for that scope. Row 14 reports the same total. PF, PA, Pts and team icons TBD.

**Acceptance** — Show all seven teams per complete group in official order. No invented points or client ranking. Team selection to D is proposed.

## Page C — Match Schedule

Source — [2026 Pickleball Match Schedule-3.png](design-sketches/2026%20Pickleball%20Match%20Schedule-3.png)

Provide Date, Stage, Group and Court dropdowns with All defaults and Reset. Group rows by day and stage. Display Time, Court, Match, Stage, Group, Status and Score. Present Completed, In Progress and Scheduled distinctly.

**Data** — Team Matches Day, Starting Time, Courts, Stage,Name, 分组H, 分组G, Status and H/G names and wins. Label schedule times ET. See snapshot display guidance below.

**Acceptance** — Combine filters and reset to all. Preserve scheduled versus zero scores. Match selection to E proposed.

## Page D — Team Details

Source — [Team A1 Pickleball Details-4.png](design-sketches/Team%20A1%20Pickleball%20Details-4.png)

Show crest, name, group and introduction above rank/group size, wins, losses, team points, points against and differential. Place roster (#, name, gender, primary events) beside recent matches (date, opponent, stage, result, team score).

**Data** — Teams 名称, 抽签分组, 介绍 and B statistics. Team Matches Day, Stage,Name, H/G identity, results and wins in either role. Roster approval, crest, points totals and publication consent TBD.

**Acceptance** — Show each related match once from the selected team’s perspective. Match Details opens E. View All Matches scope and recent ordering TBD.

## Page E — Match Details

Source — [Pickleball Team Match Details-5.png](design-sketches/Pickleball%20Team%20Match%20Details-5.png)

Show fixture identifier, paired shields, teams, groups and central team score. Follow with date, time, court and stage. Show event number, category, result, numbered game scores and winner, then both individual-win totals.

**Data** — Team Matches rows 35–68, INDV Matches 单项, INDV Match No, side results and games won, Games IMG No, Points,H, Points,G and side results. Public identifier, knockout result notation and final layout TBD.

**Acceptance** — Scope to one fixture. Maintain Home/Guest order through all five events. Show G1 for group play and actual games for best-of-three. Unplayed slots never imply a score.

## Page F — Knockout Bracket

Source — [Knockout Bracket Tournament Dashboard-6.png](design-sketches/Knockout%20Bracket%20Tournament%20Dashboard-6.png)

Connect four quarterfinal cards to two semifinals and a final. Show a separate third-place card, champion trophy, bronze marker and round legend. Include matchup, time, court, team scores and highlighted winners.

**Data** — Teams rows 21–28 and Team Matches stage, participants, schedule and results. Seed links, unresolved slots and award source TBD.

**Acceptance** — Follow R3 including semifinal losers. Preserve progression on tablet and mobile. No filter or click behavior specified.

## Protected page specifications

The diagram names these pages. Snapshot §9 adds H/I/J data recipes. The following are inferred review criteria from the rules. For each page the role, layout, required field list, filters, actions, navigation and mobile details remain TBD. No writes approved.

## Page G — Team Portal

Review a team’s schedule and check-in. Verify scope before showing Teams.队员到齐签到.

## Page H — Lineup Submission

Submit five matched doubles pairs using approved roster identities. Verify R6 lock and simultaneous handoff.

## Page I — Score Entry

Report Games scores for an authorized event. Distinguish pending, forfeit and final results.

## Page J — Volunteer Portal

Review assignments. Confirm scope of INDV Matches volunteer fields and respect self-officiating.

## Page K — Organizer Dashboard

Coordinate draw, courts and rulings. Verify the organizer’s delegated authority for each action.

## Page L — Results Management

Review official outcomes. Confirm correction process, decision records and refreshed TablDA results.

## Source conflicts and open decisions

- A says “5 Matches per Team”. R2 specifies six group fixtures per team and R4 five events per fixture. The cover confirms Raleigh and uses 友谊赛, matching the rules title. Use that spelling even where the rules footer says 联谊赛.
- B shows six rows and five matches played alongside a seven-team legend. Treat as a partial example. The 2/0 points legend has no §IX basis. PF and PA units need clarification.
- C shows one court per row while the workbook has Courts and Court at different levels. Confirm display. C and E disagree on sample A1 vs A2 timing, court and score. D shows October fixtures and eight players without rule support for those dates or roster size.
- F puts quarterfinals and semifinals on Nov 14 and shows a 5–2 final. Apply Nov 15 and five events. C and F order fixtures differently. Follow pairings in §V without assuming QF numbers. Confirm medal results from TablDA.

## Snapshot display guidance

[Schema §§4–6, 9](tablda/02_DATA_SCHEMA.md) and [A–L mapping](API_GAP_ANALYSIS.md) refine the sketch requirements. Public live data remains blocked. Preserve the access split.

- C shows startingtime_0GCt as text with venue-local time pending confirmation. Display the court_3FCB list and distinguish it from a single event court. Use stored stage names including Final and 3rd Place. The dropdown differs.
- Match status progresses from 未开始 through 预提交队员名单, 预备 and 进行中 to 已完成. Games omit lineup submission and finish at 已结束. Preserve unknown values for review.
- D requires roster clearance. E follows number_0 order and distinguishes unused third games from played zero scores. F shows unresolved slots as TBD with the returned code and uses mirrored names once available.
