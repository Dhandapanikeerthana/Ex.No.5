# Ex.No.5 – Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

## Reg. No.:212224040155

## Aim

To compare different prompting techniques and evaluate their effectiveness in solving a real-world engineering problem from the student's project by analyzing the relevance, accuracy, completeness, clarity, feasibility, and usefulness of AI-generated solutions.

## AI Tools Required

- ChatGPT
- Google Gemini
- Microsoft Copilot

# Experiment Overview

In this experiment, a genuine problem from the **Library Management System** project is selected. The same engineering problem is given to an AI system using different prompting techniques.

The generated responses are compared to understand how changes in prompt structure affect the quality, accuracy, depth, and usefulness of the solution.

## Project Title

**Library Management System**

## Problem Statement

The Library Management System is designed to manage books, students, librarians, book borrowing, returns, and reservations.

A major problem is efficiently managing book availability and preventing multiple students from reserving the same available book. Manual book management can result in duplicate reservations, incorrect availability records, and confusion during book borrowing and returning.

The objective is to develop an effective book reservation approach that can identify duplicate reservations and recommend suitable alternatives when a book is unavailable.

# Step 1 – Select the Engineering Problem

### Selected Engineering Scenario

  Conflict-Free Book Reservation Management

### Engineering Problem

Design a reservation management method for a Library Management System that manages books, students, librarians, borrowing, returns, and reservations while preventing duplicate reservations.

The system should identify duplicate reservations, check book availability, and suggest suitable alternatives when a book is unavailable.

# Step 2 – Base Prompt

A simple prompt was created without using advanced prompting techniques.

### Base Prompt

> Design a book reservation system for a Library Management System that avoids duplicate reservations and manages book availability for students.

### AI-Generated Response

The system can use a centralized reservation module to store information about books, students, available copies, and reservations.

Before confirming a reservation, the system can check whether the selected book is available or already reserved by another student.

If the book is unavailable, the system can suggest another available book or add the student to a waiting list. The reservation details can be stored in a database and displayed to users through the application.

# Step 3 – Apply Different Prompting Techniques

The same engineering problem was rewritten using different prompting techniques.

## Technique 1 – Straightforward Prompt

### Prompt

> Suggest a method to detect and prevent duplicate book reservations in a Library Management System.

### Output

A reservation module can maintain the availability of books and student reservation details. Before confirming a reservation, the system checks whether the book is available. If the book is already reserved or unavailable, the system rejects the duplicate request and suggests another available book.

### Observation

The response provides a basic solution but does not explain the implementation in detail.

---

# Technique 2 – Query Decomposition

Query decomposition breaks a complex engineering problem into smaller and manageable tasks.

### Prompt

> Solve the book reservation problem in a Library Management System by breaking it into the following tasks:
>
> 1. Identify book reservation requirements.
> 2. Identify the resources involved.
> 3. Detect duplicate reservations.
> 4. Check book availability.
> 5. Suggest alternative books.
> 6. Explain how the solution can be implemented in a software system.
>
> Provide a clear and structured solution for each task.

### Output

### 1. Reservation Requirements

The system should manage books, students, librarians, book copies, reservation dates, and borrowing details.

### 2. Resources

The main resources are:

- Books
- Students
- Librarians
- Available book copies
- Reservations
- Borrowing and return records

### 3. Duplicate Reservation Detection

The system should compare the requested book with existing reservation records.

A duplicate reservation occurs when the same student attempts to reserve the same book multiple times or when an unavailable copy is assigned to another student.

### 4. Availability Checking

The system checks the availability of book copies before confirming a reservation.

### 5. Alternative Book Suggestions

If a book is unavailable, the system searches for similar available books and recommends suitable alternatives.

### 6. Implementation

The reservation information can be stored in a database. A reservation management algorithm can check existing records and book availability before confirming a new reservation.

### Observation

Query decomposition produced a more complete and logically organized solution.

---

# Technique 3 – Role-Based Prompting

Role-based prompting assigns a specific role to the AI model.

### Prompt

> Act as a software architect designing a Library Management System. Design a reliable book reservation module that prevents duplicate reservations and manages book availability for students.
>
> Explain:
>
> - System requirements
> - Duplicate reservation detection method
> - Book availability checking
> - Reservation logic
> - Database requirements
> - Error handling
>
> Provide a practical solution suitable for a college engineering project.

### Output

The reservation module should use a centralized database containing book ID, student ID, librarian ID, book availability, reservation ID, reservation date, and return date.

When a student requests a book, the system should verify its availability.

The system should check:

- Book availability
- Existing reservations
- Student reservation details
- Number of available copies

If the book is already reserved or unavailable, the request should be rejected or an alternative book should be suggested.

### Observation

The role-based prompt generated a more technical and implementation-oriented response.

---

# Technique 4 – Constraint-Based Prompting

Constraint-based prompting provides specific conditions that the AI solution must satisfy.

### Prompt

> Design a book reservation solution for a Library Management System using the following constraints:
>
> - A student cannot reserve the same book multiple times.
> - A book copy cannot be assigned to two students at the same time.
> - A reservation can only be confirmed if the book is available.
> - Every reservation must have an assigned student.
> - Every reservation must have a valid book ID.
> - The system should detect duplicate reservations before confirming a request.
> - If a book is unavailable, suggest at least two alternative available books.
> - Explain the solution using simple technical language.

### Output

The reservation system should validate every request against the defined constraints.

When a student requests a book, the system checks whether the student has already reserved the same book and whether any copy is available.

If no conflict is found, the reservation is confirmed.

If a conflict is detected, the system rejects the duplicate request or identifies alternative available books.

### Observation

The constraint-based prompt produced the most specific solution because the required conditions were clearly defined.

---

# Step 4 – Comparison of Prompting Techniques

| Prompting Technique | Relevance | Accuracy | Completeness | Clarity | Feasibility |
|---|---|---|---|---|---|
| Straightforward Prompt | Good | Good | Moderate | Good | Good |
| Query Decomposition | Very Good | Good | Very Good | Very Good | Very Good |
| Role-Based Prompting | Very Good | Very Good | Very Good | Very Good | Very Good |
| Constraint-Based Prompting | Excellent | Very Good | Excellent | Very Good | Excellent |

# Step 5 – Analysis and Observations

The responses generated using different prompts were analyzed based on their quality and usefulness.

### Observations

1. The straightforward prompt produced a general solution.
2. Query decomposition improved the structure and completeness of the response.
3. Role-based prompting produced a more professional software architecture perspective.
4. Constraint-based prompting produced the most specific solution because the system requirements were clearly defined.
5. Providing detailed constraints reduced ambiguity.
6. Advanced prompts produced more useful engineering solutions than simple prompts.
7. Human review is still required to verify the technical feasibility of the solution.

# Naïve Prompt vs Improved Prompt

| Factor | Naïve / Basic Prompt | Improved Prompt |
|---|---|---|
| Problem description | General | Detailed |
| Context | Limited | Project-specific |
| Constraints | Not specified | Clearly defined |
| Output structure | General response | Structured solution |
| Technical depth | Moderate | High |
| Accuracy | Moderate | Better |
| Completeness | Limited | High |
| Practical usefulness | Moderate | High |

# Step 6 – Final Selected Prompting Technique

Based on the comparison, **Constraint-Based Prompting** was selected as the most effective technique for this engineering problem.

The technique clearly defines the conditions that the book reservation system must satisfy and helps the AI generate a solution that is more practical and specific.

# Refined / Final Prompt

> Act as a software architect and design a conflict-free book reservation module for a Library Management System.
>
> The system manages books, students, librarians, borrowing, returns, and reservations.
>
> The reservation module must satisfy the following constraints:
>
> 1. A student cannot reserve the same book multiple times.
> 2. A book copy cannot be assigned to two students at the same time.
> 3. Every reservation must have an assigned student.
> 4. Every reservation must have a valid book ID.
> 5. The system must check book availability before confirming a reservation.
> 6. The system must detect duplicate reservations before confirming a request.
> 7. If a book is unavailable, the system must suggest at least two available alternative books.
> 8. Explain the database information required.
> 9. Explain the duplicate reservation detection logic.
> 10. Provide a practical solution suitable for implementation in a college-level software project.
>
> Present the solution using clear headings, steps, and a simple example.

# Engineering Validation

The final AI-generated solution was evaluated against the actual requirements of the Library Management System.

| Validation Criteria | Status |
|---|---|
| Duplicate reservation detection | Satisfied |
| Book availability checking | Satisfied |
| Student reservation management | Satisfied |
| Book reservation | Satisfied |
| Alternative book recommendation | Satisfied |
| Database requirements | Satisfied |
| Practical implementation | Satisfied |
| Clear explanation | Satisfied |

# Key Findings

- Prompt clarity directly affects AI output quality.
- Providing project context improves relevance.
- Breaking complex problems into smaller tasks improves completeness.
- Role-based prompts improve technical depth.
- Clearly defined constraints improve feasibility.
- Iterative prompting helps produce better final solutions.
- AI-generated solutions should be validated before implementation.

# Deliverables

1. Project title and problem statement.
2. Selected engineering scenario.
3. Base prompt.
4. Minimum four improved prompts using different techniques.
5. AI-generated outputs.
6. Comparison and evaluation table.
7. Analysis and observations.
8. Final selected prompting technique.
9. Refined/final prompt.
10. Engineering validation.

# Result

The prompt comparison experiment was successfully performed using the **Library Management System** book reservation problem. Different prompting techniques were applied and their outputs were compared based on relevance, accuracy, completeness, clarity, and feasibility. The constraint-based prompting technique produced the most specific and practically useful solution.

# Conclusion

Thus, the experiment successfully demonstrated that different prompting techniques can significantly affect the quality of AI-generated engineering solutions. Simple prompts provide general answers, while query decomposition, role-based prompting, and constraint-based prompting produce more structured, detailed, and practical solutions. Among the techniques tested, constraint-based prompting was found to be highly effective for solving the book reservation problem in the Library Management System.
