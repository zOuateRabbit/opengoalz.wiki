# Leagues

Each continent has its own pyramidal structure of leagues where each league is connected to lower and upper leagues.
Each league consists of 6 clubs competing against each other over a season, with promotion and relegation based on their performance.

## Relationship Between Leagues

```sh
                               L1
                               |
                --------------------------------
                |                              |
               L2.1                           L2.2
                |                              |
        -----------------              -----------------
        |               |              |               |
       L3.1            L3.2           L3.3            L3.4
        |               |              |               |
    ---------      ---------      ---------      ---------
    |       |      |       |      |       |      |       | 
    |       |      |       |      |       |      |       |
  L4.1    L4.2   L4.3    L4.4    L4.5    L4.6   L4.7    L4.8
```

## Promotions and Relegations Between Connected Leagues

The promotion and relegation system is between the 3 clubs that finished last in the upper league and the top 3 clubs from the two connected lower leagues.

```txt
                            League A
                               |
                              1.A1
                              2.A2
                              3.A3
                              4.A4 (Playoff with Winner of Barrage2)
                              5.A5 (Playoff with Loser of Barrage1)
                              6.A6 (Relegated with Winner of Barrage1)
                               |
                --------------------------------
                |                              |
             League B                        League C
                |                              |
               1.B1 (Barrage1 vs C1)          1.C1 (Barrage1 vs B1)
               2.B2 (Barrage2 vs C3)          2.C2 (Barrage2 vs B3)
               3.B3 (Barrage2 vs C2)          3.C3 (Barrage2 vs B2)
               4.B4                           4.C4
               5.B5                           5.C5
               6.B6                           6.C6
```

### Barrage 1

Playoff between the top clubs of the lower leagues for promotion to the upper league.
Winner gets promoted, loser plays against the 5th place of the upper league.

| Week 11-12        | Week 13-14           |
|-------------------|----------------------|
| Playoff: B1 vs C1 | Playoff: Loser vs A5 |

### Barrage 2

Playoff between the 2nd and 3rd clubs of the lower leagues for promotion to the upper league.

| Week 11      | Week 12      | Week 13-14            |
|--------------|--------------|-----------------------|
| B2 vs C3     | Winners      | Playoff: Winner vs A4 |
| B3 vs C2     |              |                       |

### Top-Level League (Level 1)

#### 1st, 2nd, and 3rd Places: International Cups between Continents

- **1st Place**: International Champions Cup
- **2nd Place**: 2nd International Cup
- **3rd Place**: 3rd International Cup

### Last Level Leagues

These leagues do not have any lower leagues to be relegated to. Instead, they have a different structure for the last three places:

### Summary Table: Promotion and Relegation

| League Level      | Rank | Outcome                                                                 |
|-------------------|------|-------------------------------------------------------------------------|
| **Level 1**       | 1st  | Qualifies for International Champions Cup                               |
|                   | 2nd  | Qualifies for 2nd International Cup                                     |
|                   | 3rd  | Qualifies for 3rd International Cup                                     |
| **Normal Leagues**| 1st  | Plays First Barrage for promotion                                       |
|                   | 2nd  | Competes in Second Barrage                                              |
|                   | 3rd  | Competes in Second Barrage                                              |
|                   | 4th  | Plays barrage game against Second Barrage winner                        |
|                   | 5th  | Plays barrage game against First Barrage loser                          |
|                   | 6th  | Relegated to lower league                                               |
| **Last Level**    | 4th  | Plays friendly games against other teams in the same level              |
|                   | 5th  | Plays friendly games against other teams in the same level              |
|                   | 6th  | Plays friendly games against other teams in the same level              |
