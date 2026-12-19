# Tournament data schema

Primary source — [2026北卡华人匹克球友谊赛-Table Schema.xlsx](reference/2026%E5%8C%97%E5%8D%A1%E5%8D%8E%E4%BA%BA%E5%8C%B9%E5%85%8B%E7%90%83%E5%8F%8B%E8%B0%8A%E8%B5%9B-Table%20Schema.xlsx), worksheet `TablDA`, A1:C122. The four sections preserve the Table, Column Name and Description cells, including spelling and punctuation. Row numbers are worksheet locations. TBD in Description means the cell was blank. See [relationships](RELATIONSHIPS.md) and [rule mapping](BUSINESS_RULES.md).

## Integration metadata

[Snapshot](tablda/02_DATA_SCHEMA.md) §§2–4 describes 2026-12-15. The workbook below preserves the four-table business dictionary. Use the linked §4 subsections for case-sensitive keys, types and input kinds. Verify numeric field IDs, nullability, access and schema drift through approved metadata before use.

| Table | API ID | Snapshot rows | Source |
|---|---|---|---|
| Teams | 2099 | 14 | §4.1 |
| Team Members | 2098 | 257 | §4.2 |
| Team Matches | 2103 | 52 | §4.3 |
| INDV Matches | 2101 | 260 | §4.4 |
| Games | 2112 | 340 | §4.5 |
| Volunteers | 2109 | 23 | §4.6 |

Use integer id for a row within its table. [Business keys](RELATIONSHIPS.md) connect tables. Formula and Mirror are read-only. Input and Select still require authorization. Multi stores a JSON array encoded as text. Ignore formula/mirror companions. Check for template rows (row_hash cf_temp), test members and absent keys separately from valid zeros. §§6–8, 10 distinguish unplayed null points, empty results and zero PD. Missing fields remain unknown.

§§4.1, 5.3–5.4 identify group fld__3, organizer rank fld__1, all-stage matches matchtotal_10jlO and losses matchlosttotal_10HZi. Group WD and PD are matchwdtotal_10AWI and matchpdtotal_12Lt0. Verify group-only W/L/MP before displaying standings.

## WD and PD

The project owner confirmed both definitions on 2026-12-16. Team Matches rows 54–55 and 65–66 give the formulas for each side.

- **WD** measures the difference in individual matches won (individual matches won minus individual matches lost). A 3–2 team result gives the winning side WD +1.
- **PD** measures point difference (points won minus points lost). Its scope follows the record, from a game (120–121) through an individual match (90, 98) to a team match (55, 66).

Teams rows 15–20 cover the group stage only. Rows 15–16 give totals, 17–18 cover home matches and 19–20 cover guest matches. WD counts individual wins minus losses and PD includes points from all group-stage games.

## Team wins

Row 14 explicitly equates `Match,Total,Won` with `Match,Won,Total` (row 9). Both represent the same team win total. Row 9 (matchwontotal_9Ba6) duplicates row 14 (matchwinstotal_7HVe). Use once for all-stage W only.

## Review flags

- Verify returned Teams values against group-stage test fixtures, including teams that also played knockout matches.
- Rows 25–26 say “Seminar final”. Semifinal is inferred from SF and the rules. Row 82 has no corresponding guest number column in INDV Matches.
- Treat password, contact, signature and internal notes fields as restricted pending review. See [access requirements](AUTHENTICATION.md).

## Teams

33 fields. Table ID — TBD.

| Row | Column Name | Description |
|---|---|---|
| 2 | `名称` | Team name |
| 3 | `Password` | TBD |
| 4 | `抽签分组` | Group the team belongs to |
| 5 | `组内编号` | Team number within its group |
| 6 | `总体编号` | Team number overall |
| 7 | `Match,Won,H` | Total won team matches as home team |
| 8 | `Match,Won,G` | Total won team matches as guest team |
| 9 | `Match,Won,Total` | Total won team matches |
| 10 | `Match,Lost,H` | Total lost team matches as home team |
| 11 | `Match,Lost,G` | Total lost team matches as guest team |
| 12 | `Match,Lost,Total` | Total lost team matches |
| 13 | `Match,Total` | Total matches played |
| 14 | `Match,Total,Won` | Total team matches won, = Match,Won,Total |
| 15 | `Match,Total,WD` | Group stage individual matches, won - lost |
| 16 | `Match,Total,PD` | Point difference for all group stage games |
| 17 | `Match,WD-H` | Group stage individual matches, won - lost, as home team |
| 18 | `Match,PD-H` | Group stage all games point difference, as home team |
| 19 | `Match,WD-G` | Group stage individual matches, won - lost, as guest team |
| 20 | `Match,PD-G` | Group stage all games point difference, as guest team |
| 21 | `Group名次` | Ranking in group |
| 22 | `Group名次编号` | Ranking name in group |
| 23 | `QF结果` | Quarter Final result |
| 24 | `QF结果编号` | Quarter final result name |
| 25 | `SF赛结果` | Seminar final result |
| 26 | `SF赛结果编号` | Seminar final result name |
| 27 | `决赛结果,第三名` | Final 3rd place result |
| 28 | `决赛结果,冠亚军` | Final result |
| 29 | `介绍` | TBD |
| 30 | `队员到齐签到` | TBD |
| 31 | `Email` | TBD |
| 32 | `Phone` | TBD |
| 33 | `Action` | TBD |
| 34 | `Notes` | TBD |

## Team Matches

37 fields. Table ID — TBD.

| Row | Column Name | Description |
|---|---|---|
| 35 | `Name` | TBD |
| 36 | `Status` | TBD |
| 37 | `Day` | TBD |
| 38 | `Stage,Name` | Tournament stage name |
| 39 | `Stage,Format` | Tournament stage format |
| 40 | `分组H` | TBD |
| 41 | `Session` | TBD |
| 42 | `Starting Time` | TBD |
| 43 | `Time Slot` | TBD |
| 44 | `Team Match,No` | Team match no. |
| 45 | `Team Match,组内 No` | TBD |
| 46 | `Team Match,Format` | TBD |
| 47 | `Team H,组内编号` | TBD |
| 48 | `Team H,ID` | TBD |
| 49 | `Team H,Name` | TBD |
| 50 | `Team H,Email` | TBD |
| 51 | `Team H,Phone` | TBD |
| 52 | `Team H,Wins` | Individual matches WON as Home team for the current Team Match |
| 53 | `Team H,Losts` | Individual matches LOST as Home team for the current Team Match |
| 54 | `Team H,WD` | Individual matches WON/LOST Difference = IMs WON - IMs LOST, as Home Team |
| 55 | `Team H,PD` | Individual matches Point Difference = Points Won - Points Lost, for the current Team Match, as Home Team |
| 56 | `Team H,Result` | Won/Lost status of the Home team |
| 57 | `分组G` | TBD |
| 58 | `Team G,组内编号` | TBD |
| 59 | `Team G,ID` | TBD |
| 60 | `Team G,Name` | TBD |
| 61 | `Team G,Email` | TBD |
| 62 | `Team G,Phone` | TBD |
| 63 | `Team G,Wins` | Individual matches (IMs) WON as Guest team for the current Team Match |
| 64 | `Team G,Losts` | Individual matches (IMs) LOST as Guest team for the current Team Match |
| 65 | `Team G,WD` | Individual matches WON/LOST Difference = IMs WON - IMs LOST, as Guest Team |
| 66 | `Team G,PD` | Individual matches Point Difference = Points Won - Points Lost, for the current Team Match, as Guest Team |
| 67 | `Team G,Result` | Won/Lost status of the Guest team |
| 68 | `Courts` | TBD |
| 69 | `HT Password` | TBD |
| 70 | `GT Password` | TBD |
| 71 | `Notes` | TBD |

## INDV Matches

35 fields. Table ID — TBD.

| Row | Column Name | Description |
|---|---|---|
| 72 | `Team Match,No` | TBD |
| 73 | `Team Match,Name` | TBD |
| 74 | `Team Match,Format` | TBD |
| 75 | `Stage,Format` | TBD |
| 76 | `Stage,Name` | TBD |
| 77 | `Session` | TBD |
| 78 | `INDV Match No` | Individual match no |
| 79 | `Court` | TBD |
| 80 | `单项` | TBD |
| 81 | `Name` | TBD |
| 82 | `队伍H,编号` | TBD |
| 83 | `队伍H,Name` | TBD |
| 84 | `队伍H,Player 1` | TBD |
| 85 | `队伍H,Player 2` | TBD |
| 86 | `队伍H,Games Won` | The number of gams the team won for the present indiviudal match as H team |
| 87 | `队伍H,提交成绩人` | TBD |
| 88 | `队伍H,提交成绩人签名` | TBD |
| 89 | `队伍H,Result` | W:Won / L:Lost Result of the present IM for H team |
| 90 | `队伍H,PD` | Won/Lost Point Difference of all games as Home team for the current IM |
| 91 | `队伍G,Name` | TBD |
| 92 | `队伍G,Player 1` | TBD |
| 93 | `队伍G,Player 2` | TBD |
| 94 | `队伍G,Games Won` | The number of gams the team won for the present indiviudal match as Guest team |
| 95 | `队伍G,提交成绩人` | TBD |
| 96 | `队伍G,提交成绩人签名` | TBD |
| 97 | `队伍G,Result` | W:Won / L:Lost Result of the present IM for G team |
| 98 | `队伍G,PD` | Won/Lost Point Difference of all games as Guest team for the current IM |
| 99 | `Match Status` | TBD |
| 100 | `HT Password` | TBD |
| 101 | `GT Password` | TBD |
| 102 | `V Password` | TBD |
| 103 | `Volunteer,Name` | TBD |
| 104 | `Volunteer,签名` | TBD |
| 105 | `Volunteer,Notes` | TBD |
| 106 | `组委会` | TBD |

## Games

16 fields. Table ID — TBD.

| Row | Column Name | Description |
|---|---|---|
| 107 | `No` | Overall game no. |
| 108 | `Team Match,No` | The team match no the game belongs to |
| 109 | `Team Match,Format` | Tournament stage match format |
| 110 | `Stage Name` | Tournament stage name |
| 111 | `INDV Match,No` | Individual match no of the game |
| 112 | `INDV Match,Name` | Individual match name of the game |
| 113 | `IMG No` | Individual match game no |
| 114 | `Name` | Unique game name |
| 115 | `Game Status` | Status |
| 116 | `Points,H` | Home team points |
| 117 | `Points,G` | Guest team points |
| 118 | `Result,H` | Home team result, W for Won, L for Lost |
| 119 | `Result,G` | Guest team result, W for Won, L for Lost |
| 120 | `PD,H` | Home team point difference, Points,H - Points,G |
| 121 | `PD,G` | Guest team point difference, Points,G - Points,H |
| 122 | `Notes` | TBD |

## Reusable schema record

Repeat per table and field. Keep unverified values TBD and use sanitized samples only.

| Table name | Table ID | Description | Relationship references | Source and verification date |
|---|---|---|---|---|
| TBD | TBD | TBD | TBD | TBD |

| Field name | Field ID | API field name | Type | Description | Calculated or editable | Relationship references | Sample value |
|---|---|---|---|---|---|---|---|
| TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD |
