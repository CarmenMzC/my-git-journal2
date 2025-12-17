# My Git Learning Journal2
## Basics
- _Question:_ A commit saves three things. What are they?
   1.  **What** was changed? (e.g., line 5 in document X was deleted, two new paragraphs were added in document Y).
   2.  **Who** changed it? (The user's name).
   3.  **Why** was it changed? (The developer writes a short message, e.g., "Corrected a spelling error in the preface").

- _Question:_ What is the "trunk" of the tree in version control terminology?
  - The entire history of the project can be imagined as the **trunk** of a tree. 
  - A **branch** is an exact copy of this trunk at a specific point in time. Work on a branch does not affect the trunk until th work is **merged** back into th main trunk.

## Architecture
- _Question:_ In a Centralized system (like a library), what is the "Single Point of Failure"?
  - The entire project is stored on one **central server**. Anything affecting this server (e.g., power outage, hard drive crash or even complete failure) can lead to temporarely halted progress in the work flow (no one can commit, retrieve changes) but can also lead to a complete loss of the project history.
  
- _Question:_ In a Distributed system (like Git), where is the full project history stored?
  - Every developer receives a **complete 1:1 copy of the entire library**. Therefore, the complete project history is stored locally on each developer's own computer.

## The Workflow
- _Question:_ In the "Supermarket Analogy," what corresponds to the **Shopping Cart**?
  - The **Staging Area (or "Index")** is your shopping cart: This is a preparation area. Here, you put all changes that you want to save permanently in the next step.
- _Question:_ What command is used to take a snapshot of the cart?
  ```
  git add
  ```
  - This command takes the current version of a file (or multiple files) from your working directory and copies it into the Staging Area.

### Command to review project history in one line: 
```
git log --oneline
```

