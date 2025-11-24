# CoinTrack - Personal Finance Manager

CoinTrack is a console-based personal finance tracker built with **Core Java only**. It lets a solo user capture incomes and expenses, enforce simple category budgets, and generate analytics without any external frameworks or databases. Data is stored in plain text files so the project remains lightweight yet still satisfies typical academic evaluation rubrics (multi-module design, layered architecture, analytics/reporting).

## Features
- **Transaction Module**: record incomes/expenses with descriptions; automatically prevents overspending the current balance.
- **Budget Manager**: set/update monthly limits per category and receive warnings when an expense breaches its limit.
- **Analytics Dashboard**: see current balance, top spending category, budget utilization stats, and a printable report of all transactions.
- **Flat-File Persistence**: transactions and budgets live under `data/`, making the app easy to reset or inspect manually.
- **Layered Architecture**: separate packages for `model`, `dao`, `service`, and `main` keep concerns isolated.

## Tech Stack
- Java 17+ (Core Java)
- No external frameworks; only standard library I/O and collections
- PlantUML (for diagrams, text definitions stored in `docs/diagrams`)

## Project Structure
```
src/
  model/Transaction.java
  dao/FileTransactionStore.java
  service/BudgetManager.java
  service/AnalyticsService.java
  service/BudgetSnapshot.java
  main/App.java
data/
  transactions.txt
  budgets.txt
docs/
  diagrams/*.puml
  report.md
statement.md
```

## Getting Started
1. Ensure JDK 17+ is on your PATH.
2. Clone/download this repository and open a terminal at the project root.
3. Compile:
   ```
   javac -d out src/model/*.java src/dao/*.java src/service/*.java src/main/App.java
   ```
4. Run:
   ```
   java -cp out main.App
   ```
5. On first launch the `data/` folder is created automatically.

## Testing / Validation
- Manual testing is performed directly in the CLI menu. Suggested scenarios:
  - Add an income, then an expense below the balance (should succeed).
  - Attempt to add an expense greater than the balance (should be rejected).
  - Configure a budget and exceed it (should warn and request confirmation).
  - View analytics/report to confirm calculations update.

## Documentation Assets
- `statement.md`: problem statement, scope, target users, feature list.
- `docs/diagrams/`: PlantUML for Use Case, Class, Sequence, Workflow, ER diagrams.
- `docs/report.md`: full project report outline adhering to submission template.

## Future Enhancements
- Export reports to CSV/PDF.
- Add authentication for multiple users.
- Introduce a simple Swing or web UI on top of the same services.

