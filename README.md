# MoneyManager - Personal Expense Tracking Application

MoneyManager is a terminal-based financial management tool built entirely with **standard Java libraries** (zero third-party dependencies). Tailored for single-user scenarios, this application facilitates comprehensive monitoring of earnings and expenditures, enforces per-category budget constraints, and delivers actionable financial summaries. By employing simple text file persistence, the solution remains lightweight yet fulfills educational project criteria including component-based structure, multi-tier architecture, and analytical computation features.

## Core Capabilities
- **Transaction Recording Module**: capture earnings and spending entries with descriptive annotations; integrated protection mechanisms block transactions that would result in negative balances.
- **Budget Enforcement System**: establish and adjust monthly allocation boundaries per spending category, triggering notifications when limits are near or exceeded.
- **Reporting & Analysis Engine**: computes available funds, highlights categories with maximum spending, presents budget usage statistics, and generates comprehensive activity reports.
- **File-Based Persistence**: transaction history and budget settings are maintained within the `data/` folder, enabling easy manual review and data manipulation.
- **Package-Based Architecture**: source code is organized into separate packages (`model`, `dao`, `service`, `main`) maintaining distinct functional boundaries.

## Technical Stack
- Java SE 17+ (Standard Edition only)
- Utilizes only native JDK components (file operations, collection classes)
- PlantUML for diagram generation (diagram definitions stored in `docs/diagrams`)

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

## Setup & Running Instructions
1. Confirm that Java 17 or a later version is properly installed and available in your system PATH.
2. Obtain the project files (clone repository or download ZIP) and open a terminal window in the root folder.
3. Build the project by compiling source code:
   ```
   javac -d out src/model/*.java src/dao/*.java src/service/*.java src/main/App.java
   ```
4. Execute the program:
   ```
   java -cp out main.App
   ```
5. The application creates the `data/` folder automatically when first launched.

## Verification & Testing
- System validation is performed via direct command-line interaction. Suggested validation scenarios:
  - Enter an income transaction, followed by an expense within available balance (expected outcome: transaction accepted).
  - Attempt to record an expense exceeding current funds (expected outcome: transaction rejected with error message).
  - Configure a spending limit for a category and try to exceed it (expected outcome: warning displayed requiring user acknowledgment).
  - View financial summaries and reports to confirm calculations are accurate and reflect recent changes.

## Supporting Documentation
- `statement.md`: includes problem description, project scope, target audience definition, and feature summary.
- `docs/diagrams/`: stores PlantUML diagram source code covering Use Case, Class, Sequence, Workflow, and ER diagram representations.
- `docs/report.md`: detailed technical report formatted according to academic submission guidelines.

## Roadmap & Enhancements
- Add functionality to export data in common formats (CSV documents, PDF files).
- Enable collaborative usage through user authentication and account management.
- Build visual interfaces using desktop frameworks (Swing/JavaFX) or create web applications that consume the existing backend services.

