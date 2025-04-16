# How a Game is Simulated

In OpenGoalz, games are simulated using various factors to create a realistic match experience. The simulation process is divided into several steps, each handled by specific PostgreSQL functions. Here's an overview:

## Overview of the Simulation Process

1. **Game Setup**: Retrieve game and team details, and perform initial checks.
2. **Player and Team Data**: Fetch player stats and calculate team weights.
3. **Game Periods**: Simulate each period of the game (e.g., halves, extra time).
4. **Minute-by-Minute Simulation**: Generate events like goals and substitutions.
5. **Game Results**: Calculate final scores and update player stats.

For technical details, see the SQL functions:

- [simulate_game_main.sql](../../sql/functions/simulate_game/simulate_game_main.sql)
- [simulate_game_minute.sql](../../sql/functions/simulate_game/simulate_game_minute.sql)
- [simulate_game_goal_opportunity.sql](../../sql/functions/simulate_game/simulate_game_goal_opportunity.sql)

---

## 1. Game Setup

- **Details Retrieval**:
  - Fetch participating clubs, players, and team compositions.
  - Validate team compositions to ensure both clubs can participate.
- **SQL Function**: `simulate_game_main.sql` handles this step.

---

## 2. Player and Team Data

- **Player Stats**:
  - Attributes like defense, passing, scoring, stamina, and energy are fetched.
  - Example stats array: `{keeper, defense, passes, playmaking, winger, scoring, freekick, motivation, form, experience, stamina, energy}`.
- **Team Weights**:
  - Calculated based on player positions, stats, and energy levels.
  - Represent team strengths in areas like defense, midfield, and attack.

### Matrix Calculations for Team Weights

1. **Player Stats Matrix**:
   - Each player has a stats array.
2. **Position-Based Weights**:
   - Positional multipliers determine stat contributions.
3. **Energy Coefficient**:
   - Scales player impact based on energy (`energy / 100.0`).
4. **Team Weights Calculation**:
   - Combine stats, positional weights, and energy coefficients.
5. **Example**:
   - A defender's contribution to "left defense" is calculated as:

     ```
     left_defense_weight = (defense_stat * position_weight) * energy_coefficient
     ```

- **SQL Function**: `simulate_game_main.sql` calculates and stores these weights.

---

## 3. Game Periods

- **Structure**:
  - **First Half**: 45 minutes + extra time.
  - **Second Half**: 45 minutes + extra time.
  - **Extra Time**: Two 15-minute halves (if applicable).
  - **Penalty Shootout**: If tied after extra time in cup matches.
- **Updates**:
  - Player energy and performance are updated.
  - Team weights are recalculated dynamically.
- **SQL Function**: `simulate_game_main.sql` orchestrates period simulations.

---

## 4. Minute-by-Minute Simulation

- **Event Generation**:
  - Simulate each minute using `simulate_game_minute.sql`.
  - Events include goal opportunities, substitutions, and injuries.
- **Goal Opportunities**:
  - Determined by `simulate_game_goal_opportunity.sql`.
  - Factors include player attributes, team weights, and random chance.
- **Dynamic Updates**:
  - Player stats (e.g., energy, experience) are updated during the simulation.

---

## 5. Game Results

- **Final Scores**:
  - Calculate scores, including penalties if applicable.
- **Player Stats**:
  - Update attributes like energy and experience based on performance.
- **Database Updates**:
  - Store results and notify clubs.
- **SQL Function**: `simulate_game_main.sql` finalizes results and updates the database.

---

## Technical Details

- **SQL Functions**:
  - [simulate_game_main.sql](../../sql/functions/simulate_game/simulate_game_main.sql): Manages the entire simulation process.
  - [simulate_game_minute.sql](../../sql/functions/simulate_game/simulate_game_minute.sql): Simulates each minute of the game.
  - [simulate_game_goal_opportunity.sql](../../sql/functions/simulate_game/simulate_game_goal_opportunity.sql): Handles goal-scoring opportunities.
