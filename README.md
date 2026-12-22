# Library-Management-System-G4
A Library Management System developed by Group 4 using Agile Scrum methodology. This project manages book records, borrowing, returning, and library resources while practicing Scrum collaboration through GitHub.
# Library Management System – Group 4

## 1. Project Overview

The Library Management System is a group project developed as part of the Agile Scrum Simulation with GitHub course activity.

The project aims to organize common library activities, including managing book records, registering library members, and recording book borrowing and returning transactions.

The project also demonstrates how the Scrum framework and GitHub tools can be used to plan, organize, track, review, and manage collaborative software development.

## 2. Product Goal

To develop a simple, organized, and user-friendly Library Management System that helps librarians manage book records and library members efficiently while keeping track of book borrowing and returning activities.

## 3. Project Objectives

- Maintain accurate records of books available in the library.
- Allow users to search for books by title, author, or ISBN.
- Register and manage library members.
- Record book borrowing and returning activities.
- Improve the organization of library resources.
- Practice teamwork, version control, and Agile Scrum collaboration using GitHub.

## 4. Planned System Features

### 4.1 Book Management

- Add new books to the library.
- Update existing book information.
- Search for books by title, author, or ISBN.
- Track book availability.

### 4.2 Member Management

- Register new library members.
- Store and manage member information.
- Maintain organized member records.

### 4.3 Borrowing and Returning

- Record book borrowing transactions.
- Associate borrowed books with registered members.
- Record returned books.
- Update book availability after a return.

## 5. Scrum Roles and Team Structure

The group follows the Scrum framework, with members taking responsibility for product management, facilitating the Scrum process, and developing the planned system features.

| Scrum Role | Assigned Member | Responsibility |
|---|---|---|
| Product Owner | Kanofi Wesenu | Defines the Product Goal, manages the Product Backlog, and prioritizes work. |
| Scrum Master | Israel Dinku | Supports the Scrum process, facilitates collaboration, and helps the team follow its workflow. |

### Development Team 1 – Book Management

Members:
- Esetemariyam Haileamlak
- Israel Dinku

Responsibilities:
- Add new books.
- Update book information.
- Search for books.
- Manage book records.

### Development Team 2 – Member and Transaction Management

Members:
- Kanofi Wesenu
- Kalkidan Fisseha

Responsibilities:
- Register library members.
- Manage member information.
- Handle borrowing transactions.
- Handle book-return transactions.

A member may hold a Scrum role while also contributing to a Development Team.

## 6. Product Backlog – User Stories

The following user stories represent the main requirements identified for the Library Management System.

### Issue #1: Add a New Book

User Story:  
As a librarian, I want to add a new book so that its information is recorded in the library system.

Acceptance Criteria:
- The librarian can enter book information.
- Required book details are provided.
- The new book can be saved.
- The registered book appears in the book list.

### Issue #2: Update Book Information

User Story:  
As a librarian, I want to update book information so that the library records remain accurate.

Acceptance Criteria:
- The librarian can select an existing book.
- Book information can be modified.
- Updated information can be saved.
- The updated details are displayed.

### Issue #3: Search for Books

User Story:  
As a library user, I want to search for books by title, author, or ISBN so that I can find the books I need.

Acceptance Criteria:
- Users can enter a search keyword.
- The system searches using the provided information.
- Matching books are displayed.
- A message is displayed when no matching books are found.

### Issue #4: Register Library Members

User Story:  
As a librarian, I want to register new library members so that their information is stored in the system.
[12/22/2026 6:45 PM] Kamado Tanjiro: Acceptance Criteria:
- The librarian can enter member information.
- Required member details are provided.
- Member information can be saved.
- Registered members appear in the member list.

### Issue #5: Borrow a Book

User Story:  
As a registered member, I want to borrow an available book so that I can use it.

Acceptance Criteria:
- The member can request an available book.
- The borrowing transaction is recorded.
- The borrowed book is associated with the member.
- The book's availability is updated.

### Issue #6: Return a Book

User Story:  
As a librarian, I want to record returned books so that their availability can be updated.

Acceptance Criteria:
- The librarian can identify the borrowed book.
- The return transaction is recorded.
- The book's availability is updated.
- The return information is reflected in the system.

## 7. GitHub Project Board and Sprint Management

GitHub Projects is used to organize the Product Backlog and track the progress of work during the Sprint.

The project board contains the following columns:

| Column | Description |
|---|---|
| Backlog | Issues that have not yet been selected for the current Sprint. |
| Sprint To-Do | Issues selected for the Sprint but not yet started. |
| In Progress | Issues currently being worked on. |
| In Review | Issues awaiting review through a Pull Request. |
| Done | Completed work that meets the agreed criteria. |

### Current Sprint Board Status

| Status | Issues |
|---|---|
| Done | #1 Add a New Book; #3 Search for Books |
| Sprint To-Do | #4 Register Library Members; #5 Borrow a Book |
| Backlog | #2 Update Book Information; #6 Return a Book |
| In Progress | No issues currently reported |
| In Review | No issues currently reported |

## 8. Team Workflow

The team follows the Scrum workflow below when managing and completing project tasks:

1. The Product Owner creates, reviews, and prioritizes work items in the Product Backlog.
2. During Sprint Planning, the team selects achievable Issues and moves them from Backlog to Sprint To-Do.
3. A developer takes an assigned Issue and moves it to In Progress.
4. The developer creates a separate feature branch and works on the assigned task.
5. After completing the task, the developer opens a Pull Request and links it to the related Issue.
6. Another team member reviews the Pull Request and either requests changes or approves it.
7. After the review is approved and required checks are completed, the Pull Request is merged into main.
8. The related Issue is closed, and its Project Board item is moved to Done when the agreed completion criteria are met.

## 9. Branching and Pull Request Guidelines

To maintain an organized and stable main branch, developers should work on separate feature branches.

### Suggested Branch Naming Examples

- feature/add-book
- feature/update-book
- feature/search-books
- feature/register-member
- feature/borrow-book
- feature/return-book

### Pull Request Requirements

- Clearly explain the purpose of the changes.
- Link the related Issue using Closes #<issue-number>.
- Request a review from another team member.
- Address any feedback before merging.
- Merge only after the review and required checks are completed.

### Completed Pull Requests

1. Add Book Management Feature
- Related Issue: #1
- Branch: feature/add-book
- File added: books.md
- Reviewed and approved by another team member.
- Successfully merged into main.

2. Add Book Search Feature
- Related Issue: #3
- Branch: feature/search-books
- File added: search.md
- Reviewed and approved by another team member.
- Successfully merged into main.

These Pull Requests demonstrate the team's use of feature branches, Issue linking, collaborative review, and merging through GitHub.

Note: The two completed Pull Requests contain Markdown documentation describing the proposed features. They do not represent fully implemented or tested application functionality.

## 10. Definition of Done

A task is considered Done when:
[12/22/2026 6:45 PM] Kamado Tanjiro: - All agreed requirements and acceptance criteria have been met.
- The changes have been committed to the appropriate feature branch.
- The Pull Request has been reviewed and approved by another team member.
- Required tests and checks have been completed, where applicable.
- The Pull Request has been successfully merged into main.
- The related Issue has been closed and the Project Board item moved to Done.

## 11. Tools and Technologies

The team uses the following tools to support project development and collaboration:

- Git: Version control and source code management.
- GitHub: Repository hosting and team collaboration.
- GitHub Issues: Managing user stories and project tasks.
- GitHub Projects: Managing the Product Backlog and Sprint workflow.
- GitHub Pull Requests: Reviewing and merging changes.
- Markdown: Writing project documentation.

## 12. Group Members and Responsibilities

| No. | Full Name | Scrum Role / Development Team |
|---|---|---|
| 1 | Kanofi Wesenu | Product Owner; Development Team 2 |
| 2 | Israel Dinku | Scrum Master; Development Team 1 |
| 3 | Esetemariyam Haileamlak | Development Team 1 |
| 4 | Kalkidan Fisseha | Development Team 2 |

A member may perform a Scrum role while also contributing to a Development Team.

---

Course Activity: Agile Scrum Simulation with GitHub  
Group: 4  
Repository: kua-University/Library-Management-System-G4


