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

- **Promotion**:
  - The **1st place teams** from the two lower leagues (e.g., Level 2.1 and Level 2.2) compete in a playoff (First Barrage) to determine who gets promoted to the upper league (e.g., Level 1).
  - The **loser** of the First Barrage plays a playoff against the **5th place team** from the upper league for another chance at promotion.

- **Relegation**:
  - The **6th place team** from the upper league (e.g., Level 1) is relegated to one of the two lower leagues (e.g., Level 2.1 or Level 2.2).
  - The specific lower league they are relegated to depends on the geographic or structural alignment of the leagues.

This cascading structure ensures that every league is part of a clear promotion and relegation pathway, maintaining a dynamic and competitive environment.

## Promotion and Relegation

At the end of each season, clubs are promoted or relegated based on their performance in the league. The rules differ for **Normal Leagues** (Levels 2 and below but not the last level), **Top-Level League** (Level 1), and **Last Level Leagues**.

```txt
                            League A
                               |
                              1.A1
                              2.A2
                              3.A3
                              4.A4 
                              5.A5 (Plays )
                              6.A6 (Relegated)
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

```mermaid
graph TD
  Level1[Level 1]
  Level2[Level 2]
  Level3[Level 3]
  Level1 -- "Relegation" --> Level2
  Level2 -- "Promotion" --> Level1
  Level2 -- "Relegation" --> Level3
  Level3 -- "Promotion" --> Level2
```


Barrage 1: First Barrage for Promotion

| Week 11-12        | Week 13-14           |
|-------------------|----------------------|
| Playoff: B1 vs C1 | Playoff: Loser vs A5 |

Barrage 2: Second Barrage for Promotion

| Week 11      | Week 12      | Week 13           | Week 14           |
|--------------|--------------|-------------------|-------------------|
| B2 vs C3     |              | Winner vs A4      |                   |
| B3 vs C2     |              |                   |                   |





### Normal Leagues (Levels 2 and Below but Not Last Level)

#### 1st Place: First Barrage for Promotion

- **Week 11 and 12**: The 1st place team competes in a playoff game (First Barrage) against:
  - The 1st place team of the opposite league (same level league connected to the same upper league).
- **Outcome**:
  - **Winner**: Promoted to the upper league.
  - **Loser**: Plays another playoff game against the 5th place team of the upper league in **Week 13 and 14**:
    - **Winner**: Plays in the upper league next season.
    - **Loser**: Remains in the lower league.

#### 2nd and 3rd Places: Second Barrage for Promotion

- Compete in the Second Barrage for a chance to move up to the upper league.

#### 4th, 5th, and 6th Places

- **4th Place**: Plays a barrage game against the winner of the Second Barrage.
- **5th Place**: Plays a barrage game against the loser of the First Barrage.
- **6th Place**: Relegated to the next lower league, replaced by the winner of the First Barrage.

### Top-Level League (Level 1)

#### 1st, 2nd, and 3rd Places: International Cups

- **1st Place**: Qualifies for the International Champions Cup, competing against champions from other continents.
- **2nd Place**: Qualifies for the 2nd International Cup, competing against other 2nd place teams from different continents.
- **3rd Place**: Qualifies for the 3rd International Cup, competing against other 3rd place teams from different continents.

### Last Level Leagues

These leagues do not have any lower leagues to be relegated to. Instead, they have a different structure for the last three places:

#### 4th, 5th, and 6th Places: Friendly Games

- These teams will play friendly games against themselves and other teams in the same level from the opposite league.

## International Cups

Top-performing clubs in Level 1 leagues qualify for international cups, where they compete against the best clubs from other continents:

- **International Champions Cup**: For league champions.
- **2nd International Cup**: For second-place teams.
- **3rd International Cup**: For third-place teams.

## Summary Table: Promotion and Relegation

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
