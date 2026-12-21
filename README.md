# Sports Tournament Management System

**Project P23** · Java 17+

A menu-driven console application that runs a college sports league from start to finish: register teams and players, generate round-robin fixtures, record results, show a sorted points table, track top scorers, and create the knockout stage from the top four teams.

---

## Our team

| Name | Roll No. | GitHub | Main responsibility |
| :--- | :------- | :----- | :------------------ |
| I. Siva Haarish Prajwal (Team Lead) | 2500030610 | @haarishprajwal | -- |
| Rushil Reddy | 2500032401 | @username | -- |
| N. Sujith | 2500031904 | @username | -- |

---

## Features

### Mandatory
- [ ] Register teams and players
- [ ] Generate round-robin fixtures (every pair meets once)
- [ ] Record match results and award points (win 3, draw 1, loss 0)
- [ ] Points table sorted by points, then goal difference, then head-to-head
- [ ] Player statistics, including top scorers
- [ ] Semi-finals and a final created from the top four teams
- [ ] Data saved to and loaded from files
- [ ] Invalid input handled with a custom exception, never a crash

### Bonus
- [ ] Multiple sports through an abstract match type
- [ ] Fixtures with dates and venues
- [ ] Export the points table to a file
- [ ] GUI

_We tick each box once the feature is merged into `main`._

---

## Requirements

- **JDK 17 or later** (check with `java -version`)
- No external libraries. We use standard Java only.

---

## Project structure (expected, might change once the project starts)

```
.
├── README.md
├── docs/
│   ├── uml.png          # UML class diagram
│   ├── report.pdf       # Project report
│   └── slides.pdf       # Presentation slides
├── data/                # Saved teams, players and matches (created on first run)
└── src/
    └── tournament/
        ├── Main.java
        ├── model/        # Team, Player, Match (abstract), Fixture, Standing, ...
        ├── rules/        # Sport rules and points awarding
        ├── state/        # Tournament lifecycle states
        ├── fixture/      # Round-robin and knockout generators
        ├── comparator/   # Points, goal difference, head-to-head
        ├── validation/   # Chain of input validators
        ├── service/      # Facade, standings and statistics services
        ├── factory/      # Match creation
        ├── observer/     # Auto-save and console notifications
        ├── persistence/  # File-based repository
        ├── exception/    # Custom exceptions
        └── ui/           # Console menu and commands
```

---

## How to compile and run


### Windows (PowerShell)

```powershell
git clone https://github.com/haarishprajwal/aoop-p23-noname
cd aoop-p23-noname

mkdir out
javac -d out (Get-ChildItem -Recurse -Filter *.java src | ForEach-Object FullName)
java -cp out tournament.Main
```

Saved data is written to the `data/` folder and reloaded the next time you start the program.

---

## Using the program

The application opens a numbered console menu. A typical session follows the lifecycle of a tournament:

1. **Registration:** add teams and players.
2. **League:** generate fixtures, then record results match by match.
3. **Standings:** view the points table and player statistics at any time.
4. **Knockout:** once the league is complete, generate the semi-finals and final from the top four.

If you try something that doesn't fit the current stage (for example registering a team after the fixtures are generated), the program rejects it with a clear message instead of crashing.

> The menu numbers are illustrative. We will update them to match the final menu.

---

## Sample input

This is the scenario we use for our demo: four teams and six matches.

### Teams

```
Falcons
Titans
Panthers
Wolves
```

### Results (home – away)

| # | Match | Score |
| -: | :---- | :---: |
| 1 | Falcons – Titans | 2 – 1 |
| 2 | Panthers – Wolves | 0 – 0 |
| 3 | Falcons – Panthers | 1 – 1 |
| 4 | Titans – Wolves | 3 – 0 |
| 5 | Wolves – Falcons | 3 – 0 |
| 6 | Titans – Panthers | 2 – 1 |

### Expected points table

| Pos | Team | P | W | D | L | GF | GA | GD | Pts |
| --: | :--- | -: | -: | -: | -: | -: | -: | --: | --: |
| 1 | Titans | 3 | 2 | 0 | 1 | 6 | 3 | +3 | 6 |
| 2 | Wolves | 3 | 1 | 1 | 1 | 3 | 3 | 0 | 4 |
| 3 | Falcons | 3 | 1 | 1 | 1 | 3 | 5 | −2 | 4 |
| 4 | Panthers | 3 | 0 | 2 | 1 | 2 | 3 | −1 | 2 |

Wolves and Falcons are level on 4 points. Wolves rank higher on goal difference (0 vs −2), which demonstrates the tiebreaker.

### Knockout stage

Seeding is 1st v 4th and 2nd v 3rd:

- Semi-final 1: Titans v Panthers
- Semi-final 2: Wolves v Falcons
- Final: winners of the semi-finals

---

## Our design

We split the system into layers, with dependencies pointing downward only: **UI → Facade → Services → Domain model → Persistence**. The UI never touches files, and the model never prints.

Key decisions:

- **Standings are derived from the list of matches** rather than stored as counters, so there is a single source of truth and nothing can go stale.
- **Head-to-head** is computed from a mini-table of only the matches among the tied teams. A pairwise comparison can produce cycles when three or more teams are tied.
- **Collections** (`List`, `Map`, `Set`, `Queue`) hold all main data. We do not use fixed-size arrays.
- **Round-robin** uses the circle method, with a bye when the number of teams is odd.

### Design patterns

![Design patterns architecture](docs/tournament_23_patterns_architecture.png)

We use nine patterns, each chosen because it solves a real problem in the system. We left out the others on purpose rather than force them in.

| Component | Pattern | What it does for us | Status |
| :-------- | :------ | :------------------ | :----- |
| Console UI | Command | One class per menu option, no giant `switch` | _Planned_ |
| Console UI | Chain of Responsibility | Input passes through validators, failures throw our custom exception | _Planned_ |
| Entry point | Facade | `TournamentFacade` is the only class the UI talks to | _Planned_ |
| Services | State | Registration, league, knockout and completed stages control which actions are allowed | _Planned_ |
| Services | Strategy | Interchangeable tiebreakers and fixture generators | _Planned_ |
| Services | Observer | Recording a result triggers auto-save and console messages | _Planned_ |
| Match model | Template Method | Abstract `Match` fixes the steps, subclasses add sport details | _Planned_ |
| Match model | Factory Method | `MatchFactory` creates the right match type | _Planned_ |
| Match model | Builder | Builds `Team` and `Player` with optional details | _Planned_ |

Adapter is optional and will be used only if we build the export-to-file bonus. File storage also uses a `Repository` interface, which is a common design practice rather than one of the 23 GoF patterns.

_We will change a status to Implemented only for patterns that are actually in the code. `docs/report.pdf` explains the reasoning behind each choice._

The full class diagram is in [`docs/uml.png`](docs/uml.png).

---

## Assumptions

These are decisions the specification leaves open. We will update them if the team decides differently.

- Knockout seeding is 1st v 4th and 2nd v 3rd.
- A drawn knockout match is settled by a recorded penalty result.
- The final's result is recorded and a champion is declared.

---

## Licence

Academic coursework. Licensed under the MIT License.