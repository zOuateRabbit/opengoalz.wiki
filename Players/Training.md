# Training

## Overview

Player stats are updated weekly based on several factors, including age, staff weight, and training coefficients. These updates reflect the player's development and align with the club manager's strategy.

---

## Main Stats

The main football [stats](Stats) are:

- **Keeper**: Goalkeeping ability (for defense).
- **Defense**: Defensive skills (for defense).
- **Passes**: Passing accuracy (for goal opportunities and attacks).
- **Playmaking**: Ability to generate goal opportunities.
- **Winger**: Skills on the wing for side attacks.
- **Scoring**: Goal-scoring ability (for attacks).
- **Freekick**: Free kick accuracy.

---

## Factors Affecting Training

### 1. **Age**

- Younger players improve faster.
- Older players improve slower and eventually start to decline.

### 2. **Staff Weight**

- Represents the quality of the club's staff and facilities.
- Determined by the club's weekly investment.
- Higher staff weight improves training efficiency and reduces randomness.

### 3. **Training Coefficients**

- Each stat has a coefficient set by the club manager to prioritize training focus.
- Example coefficients for a goalkeeper:

```json
{
  "Keeper": 1.0,
  "Defense": 0.5,
  "Passes": 0.5,
  "Playmaking": 0,
  "Winger": 0,
  "Scoring": 0,
  "Freekick": 1
}
```

---

## How Training Works

1. **Training Points Distribution**
   - Players have a certain number of training points available each week.
   - Points are distributed across stats based on the training coefficients.
   - Adjustments are made based on staff weight and randomness.

2. **Randomness**
   - Adds variability to simulate real-world unpredictability.
   - Higher staff weight reduces the impact of randomness.

3. **Stat Updates**
   - Training points are applied to stats proportionally.
   - Improvements are capped to prevent stats from exceeding 100.

---

## Example

If a player has 10 training points and the coefficients above, the points will be distributed as follows:

- **Keeper**: 1.0 (highest priority) receives the most points.
- **Defense** and **Passes**: 0.5 each receive fewer points.
- **Playmaking**, **Winger**, and **Scoring**: 0 (no focus) receive no points.
- **Freekick**: 1 (high priority) receives significant points.

This ensures that players improve in alignment with the manager's strategy while maintaining some unpredictability.
