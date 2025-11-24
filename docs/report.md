# MoneyManager Project Report

> This document follows the official VITyarthi template. Export it to PDF (or copy into Word/LaTeX) after inserting screenshots and diagram images generated from the provided PlantUML sources in `docs/diagrams/`.

## 1. Cover Page
- **Title:** MoneyManager – Personal Expense Tracking Application  

- **Developed By:** UTKARSH GUPTA , 24BSA10214 
 
- **Course: Programming in Java CSE2006

- **Faculty: Dr. Manorma Chouhan

- **Submission Date: 25/11/25


## 2. Introduction

MoneyManager is a desktop terminal application created to help individuals organize and monitor their personal monetary transactions without needing sophisticated software packages. This endeavor demonstrates competency in core Java development by combining file system operations, object-oriented design patterns, algorithmic computations for data analysis, and organized code structure. The project aligns with the course's active learning methodology, empowering students to discover real-world problems, construct multi-layered solutions, and thoroughly record architectural decisions. Subsequent chapters will illustrate how the application integrates essential curriculum concepts such as collection frameworks, exception handling mechanisms, and layered system design.



## 3. Problem Statement

Many people, especially those in academic settings or beginning their careers, rely on ad-hoc approaches like paper notes or memory-based tracking to handle their money. Such methods commonly lead to excessive spending and minimal understanding of how funds are distributed across various expense types. MoneyManager addresses these issues by delivering a systematic approach to recording monetary events, applying budget restrictions, and generating comprehensive analysis documents—all operating in offline mode and runnable on computers with Java installed. Primary design constraints involve functioning without network access and providing clear, verifiable analytical results suitable for educational evaluation.


## 4. Functional Requirements


1. **Transaction Input Module (Data Entry Layer):**  
   - Enter income events with associated amounts, category labels, and descriptive comments.  
   - Register expense events with embedded validation to stop operations that would create negative account states.  
   - Preserve all transaction records in permanent storage to enable later analytical processing.
2. **Budget Management Component (Business Logic Layer):**  
   - Receive and persist monthly allocation maximums for individual categories.  
   - Generate alerts or deny operations that conflict with per-category restrictions or total available balance.  
   - Load and update spending limit data on-demand from the `budgets.txt` file.
3. **Analytics & Report Generation Module (Output Layer):**  
   - Derive current account status using summation methods (aggregating all income and subtracting all expenses).  
   - Find the category with maximum spending by sorting and comparing aggregated category values.  
   - Create a structured text document that enumerates every stored transaction along with timestamp details.  
Documentation of the menu-driven interaction sequence is essential to help evaluators trace the full user journey from menu selection to result presentation.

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


The application implements a three-tier architectural model:

- **Presentation Tier:** The console interface (`main.App`) handles menu navigation, validates user inputs, and manages all user-facing communications.  
- **Application Tier:** `BudgetManager` manages persistence and retrieval of category budget constraints; `AnalyticsService` orchestrates cross-module calculation workflows; `BudgetSnapshot` functions as a lightweight data container.  
- **Data Access Tier:** `FileTransactionStore` transforms `Transaction` objects into delimited text records, saving them to `data/transactions.txt`, while budget data resides in `data/budgets.txt`.  
Reference the `docs/diagrams/system-architecture.puml` diagram to visualize end-to-end information flow from user commands to persistent storage.

## 7. Design Diagrams

Include high-resolution exports (PNG/SVG) or reference the `.puml` sources:
- **Use Case Diagram:** Highlights actor interactions for adding transactions, managing budgets, and viewing analytics.  
- **Workflow Diagram:** Shows the looped menu and branching paths for each feature.  
- **Sequence Diagram (Add Expense):** Details the call order between UI, services, and DAO while validating budgets.  
- **Class Diagram:** Documents all classes, key attributes, and relationships to prove the “5+ modules” requirement.  
- **ER Diagram:** Represents `transactions.txt` and `budgets.txt` as entities with relationships, satisfying storage design expectations.

## 8. Design Decisions & Rationale

- **File-based persistence strategy** reduces deployment complexity, permitting evaluators to run the system without requiring database software or connection drivers.  
- **Decoupling of persistence and application logic** allows the business tier to operate with different storage backends (e.g., SQL databases) without changes to presentation code.  
- **UUID-based identification scheme** maintains transaction uniqueness when files are edited on multiple machines or platforms.  
- **PlantUML tool selection** was motivated by its textual source representation that works seamlessly with version control and simplifies maintenance versus raster image formats.  
- **Input validation-first methodology** identifies problematic data before persistence operations, improving system robustness.

## 9. Implementation Details

### Module Breakdown
- `model.Transaction`: stores transaction attributes, handles bidirectional conversion between object representations and text strings, and offers helper functions for type classification.  
- `dao.FileTransactionStore`: executes data manipulation tasks (insertion, querying, summarization) using capabilities from Java's NIO library.  
- `service.BudgetManager`: handles reading and writing of budget constraint settings, ensuring the budget file exists at all times.  
- `service.AnalyticsService` combined with `service.BudgetSnapshot`: supply calculated metrics and lightweight data objects for display in the user interface.  
- `main.App`: acts as the program's starting point, containing the interactive menu cycle, input sanitization routines, and inter-module communication logic.

### Algorithms & Data Structures

- Aggregation functions leverage the Java Stream framework to sum income amounts against expense amounts and compute totals for each category.  
- Budget settings are held in `Map<String, Double>` collections enabling fast access, while snapshot instances display derived information like unused budget capacity.  
- Validation logic uses fail-fast techniques to terminate processes immediately when they breach defined rules.

### Data Serialization

- Transaction data is encoded as `id|date|type|category|amount|description`. Pipe symbols found in description text are encoded to preserve file parsing correctness.  
- Budget data uses a `category|limit` encoding scheme, allowing direct manual modification if needed.

### Error Handling

- All file read/write activities are enclosed in try-with-resources statements guaranteeing proper stream closure.  
- Number format checking repeatedly requests user input until acceptable numeric values are entered.  
- Budget overrun situations display alert dialogs asking for explicit confirmation, maintaining a record of user-authorized exceptions.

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

- Enhanced comprehension of Java NIO capabilities, value object immutability principles, and service abstraction strategies.  
- Developed expertise in producing complete project documentation including requirement specifications, installation instructions, implementation reports, and diagrammatic representations.  
- Gained insight into comparing relational database solutions against file storage approaches, and techniques for architecting data layers that support later system evolution.  
- Practiced implementing input validation and statistical computation approaches similar to enterprise application business logic.

## 14. Future Enhancements

- Migrate persistence layer to a SQL database via JDBC to enable simultaneous access by multiple users.  
- Add login functionality and user account features to move from single-user to multi-user architecture.  
- Build export capabilities for CSV and PDF file generation, plus scheduled email notification features.  
- Design desktop UIs with Swing/JavaFX frameworks, or construct browser-based interfaces that consume current backend services.  
- Add charting components for expense trend visualization and automated budget suggestion algorithms.

## 15. References

1. Oracle Java SE Documentation – java.nio.file, java.time, java.util.stream.  
2. PlantUML Reference Guide – https://plantuml.com/ for diagram syntax.  
3. Course lecture slides on DAO patterns, modularization, and error handling.  
4. Any additional textbooks/articles on budgeting systems or software design (cite as needed).  
5. GitHub repository commits (self-reference) showing evolution of the project.

