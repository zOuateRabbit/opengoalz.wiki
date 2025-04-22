# How a Game is Simulated

In OpenGoalz, games are simulated by fetching player stats, calculating team weights, and simulating minute-by-minute gameplay. The simulation includes events such as:

- **Goals**: Determined by attack and defense weights.
- **Substitutions**: Players are substituted based on game context.
- **Fatigue**: Players lose energy as the game progresses.
- **Injuries**: Random events that can affect players.

Every minute, the higher the attack compared to the defense, the more likely a goal opportunity will be created.
Then if a goal opportunity is generated, the higher the midfield weight, the more likely the given team will have the opportunity.
When a goal opportunity is generated, the game randomly decides if it's a center or side attack.
Based on the difference between the two teams' weights (for the given side), the game determines if the goal opportunity is successful or not.

---

## 1. Overview of the Simulation Process

### Step 1: Fetch Player and Team Data

The simulation begins by fetching [player](Players) stats and calculating team weights. Player [stats](Stats) are stored in an array:

| **Stats Array** |
|------------------|
| Keeper           |
| Defense          |
| Passes           |
| Playmaking       |
| Winger           |
| Scoring          |
| Freekick         |
| Motivation       |
| Form             |
| Experience       |
| Stamina          |
| Energy           |

Using these stats, team weights are calculated for 7 key positions:

| **Team Weights** |                |                |
|------------------|----------------|----------------|
| Left Defense     | Central Defense| Right Defense  |
|                  | Midfield       |                |
| Left Attack      | Central Attack | Right Attack   |

This results in the following array:

| **Team Weights Array** |
|-------------------------|
| Left Defense            |
| Central Defense         |
| Right Defense           |
| Midfield                |
| Left Attack             |
| Central Attack          |
| Right Attack            |

The calculation is performed as follows:

```
{Team Weight} = [Coefficient Matrix for the position] * {Player Stats Array}
```

---

### Step 2: Simulate the Game

The game is simulated minute by minute. Each minute, the simulation checks for events like goal opportunities, substitutions, and fatigue effects.

---

## 2. Calculating Goal Opportunity Probability

The probability of a goal opportunity being generated each minute is based on the sum of attack and defense weights for both teams:

```
Probability of a goal opportunity each minute =
  0.05 * (1 + (sum of attack weights for both teams / sum of defense weights for both teams) / 100)
```

---

## 3. Determining Goal Opportunities

If a goal opportunity is generated, the simulation determines:

1. **Which Team Gets the Opportunity**:
   The probability is based on the midfield weights of both teams:

   ```
   Probability of a goal opportunity for the left team =
   LEAST(GREATEST((left midfield / right midfield) - 0.5, 0.2), 0.8)
   ```

2. **Type of Attack**:
   The simulation randomly decides if the attack is through the center or the sides.

3. **Success of the Opportunity**:
   The success is determined by comparing the weights of the attacking and defending teams for the specific side of the attack.

---

## 4. Assigning Players to Events

For each goal opportunity, the simulation randomly selects players for the following roles:

- **Scorer**: The player who scores the goal.
- **Passer**: The player who assists the goal.
- **Defender at Fault**: The defender responsible for the failed defense.

---

## 5. Technical Details

### SQL Functions Used in the Simulation

- **[simulate_game_main.sql](../../sql/functions/simulate_game/simulate_game_main.sql)**: Manages the overall simulation process, including fetching data and looping through game periods.
- **[simulate_game_minute.sql](../../sql/functions/simulate_game/simulate_game_minute.sql)**: Simulates each minute of the game, including goal opportunities and score updates.
- **[simulate_game_goal_opportunity.sql](../../sql/functions/simulate_game/simulate_game_goal_opportunity.sql)**: Handles the logic for determining whether a goal opportunity results in a goal.

These SQL functions work together to simulate the game, calculate probabilities, and update the game state in the database.
