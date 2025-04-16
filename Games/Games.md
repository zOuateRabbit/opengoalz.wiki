# How a Game is Simulated

In OpenGoalz, games are simulated using a detailed algorithm that considers various factors to create a realistic match experience. Here's a brief overview of the simulation process:

1. **Game Setup**:
   - The game retrieves details about the participating clubs, including their players, team compositions, and previous scores.
   - Initial checks are performed to ensure both clubs have valid team compositions.

2. **Player and Team Data**:
   - Player attributes such as skills, stamina, and energy are fetched and stored in matrices.
   - Team weights are calculated based on player positions and attributes.

3. **Game Periods**:
   - The game is divided into periods (e.g., first half, second half, extra time).
   - During each period, player energy and performance are updated, and team weights are recalculated.

4. **Event Simulation**:
   - Each minute of the game is simulated to generate events such as goals, substitutions, and penalties.
   - Player performance and team strategies influence the outcome of each event.

5. **Game Results**:
   - The final scores are calculated, including penalties if applicable.
   - Player stats such as energy and experience are updated based on their performance.

For more technical details, see the [simulate_game_main.sql](../../sql/functions/simulate_game/simulate_game_main.sql) file.
