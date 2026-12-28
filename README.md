# Sports Tournament Management System

---

## 1. Project details
 
| | |
| :-- | :-- |
| **Project title** | Sports Tournament Management System |
| **Project number** | P23 |
| **Course** | Advanced Object-Oriented Programming (AOOP) |
| **Language** | Java 17 or later, standard Java only |
| **Type** | Menu-driven console application |

---

## 2. Pain point the project solves

A college sports committee that runs a league by hand, on paper or in spreadsheets, runs into the same problems again and again:

- Fixtures are built manually, so a pair of teams can be missed or scheduled twice.
- Points are added up by hand after every match, so one slip changes the whole table
- Ties are settled inconsistently, because rules like goal difference and head-to-head are easy to apply wrongly.
- Player records such as top scorers are scattered or never kept.
- Choosing the top four for the knockout rounds depends on a table nobody can fully trust.
- Everything is lost or has to be re-typed if a file is damaged or a person is unavailable.

Our system replaces this with one program that generates fixtures correctly, calculates the table the same way every time, keeps the data saved, and creates the knockout stage automatically.

---

## 3. Project Description

The Sports Tournament Management System is a console-based application developed using Java 17 and Object-Oriented Programming principles.

It allows tournament organizers to:

- Register teams and their players.
- Automatically generate round-robin fixtures where every team plays against every other team once.
- Record match results and automatically calculate points.
- Generate a dynamically sorted points table.
- Track player performance and identify top scorers.
- Select the top four teams for the knockout stage
- Generate semi-final fixtures and the final.
- Declare the tournament champion.
- Save tournament information to files and reload it when the application restarts.
-  Validate match schedules to prevent a team from being assigned to two matches on the same matchday.
- Export tournament standings, match results, and player statistics into CSV files for easy sharing and reporting.

The system follows a structured tournament lifecycle, preventing invalid operations at different stages of the competition.

---

## 4. Members and their details

| Name | Roll No. | GitHub | Role |
| :--- | :------- | :----- | :--- |
| I. Siva Haarish Prajwal | 2500030610 | @haarishprajwal | Team Lead, Core Logic |
| Rushil Reddy | 2500032401 | @rushilreddy1805-prog | Data & Lifecycle |
| N. Sujith | 2500031904 | @sujithnemala24-tech | UI & Stats |

---

## 5. Responsibilities of each member

### I. Siva Haarish Prajwal (Team Lead): Core Logic

- **Code:** `Match`, `FootballMatch` and other match types, `Fixture`, `Standing`, `MatchFactory`, sport rules, round-robin and knockout generators, comparators (points, goal difference, head-to-head), `StandingsService`.
- **Patterns:** Template Method, Factory Method, Strategy.
- **Lead duties:** manage the repository, issues and branches; review and merge pull requests; draw the UML diagram and keep it matching the code; compile the report and slides; push the `v1.0` tag.

### Rushil Reddy: Data & Lifecycle

- **Code:** `Team` and `Player`, the tournament state classes, observers (auto-save and console messages), file persistence, custom exceptions.
- **Patterns:** Builder, State, Observer.

### N. Sujith: UI & Stats

- **Code:** console menu and menu commands, input reader, input validators, `TournamentFacade`, `Main`, `StatsService` (top scorers), and the export bonus.
- **Patterns:** Command, Chain of Responsibility, Facade.

---

## 6. Deliverables

| Item | Location |
| :--- | :------- |
| Source code | `src/`, merged into `main` and tagged `v1.0` |
| README | `README.md` (this file) |
| UML class diagram | `docs/uml.png` |
| Project report (10–20 pages) | `docs/report.pdf` |
| Presentation slides (8–12 slides) | `docs/slides.pdf` |

---

## 7. Technology used

### Frontend

There is no web or desktop frontend. The user interface is a menu-driven console (CLI) written in plain Java, with a numbered menu and typed input. A GUI is listed as a bonus and is not part of the main plan.

### Design patterns

We use nine patterns, each chosen because it solves a real problem. We left the others out on purpose rather than force them in.

| Component | Pattern | What it does for us | Status |
| :-------- | :------ | :------------------ | :----- |
| Console UI | Command | One class per menu option, no giant `switch` | Planned |
| Console UI | Chain of Responsibility | Input passes through validators, failures throw our custom exception | Planned |
| Entry point | Facade | `TournamentFacade` is the only class the UI talks to | Planned |
| Services | State | Registration, league, knockout and completed stages control which actions are allowed | Planned |
| Services | Strategy | Interchangeable tiebreakers and fixture generators | Planned |
| Services | Observer | Recording a result triggers auto-save and console messages | Planned |
| Match model | Template Method | Abstract `Match` fixes the steps, subclasses add sport details | Planned |
| Match model | Factory Method | `MatchFactory` creates the right match type | Planned |
| Match model | Builder | Builds `Team` and `Player` with optional details | Planned |

### SOLID principles

| Principle | How we apply it |
| :-------- | :-------------- |
| **Single Responsibility** | Each class does one job. The UI only handles input and output, services calculate, and the repository only reads and writes files. |
| **Open/Closed** | New sports, tiebreakers or fixture algorithms are added by writing a new class (through Strategy and Factory Method), not by editing existing code. |
| **Liskov Substitution** | Any `Match` subclass can be used wherever `Match` is expected, without breaking the program. |
| **Interface Segregation** | We use small, focused interfaces, such as one for result listeners and one for the repository, rather than one large interface. |
| **Dependency Inversion** | Services depend on interfaces such as `Repository`, not on concrete file classes, so storage can change without touching the logic. |

### Database

We do not use a database. Data is kept in memory in Collections and saved to plain text files in the `data/` folder, then loaded again on the next start.

---

## 8. Architecture of the project

![Design patterns architecture](project_architecture/tournament_23_patterns_architecture.png)

We split the system into layers, with dependencies pointing downward only:

**Console UI → Facade → Services → Match model → File storage**

The UI never touches files, and the model never prints.

### Project structure

```
.
├── README.md
├── docs/
│   ├── uml.png
│   ├── report.pdf
│   └── slides.pdf
├── data/                # saved teams, players and matches (created on first run)
└── src/
    └── tournament/
        ├── Main.java
        ├── model/        # Team, Player, Match (abstract), Fixture, Standing
        ├── rules/        # sport rules and points awarding
        ├── state/        # tournament lifecycle states
        ├── fixture/      # round-robin and knockout generators
        ├── comparator/   # points, goal difference, head-to-head
        ├── validation/   # chain of input validators
        ├── service/      # facade, standings and statistics
        ├── factory/      # match creation
        ├── observer/     # auto-save and console notifications
        ├── persistence/  # file-based repository
        ├── exception/    # custom exceptions
        └── ui/           # console menu and commands
```

---

## Licence

Academic coursework. Licensed under the MIT License.