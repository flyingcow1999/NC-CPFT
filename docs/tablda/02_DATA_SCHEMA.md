# 02 — Tournament data schema

The tournament data lives in six TablDA tables owned by the TablDA user
**`tutorials.tablda@gmail.com` (user ID 102)**. This file describes those tables, their
columns, how they link to each other and how TablDA calculates results. How to call
the API is in [`01_REST_API.md`](01_REST_API.md).

> Source: a copy of the TablDA database taken on 2026-12-15. Column lists can change
> when the owner edits the tables. Before relying on a column, compare with
> `GET /api/v1/tables/{id}/fields`.

---

## 1. The tournament in one paragraph

A pickleball team tournament: **14 teams** in **two groups (A and B) of 7**. Each
group plays a **round robin** (21 team matches per group, 44 group team matches in
the data). The top four of each group go to a **knockout**: quarter-finals,
semi-finals, a final and a 3rd-place match (8 team matches, 52 in total). A **team
match** is made of **5 individual matches** (two men's doubles, two mixed doubles,
one women's doubles). In the group stage an individual match is **one game** to 15
points (cap 20); in the knockout it is **best of three games** to 11 (cap 15). The
team that wins more individual matches wins the team match.

Most labels in the data are in Chinese. This document gives the English meaning of
every label the portal needs.

---

## 2. Tables

| Table (name in TablDA) | Table ID | db_name | Rows | One row is |
|---|---|---|---|---|
| Teams | **2099** | `teams20261021221252` | 14 | a team, with its group, code and standings |
| Team Members | **2098** | `team_members20261021221310` | 257 | a registered player |
| Team Matches | **2103** | `team_matches20261024143107` | 52 | a team match (team H vs team G) |
| INDV Matches | **2101** | `copy_matches20261024133905` | 260 | an individual match (a doubles pair vs a pair) inside a team match |
| Games | **2112** | `copy_indv_matches20261201031852` | 340 | one game of an individual match (points) |
| Volunteers | **2109** | `volunteers20261109200240` | 23 | a volunteer (court referee / score keeper) |

Use the **table ID** in API calls. `db_name` is the physical table name; the API does
not need it.

Suggested `js/config.js`:

```js
export const TABLES = {
  teams: 2099, teamMembers: 2098, teamMatches: 2103,
  indvMatches: 2101, games: 2112, volunteers: 2109,
};
```

### Naming conventions in the data

- **H / G** = **Home / Guest** side of a match (the TablDA UI also says A / B in a few
  places, for example "Team A Players"). Not about venue: H is simply the first team.
- **TM** = team match, **IM** / **INDV** = individual match.
- **W / L** = won / lost. **WD** = win difference (individual matches won − lost).
  **PD** = point difference (game points scored − conceded).
- Display names with a comma ("Team H,Name") are grouped headers in TablDA: "Team H"
  is the group, "Name" the column.

---

## 3. Relationships

There are **no foreign-key IDs**. Tables are joined on **business keys** (codes and
numbers), the same way TablDA's own reference conditions join them.

```
                       Teams (2099)
            team code fld__5  ("A1".."B7")
            team name fld__0  ("福建队")
              ▲          ▲                 ▲
              │          │                 │ name
  Team H ID / │          │ team name       │
  Team G ID   │          │                 │
  (teama_1z3O,│          │           Team Members (2098)
   teamb_2yGR)│          │           fld__0 = team name
              │          │
        Team Matches (2103)   key: Team Match No  matchno_1ovk (1..52)
              ▲                         ▲
              │ teammatch_2hHJ          │ teammatch_2hHJ
              │                         │
        INDV Matches (2101)  key: INDV Match No  number_0 (1..260, unique)
              ▲
              │ number_0
              │
            Games (2112)     one row per game: 1 (group stage) or up to 3 (knockout)

        INDV Matches.fld__355Pi (volunteer name)  →  Volunteers.name_0biN
```

| From (child) | Column | To (parent) | Column | Cardinality |
|---|---|---|---|---|
| Team Members | `fld__0` (team name) | Teams | `fld__0` (name) | many → 1 |
| Team Matches | `teama_1z3O` (Team H ID) | Teams | `fld__5` **or** `fld__5VGg` **or** `qf5XLvl_7rRv` **or** `sfAhFqo_9U7s` (see §5.4) | many → 1 |
| Team Matches | `teamb_2yGR` (Team G ID) | Teams | same as above | many → 1 |
| INDV Matches | `teammatch_2hHJ` | Team Matches | `matchno_1ovk` | 5 → 1 |
| INDV Matches | `hometeam_1` / `guestteam_4` | Teams | `fld__5` (team code) | many → 1 |
| INDV Matches | `hometeamplayer1_2`, `hometeamplayer2_3` | Team Members | `fld__1` (player name), where member's team = home team name | many → 1 |
| INDV Matches | `guestteamplayer1_5`, `guestteamplayer2_6` | Team Members | `fld__1`, where member's team = guest team name | many → 1 |
| INDV Matches | `fld__355Pi` | Volunteers | `name_0biN` | many → 1 |
| Games | `number_0` | INDV Matches | `number_0` | 1–3 → 1 |
| Games | `teammatch_2hHJ` | Team Matches | `matchno_1ovk` | many → 1 |

Joins between team matches and teams use **text values**, so a typo in a code breaks
the link. Player names in INDV Matches are copies of the text in Team Members, not IDs.

---

## 4. Columns

Legend for **Kind**:

- **Input** — typed value; writable through the API.
- **Select** — one value from a fixed list (§6) or from another table; writable.
- **Multi** — several values; stored as a JSON array **string**, e.g. `"[\"1\",\"2\"]"`.
- **Formula** — calculated by TablDA (§5). **Read-only**: TablDA recalculates it after
  every write. The row also carries `<key>_formula` with the formula text; ignore it.
- **Mirror** — copied by TablDA from a linked row in another table. **Read-only**. The
  row may also carry `<key>_mirror`; ignore it.
- **Secret** — must never be shown on any public page or sent to the browser of an
  unauthorised user (see §7).

Every table also has system columns: `id` (row ID), `row_order`, `row_hash`,
`static_hash`, `created_by`, `created_on`, `modified_by`, `modified_on`, `deleted_at`,
`refer_tb_id`, `request_id`, `sys_notes`. Only `id` is useful to the portal (to
update or delete a row).

### 4.1 Teams — 2099

| Key | Display name | English | Type | Kind | Notes |
|---|---|---|---|---|---|
| `fld__0` | 名称 | Team name | String | Input | e.g. `福建队` (Fujian Team). Shown everywhere. |
| `fld__3` | 抽签分组 | Draw group | String | Select | `A` or `B` |
| `fld__4` | 组内编号 | Number in group | Integer | Select | 1–7 |
| `fld__5` | 总体编号 | **Team code** | String | Formula | `{group}{number}`, e.g. `A1`. Main team key. |
| `fld__1` | Group名次 | Group rank | Integer | Input | final rank in the group (1–7), entered by organisers after the group stage |
| `fld__5VGg` | Group名次编号 | Group rank code | String | Formula | `{group}W{rank}`, e.g. `AW1` = group A winner. Empty until rank is set. |
| `qfTBopY_56Sh` | QF结果 | QF result | String | Input | `W` / `L` / empty |
| `qf5XLvl_7rRv` | QF结果编号 | QF winner code | String | Input* | `QF_W1`…`QF_W4` for QF winners |
| `fld__64qT` | SF赛结果 | SF result | String | Input | `W` / `L` / empty |
| `sfAhFqo_9U7s` | SF赛结果编号 | SF result code | String | Input* | `SF_W1`, `SF_W2` (winners), `SF_L1`, `SF_L2` (losers) |
| `fld__7iJg` | 决赛结果,冠亚军 | Final result | String | Input | `W` = champion, `L` = runner-up |
| `fld__25uur` | 决赛结果,第三名 | 3rd-place match result | String | Input | `W` = 3rd place, `L` = 4th |
| `matchwins_5RLO` | Match,Won,H | TMs won as H | Integer | Formula | all stages |
| `matchwinsg_663h` | Match,Won,G | TMs won as G | Integer | Formula | all stages |
| `matchwontotal_9Ba6` | Match,Won,Total | **TMs won** | Integer | Formula | H + G |
| `matchwinstotal_7HVe` | Match,Total,Won | TMs won | Integer | Formula | duplicate of `matchwontotal_9Ba6` |
| `matchlosth_7F7S` | Match,Lost,H | TMs lost as H | Integer | Formula | |
| `matchlostg_9awf` | Match,Lost,G | TMs lost as G | Integer | Formula | |
| `matchlosttotal_10HZi` | Match,Lost,Total | **TMs lost** | Integer | Formula | |
| `matchtotal_10jlO` | Match,Total | TMs played | Integer | Formula | won + lost |
| `matchwdtotal_10vSm` | Match,WD-H | WD as H | Integer | Formula | **group stage only** |
| `matchwdgtotal_11hAB` | Match,WD-G | WD as G | Integer | Formula | group stage only |
| `matchwdtotal_10AWI` | Match,Total,WD | **Win difference** | Integer | Formula | group stage only |
| `matchpdh_13Yvj` | Match,PD-H | PD as H | Integer | Formula | group stage only |
| `matchpdg_155Z6` | Match,PD-G | PD as G | Integer | Formula | group stage only |
| `matchpdtotal_12Lt0` | Match,Total,PD | **Point difference** | Integer | Formula | group stage only |
| `fld__25TR0` | 队员到齐签到 | Team checked in | Boolean | Input | 1 = all players arrived |
| `fld__2` | 介绍 | Introduction | String | Input | free text, mostly empty |
| `email_12DW4` | Email | Captain e-mail(s) | Email | Input, **Secret** | may hold several, `;`-separated |
| `phone_13av9` | Phone | Captain phone | Phone Number | Input, **Secret** | |
| `password_14OcP` | Password | Team password | Auto String | **Secret** | 5-character code generated by TablDA |
| `action_28fmb` | Action | Organiser action | String | Select | triggers TablDA e-mails: `发送密码` (send password), `发送预提交队员名单通知` (send line-up notice). Do not write from the portal unless that is intended. |
| `notes_2994H` | Notes | Notes | String | Input | |

\* `qf5XLvl_7rRv` and `sfAhFqo_9U7s` are formula columns in TablDA but have no formula;
their values are typed per row by the organisers.

### 4.2 Team Members — 2098

| Key | Display name | English | Type | Kind | Notes |
|---|---|---|---|---|---|
| `fld__0` | 队伍名称 | Team name | String | Select | value of Teams `fld__0`. Required. |
| `fld__1` | 姓名 | Player name | String | Input | Chinese or English. Required. Used as the player key in INDV Matches. |
| `fld__2` | 昵称 | Nickname | String | Input | e.g. WeChat name |
| `fld__35kS` | 性别 | Gender | String | Select | `男(Male)`, `女(Female)`. Required. |
| `fld__3` | 球龄 | Years playing | Integer | Input | Required. (Values look like months for some players.) |
| `fld__4vpD` | 类别 | Category | String | Select | `参加比赛(Competing)` or `不参加比赛(只参加训练，Training Only)`. Required. Only **Competing** players play matches. |
| `duprrating_6aJg` | DUPR Rating | DUPR rating | String | Input | text: number, `NA` or empty |
| `fld__8cVw` | 免责声明签署状态 | Waiver signed | Boolean | Input | |
| `fld__7G9n` | 电子邮件 | E-mail | Email | Input, **Secret** | |
| `fld__4` | 附注 | Notes | String | Input | free text from registration. TablDA's row group "NOT TESTING" treats `fld__4 = TESTING` as a test row; there are none now, but exclude such rows if they appear. |

### 4.3 Team Matches — 2103

| Key | Display name | English | Type | Kind | Notes |
|---|---|---|---|---|---|
| `matchno_1ovk` | Team Match,No | **Team match number** | Integer | Input | 1–52, unique. Key used by INDV Matches and Games. |
| `name_7WBo` | Name | Match name | String | Formula | `A4:东北队 vs A5:西北队` |
| `stagename_47nB` | Stage,Name | Stage | String | Select | `Group`, `Quarter-Finals`, `Semi-Finals`, `Final`, `3rd Place` (see §6) |
| `stage_2PW1` | Stage,Format | Stage type | String | Select | `RoundRobin` or `Knockout` |
| `status_17wdr` | Status | Match status | String | Select | see §6 |
| `day_13yXB` | Day | Day | Integer | Input | 1 = group stage (AM and PM sessions), 2 = knockout |
| `session_42mf` | Session | Session | String | Input | `AM` / `PM` (empty for knockout) |
| `startingtime_0GCt` | Starting Time | Start time | String | Input | text, e.g. `8:00` |
| `timeslot_2OhE` | Time Slot | Time slot | Integer | Input | order of rounds within a day |
| `number_8Ejl` | Team Match,组内 No | Number within group | Integer | Input | |
| `matchformat_4vsI` | Team Match,Format | Game format | String | Input | `一局15分(20)` = 1 game to 15, cap 20; `三局两胜11分(15)` = best of 3 to 11, cap 15 |
| `court_3FCB` | Courts | Courts used | String | Multi | e.g. `"[\"1\",\"2\",\"3\",\"4\",\"5\"]"` — one court per individual match |
| `fld__4o0O` | 分组H | Team H code prefix | String | Input | `A`, `B`, `AW`, `BW`, `QF_W`, `SF_W`, `SF_L` |
| `teamh_51h2` | Team H,组内编号 | Team H number | String | Input | |
| `teama_1z3O` | Team H,ID | **Team H code** | String | Formula | prefix + number: `A4`, `AW1`, `QF_W1`, `SF_W1` |
| `teamhname_2m1G` | Team H,Name | Team H name | String | Mirror | from Teams |
| `teamhwins_15Ysk` | Team H,Wins | IMs won by H | Integer | Formula | |
| `teamhlosts_16Cdl` | Team H,Losts | IMs lost by H | Integer | Formula | |
| `teamhwd_172XS` | Team H,WD | H win difference | Integer | Formula | |
| `teamhpd_18NhY` | Team H,PD | H point difference | Integer | Formula | |
| `teamhresult_17Dv7` | Team H,Result | **H result** | String | Formula | `W` / `L` / empty (not played) |
| `gwDUQv_21Tw2` | 分组G | Team G code prefix | String | Input | |
| `teamg_8KWI` | Team G,组内编号 | Team G number | String | Input | |
| `teamb_2yGR` | Team G,ID | **Team G code** | String | Formula | |
| `teamgname_4vu5` | Team G,Name | Team G name | String | Mirror | |
| `teamgwins_22ciM` | Team G,Wins | IMs won by G | Integer | Formula | |
| `teamglosts_234XU` | Team G,Losts | IMs lost by G | Integer | Formula | |
| `teamgwd_26BWG` | Team G,WD | G win difference | Integer | Formula | |
| `teamgpd_28C6n` | Team G,PD | G point difference | Integer | Formula | |
| `teamgresult_25qn9` | Team G,Result | **G result** | String | Formula | |
| `teamhemail_14Euo`, `teamgemail_192up` | Team H/G,Email | captains' e-mails | Email | Mirror, **Secret** | |
| `teamhphone_15ncD`, `teamgphone_20WJe` | Team H/G,Phone | captains' phones | Phone | Mirror, **Secret** | |
| `htpassword_32yn0`, `gtpassword_332W0` | HT/GT Password | team passwords | String | Mirror, **Secret** | |
| `notes_4JG0` | Notes | Notes | String | Input | |

### 4.4 INDV Matches — 2101

| Key | Display name | English | Type | Kind | Notes |
|---|---|---|---|---|---|
| `number_0` | INDV Match No | **Individual match number** | Integer | Input | 1–260, unique. Key used by Games. |
| `teammatch_2hHJ` | Team Match,No | Team match number | Integer | Select | → Team Matches `matchno_1ovk` |
| `teammatchno_1eJ3` | Team Match,Name | Team match name | String | Mirror | |
| `teammatchformat_18Qb` | Team Match,Format | Game format | String | Mirror | |
| `stagecategory_3i9F` | Stage,Format | Stage type | String | Mirror | `RoundRobin` / `Knockout` |
| `stagename_4oNz` | Stage,Name | Stage | String | Mirror | |
| `session_1` | Session | Session | String | Mirror | |
| `matchstatus_2344X` | Match Status | Status | String | Mirror | status of the parent team match |
| `fld__5yLc` | 单项 | **Event** | String | Select | `男双1` Men's Doubles 1, `男双2` Men's Doubles 2, `混双1` Mixed Doubles 1, `混双2` Mixed Doubles 2, `女双1` Women's Doubles |
| `court_5gzM` | Court | Court | String | Select | one of the parent team match's courts |
| `matchname_4ri9` | Name | Name | String | Formula | `{team match name}-{event}` |
| `hometeam_1` | 队伍H,编号 | Team H code | String | Mirror | |
| `hometeamname_2` | 队伍H,Name | Team H name | String | Mirror | |
| `hometeamplayer1_2` | 队伍H,Player 1 | H player 1 | String | Select | player name from Team Members of team H |
| `hometeamplayer2_3` | 队伍H,Player 2 | H player 2 | String | Select | |
| `hgameswon_142sK` | 队伍H,Games Won | Games won by H | Integer | Formula | from Games |
| `hometeamresult_4` | 队伍H,Result | **H result** | String | Formula | `W` / `L` / empty |
| `apd_12QLH` | 队伍H,PD | H point difference | Integer | Formula | |
| `hEIRLr_14tAi` | 队伍H,提交成绩人 | H score submitter | String | Select | player of team H who confirmed the score |
| `h5X7Al_15A0F` | 队伍H,提交成绩人签名 | H submitter signature | String | Input | |
| `guestteam_4` | 队伍G,编号 | Team G code | String | Mirror | |
| `guestteamname_7` | 队伍G,Name | Team G name | String | Mirror | |
| `guestteamplayer1_5` | 队伍G,Player 1 | G player 1 | String | Select | |
| `guestteamplayer2_6` | 队伍G,Player 2 | G player 2 | String | Select | |
| `ggameswon_23gB4` | 队伍G,Games Won | Games won by G | Integer | Formula | |
| `guestteamresult_10` | 队伍G,Result | **G result** | String | Formula | |
| `bpd_18xWq` | 队伍G,PD | G point difference | Integer | Formula | |
| `gm7h0K_227Ex` | 队伍G,提交成绩人 | G score submitter | String | Select | |
| `gSATEP_23irF` | 队伍G,提交成绩人签名 | G submitter signature | String | Input | |
| `fld__355Pi` | Volunteer,Name | Volunteer | String | Select | → Volunteers `name_0biN` |
| `volunteer_37RY2` | Volunteer,签名 | Volunteer signature | String | Input | |
| `volunteernotes_36ozS` | Volunteer,Notes | Volunteer notes | String | Input | |
| `fld__36w9d` | 组委会 | Organising committee note | String | Input | |
| `password_24XMi` | HT Password | team H password | String | Mirror, **Secret** | |
| `gtpassword_25y4Z` | GT Password | team G password | String | Mirror, **Secret** | |
| `vpassword_35fl2` | V Password | volunteer password | String | Mirror, **Secret** | |

### 4.5 Games — 2112

| Key | Display name | English | Type | Kind | Notes |
|---|---|---|---|---|---|
| `number_0` | INDV Match,No | Individual match number | Integer | Input | → INDV Matches `number_0` |
| `fld__5yLc` | IMG No | **Game number** | Integer | Input | 1, 2, 3 within the individual match |
| `noHLwHs_42sI` | No | Game serial number | Integer | Input | |
| `teammatch_2hHJ` | Team Match,No | Team match number | Integer | Input | → Team Matches `matchno_1ovk` |
| `teammatchno_1eJ3` | INDV Match,Name | Individual match name | String | Mirror | |
| `teammatchformat_18Qb` | Team Match,Format | Game format | String | Mirror | |
| `stagename_3BtU` | Stage Name | Stage | String | Mirror | |
| `matchname_4ri9` | Name | Name | String | Formula | `{individual match name}-{game no}` |
| `status_22onb` | Game Status | **Game status** | String | Select | see §6 |
| `pointsh_37Ywo` | Points,H | **Points H** | Integer | Input | entered by score keepers |
| `pointsg_38uwK` | Points,G | **Points G** | Integer | Input | |
| `resulth_11nK8` | Result,H | Result H | String | Formula | `W` if Points H > Points G |
| `resultg_129RO` | Result,G | Result G | String | Formula | |
| `pdh_13wV1` | PD,H | PD H | Integer | Formula | Points H − Points G |
| `pdg_14D8J` | PD,G | PD G | Integer | Formula | |
| `alert_40uws` | Notes | Notes | String | Input | `待核查` = "needs review" (used as a flag) |

Group-stage individual matches have one Games row; knockout ones have three. A third
game that is not needed stays at status `未开始` with empty points.

### 4.6 Volunteers — 2109

| Key | Display name | English | Type | Kind | Notes |
|---|---|---|---|---|---|
| `name_0biN` | Name | Volunteer name | String | Input | key used by INDV Matches |
| `fld__2GXU` | 签到 | Checked in | Boolean | Input | |
| `notes_24n4` | Notes | Notes | String | Input | |
| `password_1wFe` | Password | Volunteer password | Auto String | **Secret** | |

---

## 5. Calculations (what TablDA computes)

All formulas run inside TablDA. The portal **reads** the results and must not
reimplement them, except for display-only work (sorting, grouping).

### 5.1 Game → individual match (Games → INDV Matches)

```
Games:        Result,H = W if PointsH > PointsG, L if less, empty if no points
              PD,H     = PointsH − PointsG
INDV Matches: Games Won H = count of its Games with Result,H = W
              Result H    = W if GamesWonH > GamesWonG, else L (empty if no games won)
              PD H        = sum of PD,H over its games
```

### 5.2 Individual match → team match (INDV Matches → Team Matches)

```
Team H,Wins  = count of its INDV Matches with Result H = W
Team H,Losts = count with Result H = L
Team G,Wins  = Team H,Losts;   Team G,Losts = Team H,Wins
Team H,WD    = Wins − Losts (empty if not played)
Team H,PD    = sum of INDV Matches' PD H
Team H,Result = W if Wins > Losts, else L (empty if not played)
```

With 5 individual matches there is always a winner (e.g. 3:2). A team-match score
"3 : 2" is `teamhwins_15Ysk : teamgwins_22ciM`.

### 5.3 Team match → team (Team Matches → Teams)

```
Match,Won,H  = count of Team Matches where this team is H and Team H,Result = W
Match,Won,G  = same as G
Match,Total,WD = sum of WD over GROUP-stage team matches (H and G sides)
Match,Total,PD = sum of PD over GROUP-stage team matches
```

Won/lost counts include **all stages**; WD and PD include **only the group stage**.

### 5.4 Standings and bracket codes

- **Team code** `fld__5` = group + number (`A1` … `B7`). Group team matches use it.
- **Group rank** `fld__1` is typed by organisers when the group stage ends. It gives the
  **group rank code** `fld__5VGg` = group + `W` + rank (`AW1` = A winner, `BW4` = B 4th).
- Knockout team matches name their teams with codes, and Team Matches looks up each
  side in Teams by **any** of: team code, group rank code, QF code, SF code. This is how
  the bracket fills itself in once results are entered:

| Stage | Team match No | Team H | Team G |
|---|---|---|---|
| Quarter-Finals | 45 | `AW1` | `BW4` |
| Quarter-Finals | 46 | `AW2` | `BW3` |
| Quarter-Finals | 47 | `AW3` | `BW2` |
| Quarter-Finals | 48 | `AW4` | `BW1` |
| Semi-Finals | 49 | `QF_W1` | `QF_W2` |
| Semi-Finals | 50 | `QF_W3` | `QF_W4` |
| Final | 52 | `SF_W1` | `SF_W2` |
| 3rd Place | 51 | `SF_L1` | `SF_L2` |

`QF_W1…4` and `SF_W1/2`, `SF_L1/2` are typed into Teams by organisers. A knockout
team-match side whose code is not yet assigned shows an empty team name: display it
as "TBD" with the code (e.g. "Winner QF1").

**Group standings** (Page B): list Teams of one group (`fld__3`). If group ranks
(`fld__1`) are filled, sort by them. Otherwise sort by won team matches
(`matchwontotal_9Ba6`) desc, then win difference (`matchwdtotal_10AWI`) desc, then point
difference (`matchpdtotal_12Lt0`) desc. Organisers may break ties differently (head to
head), which is why `fld__1` takes precedence. During the knockout, `matchwontotal_9Ba6`
also counts knockout wins; for a pure group table count group wins from Team Matches
(`stagename_47nB = Group`).

---

## 6. Value lists

### Team match status — Team Matches `status_17wdr` (mirrored to INDV Matches `matchstatus_2344X`)

The workflow of a team match, in order:

| Value | English | Meaning |
|---|---|---|
| `未开始` | Not started | scheduled |
| `预提交队员名单` | Line-up submission | teams submit their players for each event |
| `预备` | Ready | line-ups locked, waiting for courts |
| `进行中` | In progress | being played; scores are entered |
| `已完成` | Completed | final |

### Game status — Games `status_22onb`

| Value | English |
|---|---|
| `未开始` | Not started |
| `预备` | Ready |
| `进行中` | In progress |
| `已结束` | Finished |

### Stage — Team Matches `stagename_47nB`

Values in the data: `Group`, `Quarter-Finals`, `Semi-Finals`, `Final`, `3rd Place`.
The TablDA drop-down offers `Group`, `Quarter-Finals (QFs)`, `Semi-Finals (SFs)`,
`Finals` — the **data** values above are what is stored; match on those. Stage type
`stage_2PW1`: `RoundRobin`, `Knockout`.

### Event — INDV Matches `fld__5yLc`

| Value | English | Short |
|---|---|---|
| `男双1` | Men's Doubles 1 | MD1 |
| `男双2` | Men's Doubles 2 | MD2 |
| `混双1` | Mixed Doubles 1 | XD1 |
| `混双2` | Mixed Doubles 2 | XD2 |
| `女双1` | Women's Doubles | WD |

Order of events inside a team match = `number_0` ascending.

### Other lists

| Column | Values |
|---|---|
| Teams `fld__3` (group) | `A`, `B` |
| Team Members `fld__35kS` (gender) | `男(Male)`, `女(Female)` |
| Team Members `fld__4vpD` (category) | `参加比赛(Competing)`, `不参加比赛(只参加训练，Training Only)` |
| Courts | `1` … `10`; a team match uses 5 courts (`1`–`5` or `6`–`10`) |
| Results | `W`, `L`, empty |
| Booleans | `1` / `0` |

---

## 7. Sensitive data

These columns hold personal data or credentials:

- **Passwords**: Teams `password_14OcP`, Volunteers `password_1wFe`, and their mirrors
  `htpassword_32yn0`, `gtpassword_332W0` (Team Matches), `password_24XMi`,
  `gtpassword_25y4Z`, `vpassword_35fl2` (INDV Matches). The organisers send these
  passwords to team captains and volunteers by e-mail; they are used to unlock score and
  line-up entry.
- **Contact data**: every `Email` / `Phone` column, Team Members `fld__7G9n`.
- **Signatures**: `h5X7Al_15A0F`, `gSATEP_23irF`, `volunteer_37RY2`.

The row API returns **all columns the signed-in user may see**. For the owner account
that includes every secret above. Therefore:

- public pages must not use the owner's account; whatever account or proxy serves
  public data must see only non-secret columns (a TablDA column group / sharing rule
  without them);
- never render these columns, never log full rows to the console, never cache rows
  with them in `localStorage`.

---

## 8. Data notes and pitfalls

- **Template row.** Each table has one row with `row_hash = "cf_temp"` and empty
  values. TablDA's row query skips it; if one shows up, skip rows with no key
  (`matchno_1ovk`, `number_0`, `fld__0` empty).
- **Test rows** in Team Members would have `fld__4 = "TESTING"` (none at present).
- **Numbers in text columns.** Team codes, numbers within group (`teamh_51h2`) and
  courts are strings; team match and individual match numbers are integers. Compare
  with the right type.
- **Empty knockout results.** Before a game is played, Points are `null`, Results are
  `""` and PD is `0`.
- **Manually typed knockout codes can conflict.** In the current data two teams carry
  `QF_W3` (`浙江队` and `江湖一队`, the latter with QF result `L`). The bracket lookup then
  matches the first team found. Report such conflicts to the organisers; the portal
  should show the team name TablDA mirrors into the team match, not resolve codes itself.
- **Formula and mirror companions.** Rows contain extra keys `<key>_formula` and
  `<key>_mirror`; ignore them.

---

## 9. Recipes for the portal pages

Field keys below are the ones in §4. Filters use the `applied_filters` format of
`01_REST_API.md` §5.1 (`eq()` helper from its §8).

| Page | Reads | How |
|---|---|---|
| A — Overview | Teams, Team Matches | counts of teams/matches; matches with status `进行中` (in progress) |
| B — Group standings | Teams | filter `fld__3 = A` (or B); sort per §5.4 |
| C — Schedule | Team Matches | all rows, sort by `day_13yXB`, `timeslot_2OhE`, `matchno_1ovk`; show `startingtime_0GCt`, `court_3FCB`, team names, score `teamhwins_15Ysk : teamgwins_22ciM`, status |
| D — Team details | Teams, Team Members, Team Matches | team by `fld__0` (or `id`); members with `fld__0 = <team name>` and category Competing; matches where `teamhname_2m1G = name` **OR** `teamgname_4vu5 = name` (`applied_filter_conditions: "A OR B"`) |
| E — Match details | Team Matches, INDV Matches, Games | team match by `matchno_1ovk`; INDV Matches with `teammatch_2hHJ = No` sorted by `number_0`; Games with `teammatch_2hHJ = No`, grouped by `number_0`, sorted by `fld__5yLc` |
| F — Knockout bracket | Team Matches | filter `stage_2PW1 = Knockout`; place by `stagename_47nB` and `matchno_1ovk` (§5.4 table) |
| H — Line-up submission | INDV Matches, Team Members | write `hometeamplayer1_2`/`hometeamplayer2_3` (or the G pair) of the 5 IMs; choices = Competing members of that team, gender per event |
| I — Score entry | Games | write `pointsh_37Ywo`, `pointsg_38uwK`, `status_22onb`; TablDA recalculates everything upward |
| J — Volunteer portal | INDV Matches, Volunteers | IMs with `fld__355Pi = <volunteer name>` |

Example — Page E query bodies:

```json
POST /api/v1/tables/2101/get-rows
{ "page": 1, "rows_per_page": 50,
  "applied_filters": [ { "field": "teammatch_2hHJ", "f_type": "Integer", "applied_index": 1,
                         "values": [ { "val": 45, "checked": 1 } ] } ],
  "sort": [ { "field": "number_0", "direction": "asc" } ] }

POST /api/v1/tables/2112/get-rows
{ "page": 1, "rows_per_page": 50,
  "applied_filters": [ { "field": "teammatch_2hHJ", "f_type": "Integer", "applied_index": 1,
                         "values": [ { "val": 45, "checked": 1 } ] } ],
  "sort": [ { "field": "number_0", "direction": "asc" }, { "field": "fld__5yLc", "direction": "asc" } ] }
```

---

## 10. Sample rows (sanitised)

Secret and system columns removed; `_formula` / `_mirror` companions removed.

**Teams**

```json
{ "id": 4, "fld__0": "福建队", "fld__3": "A", "fld__4": 1, "fld__5": "A1",
  "fld__1": 1, "fld__5VGg": "AW1",
  "qfTBopY_56Sh": "W", "qf5XLvl_7rRv": "QF_W1", "fld__64qT": "W", "sfAhFqo_9U7s": "SF_W1",
  "fld__7iJg": "W", "fld__25uur": "",
  "matchwontotal_9Ba6": 6, "matchlosttotal_10HZi": 0, "matchtotal_10jlO": 6,
  "matchwdtotal_10AWI": 22, "matchpdtotal_12Lt0": 217, "fld__25TR0": 1 }
```

**Team Matches** (a group match and a knockout match)

```json
{ "id": 71, "matchno_1ovk": 1, "name_7WBo": "A4:东北队 vs A5:西北队",
  "stagename_47nB": "Group", "stage_2PW1": "RoundRobin", "status_17wdr": "已完成",
  "day_13yXB": 1, "session_42mf": "AM", "startingtime_0GCt": "8:00", "timeslot_2OhE": 1,
  "matchformat_4vsI": "一局15分(20)", "court_3FCB": "[\"1\",\"2\",\"3\",\"4\",\"5\"]",
  "teama_1z3O": "A4", "teamhname_2m1G": "东北队", "teamb_2yGR": "A5", "teamgname_4vu5": "西北队",
  "teamhwins_15Ysk": 3, "teamgwins_22ciM": 2, "teamhresult_17Dv7": "W", "teamgresult_25qn9": "L",
  "teamhwd_172XS": 1, "teamgwd_26BWG": -1, "teamhpd_18NhY": 14, "teamgpd_28C6n": -14 }

{ "id": 77, "matchno_1ovk": 45, "name_7WBo": "AW1:福建队 vs BW4:北京队",
  "stagename_47nB": "Quarter-Finals", "stage_2PW1": "Knockout", "status_17wdr": "已完成",
  "day_13yXB": 2, "matchformat_4vsI": "三局两胜11分(15)",
  "teama_1z3O": "AW1", "teamhname_2m1G": "福建队", "teamb_2yGR": "BW4", "teamgname_4vu5": "北京队",
  "teamhwins_15Ysk": 4, "teamgwins_22ciM": 1, "teamhresult_17Dv7": "W", "teamgresult_25qn9": "L" }
```

**INDV Matches**

```json
{ "id": 49, "number_0": 1, "teammatch_2hHJ": 1, "fld__5yLc": "男双1", "court_5gzM": "1",
  "matchname_4ri9": "A4:东北队 vs A5:西北队-男双1", "stagename_4oNz": "Group",
  "hometeam_1": "A4", "hometeamname_2": "东北队",
  "hometeamplayer1_2": "Player H1", "hometeamplayer2_3": "Player H2",
  "guestteam_4": "A5", "guestteamname_7": "西北队",
  "guestteamplayer1_5": "Player G1", "guestteamplayer2_6": "Player G2",
  "hgameswon_142sK": 1, "ggameswon_23gB4": 0,
  "hometeamresult_4": "W", "guestteamresult_10": "L", "apd_12QLH": 9, "bpd_18xWq": -9,
  "matchstatus_2344X": "已完成", "fld__355Pi": "Volunteer 1" }
```

**Games** (knockout: game 3 not needed)

```json
{ "id": 256, "number_0": 221, "fld__5yLc": 1, "teammatch_2hHJ": 45, "status_22onb": "已结束",
  "pointsh_37Ywo": 11, "pointsg_38uwK": 3, "resulth_11nK8": "W", "resultg_129RO": "L",
  "pdh_13wV1": 8, "pdg_14D8J": -8, "stagename_3BtU": "Quarter-Finals" }
{ "id": 364, "number_0": 221, "fld__5yLc": 3, "teammatch_2hHJ": 45, "status_22onb": "未开始",
  "pointsh_37Ywo": null, "pointsg_38uwK": null, "resulth_11nK8": "", "resultg_129RO": "",
  "pdh_13wV1": 0, "pdg_14D8J": 0 }
```

**Team Members**

```json
{ "id": 2, "fld__0": "江西队", "fld__1": "Player name", "fld__35kS": "男(Male)",
  "fld__3": 5, "fld__4vpD": "参加比赛(Competing)", "duprrating_6aJg": "NA", "fld__8cVw": 0 }
```
