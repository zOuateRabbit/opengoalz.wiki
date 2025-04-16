# Game Mechanics Overview

OpenGoalz is an open-source football management game where you take on the role of a club manager. Your goal is to make strategic decisions to lead your club to success, competing against other managers in a dynamic and realistic football environment.

## Season Structure

Each season consists of **14 weeks** with one [game](../Games/Games) per weak, divided into:

- **10 weeks**: League matches where clubs compete for points.
- **4 weeks**: Interseason games, including cup matches, barrages, or friendlies.

## League System

Each [club](../Clubs/Clubs) is part of a [league](Leagues) with 5 other teams. During the league phase:

- Each club plays against every other club twice (home and away).
- Points are awarded as follows:
  - **Victory**: 3 points
  - **Draw**: 1 point
  - **Loss**: 0 points
  - **Forfeit**: 0 points (equivalent to a 3-0 loss)

At the end of the season, clubs may play international cup games, be promoted or relegated based on their rank in the league and the level of the league.

## Club Management

The [club](../Clubs/Clubs) is managed by a human manager or controlled by bots if no manager is assigned. Managers are responsible for making strategic decisions about:

- **Game Tactics**: Formations, strategies, and in-game decisions.
- **[Finances](../Clubs/Finances)**: Managing budgets, expenses, and revenues.
- **[Staff](../Clubs/Staff)**: Hiring and managing coaches, scouts, and other staff members.
- **[Players](../Players/Players)**: Training, scouting, and transfers.
- **[Transfers](../Transfers/Transfers)**: Acquiring and selling players.
- **[Poaching](../Transfers/Poaching)**: Influencing players from other clubs to join your team.

## Geographic Structure

Each [club](../Clubs/Clubs) belongs to a country, and each country is part of one of six continents:

- **Africa**
- **Europe**
- **Asia**
- **Oceania**
- **North America**
- **South America**

Each continent has a hierarchical [league](Leagues) structure, with the number of leagues and levels depending on the number of active clubs.

## Multiverses and Game Speed

OpenGoalz supports multiple multiverses, each with a specific game speed to suit your preferred pace of play:

- **1x**: 1 game per week (default).
- **2x**: 2 games per week.
- **7x**: 1 game per day.
- **14x**: 2 games per day.

## Key Highlights

- **Dynamic Gameplay**: Weekly matches simulate realistic football scenarios.
- **Strategic Depth**: Managers must balance tactics, finances, and player development.
- **Global Competition**: Compete against managers worldwide in a structured league system.
