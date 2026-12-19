# Tournament relationships

Sources — [2026北卡华人匹克球友谊赛-Table Schema.xlsx](reference/2026%E5%8C%97%E5%8D%A1%E5%8D%8E%E4%BA%BA%E5%8C%B9%E5%85%8B%E7%90%83%E5%8F%8B%E8%B0%8A%E8%B5%9B-Table%20Schema.xlsx) (TablDA row numbers below), [2026北卡华人匹克球友谊赛-比赛规则.pdf](reference/2026%E5%8C%97%E5%8D%A1%E5%8D%8E%E4%BA%BA%E5%8C%B9%E5%85%8B%E7%90%83%E5%8F%8B%E8%B0%8A%E8%B5%9B-%E6%AF%94%E8%B5%9B%E8%A7%84%E5%88%99.pdf) §§IV–VIII and Prompt 0. See the [exact fields](DATA_SCHEMA.md). The diagram models competition structure for completed ordinary fixtures. Underscores represent spaces. No physical foreign key or TablDA link definition was supplied.

```mermaid
erDiagram
    Teams ||--o{ Team_Matches : "Home"
    Teams ||--o{ Team_Matches : "Guest"
    Team_Matches ||--|{ INDV_Matches : "five events"
    INDV_Matches ||--|{ Games : "one or best of three"
```

## Snapshot joins

[Schema §§3–4, 5.4, 9](tablda/02_DATA_SCHEMA.md) documents business values instead of foreign-key IDs. Verify against approved test records.

| Child | Parent and key | Constraint |
|---|---|---|
| Team Members fld__0 | Teams fld__0 | Team name text. Filter fld__4vpD to 参加比赛(Competing) for D/H |
| Team Matches teama_1z3O or teamb_2yGR (workbook 48, 59) | Teams fld__5 draw code, fld__5VGg rank code, qf5XLvl_7rRv or sfAhFqo_9U7s | For D query mirrored teamhname_2m1G OR teamgname_4vu5 by exact name |
| INDV Matches teammatch_2hHJ (72) | Team Matches matchno_1ovk (44) | Integer, five events ordered by unique number_0 |
| INDV Matches hometeam_1 and guestteam_4 | Teams fld__5 | Check unresolved knockout participants |
| INDV Matches hometeamplayer1_2, hometeamplayer2_3 and guestteamplayer1_5, guestteamplayer2_6 | Team Members fld__1 | Copied names scoped to side and team |
| INDV Matches fld__355Pi | Volunteers name_0biN | Name cannot authorize access |
| Games teammatch_2hHJ (108) and number_0 (111) | Team Matches matchno_1ovk and INDV Matches number_0 (78) | Filter both child tables by fixture number, group Games by event number and order by fld__5yLc |

On INDV Matches fld__5yLc means event category. On Games it means game number. Expect one group row or three knockout slots including unused games. Check both parents, missing matches, spelling changes and duplicate names or codes. Flag ambiguous records for review. Use returned mirrored participants without resolving advancement locally.
