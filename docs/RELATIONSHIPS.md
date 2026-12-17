# Tournament relationships

Sources — [2026北卡华人匹克球友谊赛-Table Schema.xlsx](reference/2026%E5%8C%97%E5%8D%A1%E5%8D%8E%E4%BA%BA%E5%8C%B9%E5%85%8B%E7%90%83%E5%8F%8B%E8%B0%8A%E8%B5%9B-Table%20Schema.xlsx) (TablDA row numbers below), [2026北卡华人匹克球友谊赛-比赛规则.pdf](reference/2026%E5%8C%97%E5%8D%A1%E5%8D%8E%E4%BA%BA%E5%8C%B9%E5%85%8B%E7%90%83%E5%8F%8B%E8%B0%8A%E8%B5%9B-%E6%AF%94%E8%B5%9B%E8%A7%84%E5%88%99.pdf) §§IV–VIII and Prompt 0. See the [exact fields](DATA_SCHEMA.md). The diagram models competition structure for completed ordinary fixtures. Underscores represent spaces. No physical foreign key or TablDA link definition was supplied.

```mermaid
erDiagram
    Teams ||--o{ Team_Matches : "Home"
    Teams ||--o{ Team_Matches : "Guest"
    Team_Matches ||--|{ INDV_Matches : "five events"
    INDV_Matches ||--|{ Games : "one or best of three"
```

| Relationship | Explicit evidence | Inferred mapping to verify |
|---|---|---|
| Teams → Team Matches as Home | Prompt 0 and H statistics rows 7, 10, 52–56 | Row 48 `Team H,ID` → Teams key TBD. Rows 40, 47, 49 resemble group, number and name |
| Teams → Team Matches as Guest | Prompt 0 and G statistics rows 8, 11, 63–67 | Row 59 `Team G,ID` → Teams key TBD. Compare rows 57, 58, 60 |
| Team Matches → INDV Matches | Five events per fixture (§VI), rows 52–55 and 63–66 describe their aggregation | Row 72 `Team Match,No` → row 44 `Team Match,No`. Confirm scope against row 45 `Team Match,组内 No` |
| INDV Matches → Games | Rows 111–113 explicitly identify a game's individual match and game number | `INDV Match,No` (111) → `INDV Match No` (78). Punctuation differs. Confirm whether team match context is also needed |
| Team Matches → Games | Row 108 explicitly identifies the owning team match | `Team Match,No` (108) → row 44. Direct link versus lookup TBD |

Rows 73–77, 82–83, 91, 109–112 suggest repeated context. Lookup, formula and copied-value behavior are TBD. Row 114 calls Games.Name unique, without specifying an API key. Do not join by display names or assume 总体编号 equals an ID. Group draw numbers and final seeds have different meanings.

For each edge obtain source and target field IDs, relationship ID if applicable, direction, key types, cardinality, null handling, reference payload and query syntax. Confirm future slots, byes, forfeits and unused third games. Test D in both roles and E with repeated event/game numbers across parents before relying on any join.
