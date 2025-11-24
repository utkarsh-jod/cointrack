# CoinTrack Project Report

> This document follows the official VITyarthi template. Export it to PDF (or copy into Word/LaTeX) after inserting screenshots and diagram images generated from the provided PlantUML sources in `docs/diagrams/`.

## 1. Cover Page
- **Title:** CoinTrack – Personal Finance Manager  
- **Developed By:** *Student Name, Register Number*  
- **Course / Faculty:** *Course Code & Faculty*  
- **Submission Date:** *DD Mon YYYY*
- Optional: version number or GitHub URL.

## 2. Introduction
CoinTrack is a lightweight console application that helps individuals monitor day-to-day finances without installing heavy accounting software. The project demonstrates Core Java mastery by combining file I/O, object modeling, algorithmic data aggregation, and modular design. It aligns with flipped-class objectives by letting the student ideate a real problem, craft a layered solution, and document every architectural decision. This section should outline how the application fits into the syllabus themes (e.g., collections, exception handling, separation of concerns).

## 3. Problem Statement
Many students or early professionals track money informally through scattered notes or mental math, which leads to overspending and zero visibility into category-wise usage. CoinTrack addresses this by offering a structured workflow for recording transactions, enforcing budgets, and generating analytical summaries—all while remaining offline and easy to run on any machine with JDK. Mention constraints such as no internet dependency and the desire for explainable analytics suitable for academic evaluation.

## 4. Functional Requirements
1. **Transaction Module (Input):**  
   - Add income entries with amount, category, and description.  
   - Add expenses with built-in validation to avoid negative balance.  
   - Store each entry persistently for future analytics.
2. **Budget Manager (Processing):**  
   - Capture per-category monthly limits.  
   - Warn or block expenses that exceed either the category limit or total balance.  
   - Load/update limits dynamically from `budgets.txt`.
3. **Analytics & Reporting (Output):**  
   - Compute current balance using aggregation logic (sum of income minus expenses).  
   - Identify the top spending category by sorting aggregated totals.  
   - Generate a printable multiline report enumerating transactions with timestamps.  
Document the menu workflow so evaluators understand the user journey from option selection to output.

## 5. Non-functional Requirements
| Requirement | Description | Implementation |
|-------------|-------------|----------------|
| Usability | Simple numbered menu, contextual prompts, confirmations for risky operations | `main.App` guides the user through each step, validating numeric inputs |
| Reliability | Data should survive restarts and resist partial writes | Text files created upfront; writes use append or truncate semantics to avoid corruption |
| Maintainability | Code should be easy to extend with new modules | Packages (`model`, `dao`, `service`, `main`) isolate responsibilities |
| Error Handling | System must gracefully handle invalid categories, malformed data, or I/O failures | Extensive try/catch blocks with friendly messages; validation of budgets and balance |
| Performance (optional) | Even with hundreds of records, analytics should finish instantly | In-memory processing of the small dataset; efficient aggregation using streams |
| Portability (optional) | Run on Windows/Linux/macOS without extra dependencies | Pure JDK solution; flat files under project folder |

## 6. System Architecture
Describe the three-tier structure:
- **Presentation Layer:** Console UI (`main.App`) responsible for command routing, input validation, and user messaging.  
- **Service Layer:** `BudgetManager` stores/retrieves category limits; `AnalyticsService` orchestrates cross-cutting calculations; `BudgetSnapshot` acts as a DTO.  
- **Data Layer:** `FileTransactionStore` serializes `Transaction` objects into pipe-delimited lines within `data/transactions.txt`, while budgets use `data/budgets.txt`.  
Embed or reference `docs/diagrams/system-architecture.puml` to visualize the flow from user to storage.

## 7. Design Diagrams
Include high-resolution exports (PNG/SVG) or reference the `.puml` sources:
- **Use Case Diagram:** Highlights actor interactions for adding transactions, managing budgets, and viewing analytics.  
- **Workflow Diagram:** Shows the looped menu and branching paths for each feature.  
- **Sequence Diagram (Add Expense):** Details the call order between UI, services, and DAO while validating budgets.  
- **Class Diagram:** Documents all classes, key attributes, and relationships to prove the “5+ modules” requirement.  
- **ER Diagram:** Represents `transactions.txt` and `budgets.txt` as entities with relationships, satisfying storage design expectations.

## 8. Design Decisions & Rationale
- **Flat-file persistence** keeps deployment trivial, ensuring the evaluator can run the project without MySQL or drivers.  
- **DAO-Service separation** lets the same business logic work with another storage layer (e.g., database) without rewriting UI code.  
- **UUID-based identifiers** guarantee uniqueness even if different machines append to the file.  
- **PlantUML diagrams** were chosen because the sources are version-controlled and reproducible, unlike static images that get outdated.  
- **Validation-first strategy** ensures errors are detected before writing to disk, improving reliability.

## 9. Implementation Details
### Package Overview
- `model.Transaction`: encapsulates transaction data, record serialization/deserialization, and type helpers.  
- `dao.FileTransactionStore`: handles CRUD-like operations (add, list, aggregate) using Java NIO APIs.  
- `service.BudgetManager`: loads/saves budget limits, ensuring the text file always exists.  
- `service.AnalyticsService` & `service.BudgetSnapshot`: provide analytical views and DTOs for the UI.  
- `main.App`: CLI entry point containing the menu loop, input sanitation, and navigation between modules.

### Algorithms & Data Structures
- Aggregations leverage Java Streams to sum income vs. expenses and compute per-category totals.  
- Budgets are stored in `Map<String, Double>` for quick lookups, and snapshots expose derived metrics (remaining allocation).  
- Validation uses guard clauses to stop invalid operations early.

### Data Serialization
- Transactions are stored as `id|date|type|category|amount|description`. Special characters like `|` in descriptions are sanitized.  
- Budgets use `category|limit`, making them easy to parse and edit manually if necessary.

### Error Handling
- All I/O operations occur inside try-with-resources blocks to automatically close streams.  
- User input is re-prompted until it matches expected numeric formats.  
- When budgets are exceeded, the system warns and asks for confirmation to continue, documenting the decision for audit purposes.

## 10. Screenshots / Results
This section summarizes the observed CLI output during a representative run:

- **Figure 10.1 – Main Menu Preview:** console shows the numbered options (Add Income, Add Expense, Set Budget, View Analytics, View Report, Exit) confirming the clear input pathway.  
- **Figure 10.2 – Expense Validation Prompt:** when attempting to spend more than the current balance, the CLI responds with “Cannot spend more than current balance (₹X.XX)”, demonstrating the guard clause.  
- **Figure 10.3 – Analytics Summary:** the analytics option prints the formatted balance, top spending category, and a tabular view of each configured budget with limit/spent/remaining fields.  
- **Figure 10.4 – Report Output:** selecting the report option lists every transaction in the format `2025-11-24 | EXPENSE | Food | 250.00 | Dinner`, preceded by the aggregate balance line.

All figures are available under `docs/images/` for inclusion in the final PDF.

## 11. Testing Approach
- **Scenario Testing:**  
  - Add income followed by multiple expenses and confirm balance math.  
  - Attempt overspending to verify the hard stop.  
  - Set a tight budget and try exceeding it to trigger the warning/confirmation path.  
  - Run analytics/report after each change to ensure data reflects latest operations.  
- **Data Reset Strategy:** delete or archive files inside `data/` between runs to start fresh.  
- **Future Automation:** mention potential for JUnit tests around `FileTransactionStore` and `BudgetManager` by using temporary directories.

## 12. Challenges Faced
- Designing file-based serialization that remains human-readable yet resilient to malformed entries.  
- Ensuring CLI usability while keeping the code purely Core Java (no Spring/Swing).  
- Mapping rubric expectations (multi-module, analytics, diagrams, documentation) to a minimalist codebase without over-complicating it.  
- Time spent iterating on PlantUML diagrams to accurately reflect the evolving architecture.

## 13. Learnings & Key Takeaways
- Reinforced knowledge of Java NIO, immutable value objects, and service-layer abstractions.  
- Gained experience documenting systems comprehensively (statements, README, report, diagrams).  
- Understood the trade-offs between using a database vs. flat files and how to abstract data access for future upgrades.  
- Practiced applying validation logic and analytics calculations similar to “business rules” found in larger enterprise systems.

## 14. Future Enhancements
- Migrate storage to a relational database with JDBC for multi-user concurrency.  
- Add authentication and user profiles to extend beyond single-user mode.  
- Provide CSV/PDF export utilities and scheduled email summaries.  
- Build a Swing/JavaFX or lightweight web front-end while reusing the same services.  
- Incorporate trend charts (monthly spend) and predictive budgeting tips.

## 15. References
1. Oracle Java SE Documentation – java.nio.file, java.time, java.util.stream.  
2. PlantUML Reference Guide – https://plantuml.com/ for diagram syntax.  
3. Course lecture slides on DAO patterns, modularization, and error handling.  
4. Any additional textbooks/articles on budgeting systems or software design (cite as needed).  
5. GitHub repository commits (self-reference) showing evolution of the project.

