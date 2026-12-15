# Tournament relationships

Diagram names are conceptual labels. Actual keys, relationship IDs, direction of stored references and API traversal require verification. The diagram models played matches. Scheduling placeholders and incomplete records remain TBD.

```mermaid
erDiagram
    Teams ||--o{ Team_Matches : "Home Team"
    Teams ||--o{ Team_Matches : "Guest Team"
    Team_Matches ||--|{ INDV_Matches : contains
    INDV_Matches ||--|{ Games : comprises
```

Each team match has one Home and one Guest team. For Page D, include matches in either role. For Page E, trace each of five individual matches to its own games. Group play uses one game per individual match and knockout play uses best of three.

| Link | Reference key | Target key | Relationship ID |
|---|---|---|---|
| Teams to Team Matches as Home | TBD | TBD | TBD |
| Teams to Team Matches as Guest | TBD | TBD | TBD |
| Team Matches to INDV Matches | TBD | TBD | TBD |
| INDV Matches to Games | TBD | TBD | TBD |
