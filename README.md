# Library-Management-System-G4
A Library Management System developed by Group 4 using Agile Scrum methodology. This project manages book records, borrowing, returning, and library resources while practicing Scrum collaboration through GitHub.
# Library Management System
## Group 4 — Agile Scrum Simulation

> **Repository:** `Library-Management-System-G4`  
> **Organization:** `kua-University`  
> **Project type:** Academic group project  
> **Development approach:** Agile Scrum

---

## 1. Project Overview

The Library Management System (LMS) is a proposed software system for organizing common library activities. It is intended to help library staff maintain book records and manage library members, while making it easier to record book borrowing and returns.

This repository is also used to demonstrate teamwork and Scrum practices with GitHub. The group will manage requirements as GitHub Issues, plan and track Sprint work with a GitHub Project Board, and collaborate through feature branches and Pull Requests.

## 2. Product Goal

**To build a simple, reliable, and user-friendly Library Management System that enables library staff to manage book information and member records, and to track book borrowing and returns accurately.**

## 3. Project Objectives

- Keep organized records of books in the library.
- Allow users to find books using information such as title, author, or category.
- Maintain basic library member records.
- Record book borrowing and returning transactions.
- Update a book's availability when it is borrowed or returned.
- Practice collaborative software development using GitHub and Scrum.

## 4. Planned System Features

The following features describe the intended project scope. The team will prioritize and implement them through the Product Backlog and Sprint.

### 4.1 Book Management

- **Add a book:** Create a record for a newly acquired book.
- **View books:** Display the books registered in the system.
- **Update a book:** Edit details such as title, author, ISBN, or category.
- **Remove a book:** Remove a book record when authorized.
- **Search books:** Find books by title, author, ISBN, or category.
- **Check availability:** Show whether a book is available or currently borrowed.

### 4.2 Member Management

- **Register a member:** Create a library member record.
- **View members:** Display registered members.
- **Update member details:** Edit a member's information.
- **Remove or deactivate a member:** Manage a member record when appropriate.

### 4.3 Borrowing and Returning

- **Borrow a book:** Record which member borrows which book and the borrowing date.
- **Return a book:** Record the return and update the book's availability.
- **View borrowing records:** Show current and previous borrowing transactions.
- **Track due dates:** Record or display the expected return date, if included in the implemented version.

## 5. Scrum Team Organization

The group will organize its work using the Scrum accountabilities and development teams below. Replace the placeholders with the actual names of the group members.

### 5.1 Scrum Roles

| Scrum accountability | Assigned member | Main responsibility |
|---|---|---|
| Product Owner | Kanofi Wesenu | Communicates the product goal, manages and prioritizes the Product Backlog, and clarifies requirements. |
| Scrum Master | Israel Dinku | Helps the group understand and apply Scrum, facilitates Scrum events, and helps address obstacles. |

The Product Owner and Scrum Master may also contribute to development work if the group agrees, while continuing to fulfil their Scrum responsibilities.

### 5.2 Development Team 1 — Book Management

**Main area:** Book records, searching, and availability.

| Responsibility | Description |
|---|---|
| Add books | Create book records with the required details. |
| View books | Display registered book information. |
| Update books | Modify existing book details. |
| Remove books | Remove or deactivate book records when appropriate. |
| Search books | Search using title, author, ISBN, or category. |
| Book availability | Display whether a book is available or borrowed and coordinate availability updates with borrowing features. |

**Team members**

1. Esetemariam Hayleamlak
2. Israel Dinku

### 5.3 Development Team 2 — Member and Transaction Management

**Main area:** Library member records, borrowing, and returns.

| Responsibility | Description |
|---|---|
| Register members | Create library member records. |
| View members | Display registered member information. |
| Update members | Modify member details. |
| Manage member records | Remove or deactivate records when appropriate. |
| Borrow books | Record a borrowing transaction for a member and an available book. |
| Return books | Record a return and coordinate the book's availability update. |
| Borrowing history | Display current and previous borrowing transactions. |

**Team members**

1. Kanofi Wesenu
2. Kalkidan Fisseha

### 5.4 How the Development Teams Work Together

Both teams contribute to **one Library Management System**. Their responsibilities are divided by feature area, but some features require coordination.

**Example: borrowing and returning a book**

1. Team 1 creates and maintains the book record and its availability information.
2. Team 2 records a member's request to borrow an available book.
3. After a successful borrowing transaction, the system should show the book as borrowed or unavailable.
4. When the book is returned, Team 2 records the return.
5. The book's availability is updated so that it can be borrowed again.

The teams should agree on shared data fields and interfaces before integrating their work. They should also test the combined features together.

## 6. Initial User Stories

The following are proposed starting user stories for the Product Backlog. Each story should be created as a GitHub Issue, refined with acceptance criteria, and assigned to a responsible team member.

| ID | User story | Suggested team |
|---|---|---|
| US-01 | As a librarian, I want to add a book so that new books can be registered in the system. | Team 1 |
| US-02 | As a librarian, I want to update book details so that book records remain accurate. | Team 1 |
| US-03 | As a library user, I want to search for books so that I can find the book I need. | Team 1 |
| US-04 | As a librarian, I want to register a member so that library users can be recorded. | Team 2 |
| US-05 | As a librarian, I want to record a book borrowing so that I can track which member has borrowed a book. | Team 2 |
| US-06 | As a librarian, I want to record a book return so that the transaction is completed and the book can become available again. | Team 2 |

These are initial examples, not a claim that the features have already been implemented. The Product Owner and team should confirm and prioritize them.

## 7. GitHub Project Board and Sprint Workflow

The group will use a GitHub Project Board with the following workflow columns:

| Column | Purpose |
|---|---|
| **Backlog** | All identified work that may be done in the product. |
| **Sprint To-Do** | Issues selected for the current Sprint. |
| **In Progress** | Issues currently being worked on. |
| **In Review** | Work submitted for review through a Pull Request. |
| **Done** | Work that meets the team's completion criteria and has been merged. |

### Suggested workflow

1. The Product Owner adds and prioritizes work in the Backlog.
2. During Sprint Planning, the team selects achievable Issues and moves them to Sprint To-Do.
3. A developer takes an assigned Issue and moves it to In Progress.
4. The developer creates a feature branch and implements the change.
5. The developer opens a Pull Request and links the Issue.
6. Another team member reviews and, where appropriate, requests changes or approves the Pull Request.
7. After the required review and successful checks, the change is merged into `main`.
8. The Issue is closed and the Project item is moved to Done when the agreed completion criteria are met.

## 8. Branching and Pull Request Guidelines

To keep the `main` branch organized, developers should work on separate feature branches.

**Suggested branch naming examples**

- `feature/add-book`
- `feature/update-book`
- `feature/search-books`
- `feature/register-member`
- `feature/borrow-book`
- `feature/return-book`

**Pull Request requirements**

- Explain what the change does.
- Link the related Issue using `Closes #<issue-number>`.
- Ask another team member to review the changes.
- Address review feedback before merging.
- Merge only after the team has completed its review and any required checks.

The assignment requires at least **two Pull Requests** linked to Issues, reviewed, and merged into `main`.

## 9. Definition of Done

A task can be considered Done when:

- The agreed requirements and acceptance criteria for the Issue are met.
- The change has been tested appropriately.
- The code or documentation has been committed to the correct feature branch.
- A Pull Request has been reviewed and approved according to the team's agreement.
- The Pull Request has been merged into `main`.
- The related Issue and GitHub Project Board item have been updated.

## 10. Tools and Technologies

The group may update this list to reflect the tools actually selected and used.

- **Git:** Version control.
- **GitHub:** Repository hosting and collaboration.
- **GitHub Issues:** User stories, tasks, and work tracking.
- **GitHub Projects:** Product Backlog and Sprint board.
- **GitHub Pull Requests:** Code review and merging.
- **Markdown:** Project documentation.

## 11. Group Members

Add the full names of all group members below, including anyone serving in more than one capacity.

| No. | Full name | Scrum role / development team |
|---:|---|---|
| 1 | Kanofi Wesenu | Product Owner |
| 2 | Israel Dinku | Scrum Master |
| 3 | Esetemariyam Haileamlak | Development Team 1 |
| 4 | Israel Dinku | Development Team 1 |
| 5 | Kanofi Wesenu | Development Team 2 |
| 6 | Kalkidan Fisseha | Development Team 2 |

---

**Course activity:** Agile Scrum Simulation with GitHub  
**Group:** 4  
**Repository:** `Library-Management-System-G4`


