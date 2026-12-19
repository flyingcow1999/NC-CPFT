# Tournament rules and data dependencies

Authority — [2026北卡华人匹克球友谊赛-比赛规则.pdf](reference/2026%E5%8C%97%E5%8D%A1%E5%8D%8E%E4%BA%BA%E5%8C%B9%E5%85%8B%E7%90%83%E5%8F%8B%E8%B0%8A%E8%B5%9B-%E6%AF%94%E8%B5%9B%E8%A7%84%E5%88%99.pdf), dated 2026-08-08. Section numbers follow the PDF. References to rows use [DATA_SCHEMA.md](DATA_SCHEMA.md) from [2026北卡华人匹克球友谊赛-Table Schema.xlsx](reference/2026%E5%8C%97%E5%8D%A1%E5%8D%8E%E4%BA%BA%E5%8C%B9%E5%85%8B%E7%90%83%E5%8F%8B%E8%B0%8A%E8%B5%9B-Table%20Schema.xlsx). Page impacts are design interpretations. No backend behavior has been verified.

## R1 · Purpose, teams and eligibility (p. 1 §§I–II, p. 3 §X)

Promote healthy activity, participation, fair play and friendship among North Carolina Chinese communities, especially beginners and intermediate players (友谊第一、比赛第二). Draw 14 teams into A and B, seven each. Teammates wear matching colors. A player represents one team and plays at most one event per team match.

[组队指导意见](reference/组队指导意见%20-%202026北卡华人匹克球友谊赛.pdf) §§I–III, VI encourages teams to prioritize active members, develop beginners and intermediate players and invite experienced players to mentor them. Avoid recruiting strong players across teams for competitive advantage. Players with several affiliations choose in consultation with teams. The committee neither selects individual members nor checks identity, origin or residence. Treat these preferences as guidance on A and G. The document sets no roster size or skill quotas. Its internal title uses 联谊赛 while the filename uses 友谊赛. We assume both refer to this event.

Under §§IV–V, one team per association is the norm. A second requires committee approval. Joint teams are discouraged. Unaffiliated players can request committee placement or formation of another team. For shortages, recruit and train internally first, then consult other teams or seek committee coordination.

Teams rows 2, 4–6, 29–30 cover identity, draw, introduction and check-in. INDV Matches rows 84–85, 92–93 contain doubles slots. Stable player IDs, roster verification and how second-team approval is recorded remain TBD.

## R2 · Group stage 小组循环赛 (p. 1 §§III–IV)

Saturday, November 14, 2026. Each team plays the other six in its group once over seven rounds, with one team per group resting each round. Top four per group advance. Derived schedule check — 21 fixtures per group, 42 total. Team Matches rows 37–47, 57–58 and 68 are candidates. Confirm how rounds and byes are represented and how group totals exclude later stages.

## R3 · Knockout stage 淘汰赛 (pp. 1–2 §§III, V)

Sunday, November 15. A1 means first place in A here. Use confirmed group ranks, never infer seeds from draw order.

| Quarterfinal pairing | Semifinal opponent for the winner |
|---|---|
| A1 vs B4 | Winner of B2 vs A3 |
| A2 vs B3 | Winner of B1 vs A4 |
| B1 vs A4 | Winner of A2 vs B3 |
| B2 vs A3 | Winner of A1 vs B4 |

Semifinal winners contest first and second, losers contest third and fourth. Teams rows 21–28 contain rank and outcome labels. Team Matches rows 38–39, 46, 48–49, 59–60 describe stages and sides. Snapshot §5.4 gives candidate slots and codes. Confirm advancement with organizers.

## R4 · Team scoring 团体赛 (p. 2 §VI)

Play all five even after a clinch. Each individual match contributes one to its winner and zero to its loser. The higher total wins. Completed ordinary results in winner-first order are 5–0, 4–1 or 3–2. Keep Home and Guest orientation on screen. Each side may take one one-minute timeout per game.

An individual forfeit (弃权), including after play begins, is a 0–1 loss with 0–15 in group play or 0–2 with 0–11 game scoring in best-of-three. Handling previously played points, game records and forfeit flags is TBD. See R6 for injuries and R7 for team withdrawals.

Team Matches rows 52–56 and 63–67 describe side wins, losses, WD (individual wins minus losses), PD (points won minus lost) and result. These are different measures. Timeout and exceptional decision storage TBD.

## R5 · Games and court procedure (p. 2 §VII)

Spin a paddle before each individual match for choice of end. The other side serves first. Use assigned courts and committee-provided balls. Teams cannot move themselves.

| Stage | Win condition | Change ends |
|---|---|---|
| Group | One game to 15, win by two after 14–14, first to 20 wins regardless of margin | Immediately at first 8 without a break. No extra switch in extended play |
| Quarterfinal through medal matches | Best of three to 11, win by two after 10–10, hard cap 15 | After games one and two, and at first 6 in game three. No extra switch in extended play |

INDV Matches rows 74–80 specify context. Games rows 113–121 cover sequence, name, status, points, W/L and opposite point differences. INDV Matches rows 86, 89–90, 94, 97–98 describe games won, W/L and points differential across games. Confirm status values and who validates scores.

## R6 · Lineups 出场名单 (p. 2 §VIII)

Both teams simultaneously submit to the referee before each team match. Lock on submission. Pair like categories only — 男双1 (MD1), 男双2 (MD2), 混双1 (XD1), 混双2 (XD2), 女双1 (WD1). Codes follow the project and sketch E. Snapshot §6 lists the five Chinese labels above and abbreviates 女双1 as WD. Keep WD1 for the event to distinguish it from win difference. Apply R1 to all player slots.

No substitution in a started event. For an injury preventing continuation the committee decides actual result versus retirement. An eligible teammate may replace the player in the next team match. Submission timestamp, simultaneous release, lineup recipient under self-officiating and locking mechanism are TBD. Score submitter fields do not establish lineup approval.

## R7 · Group ranking 小组排名 (p. 3 §IX)

1. Compare team match wins (团体胜场).
2. For two tied teams, the head-to-head winner ranks higher.
3. For three or more tied teams compare individual match wins (单项胜场).
4. If still tied compare individual point differential (单项净分).
5. Then compare head-to-head point differential (双方相互比赛净分).
6. Draw lots if still unresolved.

For forfeiting, withdrawn or disqualified teams the committee decides whether to retain completed results or apply uniform 0–5 losses based on tournament progress. Do not auto-award or overwrite scores.

Use Teams.Group名次 and Group名次编号 (21–22) as candidate outputs. Rows 9 and 14 represent the same team win total. Count it once. Rows 15–20 specify group-stage totals and home and guest splits. WD and PD are defined in [the schema notes](DATA_SCHEMA.md#wd-and-pd). A group-wide individual win total, tie subset scope, restart after a partial tie, head-to-head differential for multiple teams, draw recording and decision overrides are TBD. WD is not evidence of individual win count. Sketch B's points system is absent from §IX.

## R8 · Officiating and discipline (pp. 3–4 §§XI, XIII)

One chief referee interprets technical rules and coordinates without judging individual matches. Players self-officiate (自裁), treat uncertain line and fault calls with honesty and courtesy, and resolve disputes first between players, then team leaders, then the committee whose ruling is final. Respect officials, opponents, volunteers and staff. The committee may disqualify unsporting participants. For omissions it interprets and applies current USA Pickleball rules. Applicable edition TBD.

INDV Matches rows 87–88, 95–96, 99–106 suggest reporting and review. Signature requirements, decision history and permissions TBD.

## R9 · Timing (p. 3 §XII)

The committee publishes round starts and courts. Assemble and confirm lineups ten minutes early. Absence ten minutes after start loses that event. If none of the five can start on time, a team loss is discretionary. Vacate courts immediately after play. See Team Matches rows 36–43, 68 and INDV Matches rows 79, 99. Check-in granularity, official clock and adjudication records TBD.

## R10 · All-Star exhibition 全明星表演赛 (p. 4 §XIV)

After official play on day two, A and B each field an All-Star team. After the draw the committee consults teams to select a leader and captain per group. Each team normally recommends two players (one man and one woman is an example). Leaders and captains may adjust by agreement for fatigue, schedules or availability while respecting team preferences. Play the same five events under finals rules. Exclude all exhibition results from official standings and awards. Stage designation, exhibition roster source and handling of the one-team restriction are TBD.

## Page impact and verification

| Page | Rules | Implication |
|---|---|---|
| A Overview | R1–R5, R10 | Explain format, dates, progress and separate exhibition |
| B Standings | R2, R7, R10 | Show official group rankings only |
| C Schedule | R2–R3, R5, R9–R10 | Show assigned dates, courts, byes and exhibition separately |
| D Team | R1–R4, R7, R10 | Separate roster, group statistics and later matches |
| E Match | R4–R6, R8–R9 | Preserve sides, five events, games and adjudicated outcomes |
| F Bracket | R2–R3, R7, R10 | Follow official seeds, crossover and both medal matches |
| G Team portal | R1, R6, R8–R9 | Check eligibility, arrival and dispute guidance |
| H Lineup | R1, R4, R6, R9 | Enforce unique players, paired events and lock |
| I Score entry | R4–R6, R8–R9 | Distinguish ordinary scores from rulings |
| J Volunteer | R5, R8–R9 | Support assigned courts without assuming judging authority |
| K Organizer | R1–R3, R6–R10 | Coordinate draw, schedule, rulings, advancement and exhibition |
| L Results | R3–R10 | Respect decisions, ranking order and exclusions |

Retrieve existing calculations from TablDA through the REST API. Verify formulas, stage scope and refresh timing against [test fixtures](TEST_CASES.md). Missing outputs require clarification. Never recreate rankings, scores, differentials or bracket progression in JavaScript.

## Snapshot conflicts

Compare [schema §§1–2, 4–6, 8–9](tablda/02_DATA_SCHEMA.md) with the rules cited in R2–R7 and R10.

- Rules §IV gives 21 fixtures per group, 42 total. The snapshot reports 44 group and eight knockout fixtures. Identify both extra fixtures and confirm exhibition treatment before using counts or results.
- §5.4 suggests fallback sorting by wins, WD and PD and recounting group wins. Neither establishes the official §IX order. Use organizer rank when confirmed. Request authoritative group-only totals and provisional ordering. Never derive either locally.
- Rules §V pairs the winners of fixtures 45 and 47, and 48 and 46 by the snapshot's quarterfinal participants. The semifinal codes pair W1/W2 and W3/W4. Confirm code assignments before assuming sequential numbering. §8 reports duplicate QF_W3. Organizers must reconcile it. §4.1 describes manually entered advancement codes in formula columns without formulas. Keep those read-only pending clarification.
- §§5.1–5.2 describe upward aggregation from Games through individual to team results. Confirm finality during partial play, tied game counts, forfeits and withdrawals before displaying a winner. Team Members §4.2 supplies roster candidates but cannot establish eligibility exceptions.

## Result calculation and score submission

R4–R7 define scoring, individual categories and tie-breaking. Use only TablDA results. For Page I, authorized submitter identity, allowed score transitions, validation of forfeits, correction rights and final confirmation are TBD. Require backend validation and verify returned game, event and fixture results after separately approved test writes.
