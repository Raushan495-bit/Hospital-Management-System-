# Hospital Management System

A menu-driven console application written in **Python 3** for managing hospital patient records. Patient data is stored in memory while the program runs (no file persistence).

> Project No. 41 — Rungta International Skill University, School of Computer Science and Engineering (B.Tech CSE).

## Features

| Option | Operation | Description |
|--------|-----------|-------------|
| 1 | Add | Add a new patient (Name, Age, Disease, Doctor) |
| 2 | View | Display all patients |
| 3 | Search | Find a patient by ID |
| 4 | Update | Update the details of an existing patient by ID |
| 5 | Delete | Delete a patient record by ID |
| 0 | Exit | Quit the application |

## Requirements

- Python 3.x
- No external libraries required

## Getting Started

1. Clone or download the project.
2. Run the program from the terminal:

   ```bash
   python hospital_management.py
   ```

3. Choose an option from the menu and follow the prompts.

## Usage Example

```
Menu option 1 (Add)
Name: Ravi Kumar
Age: 35
Disease: Fever
Doctor: Dr. Mehta

Patient added. ID: P101 | Ravi Kumar | 35 | Fever | Dr. Mehta
```

## Business Rules

- **Patient ID** starts from `P101` and increases by 1 for each new patient (`P101`, `P102`, ...).
- **Age** must be a number between **0 and 120**. Invalid input shows an error message and the patient is not added.
- **Name, Disease and Doctor** must not be empty.
- If no records exist, the program displays a clear message instead of an empty list.
- Patient records are stored as dictionaries keyed by patient ID.

## Data Structure

Each patient record contains:

| Field   | Type    | Notes                         |
|---------|---------|-------------------------------|
| ID      | String  | Auto-generated, e.g. `P101`   |
| Name    | String  | Required                      |
| Age     | Integer | Range 0–120                   |
| Disease | String  | Required                      |
| Doctor  | String  | Required                      |

## Test Cases

| # | Scenario | Input | Expected Output |
|---|----------|-------|-----------------|
| 1 | Normal input | Name: Ravi Kumar, Age: 35, Disease: Fever, Doctor: Dr. Mehta | Patient added. ID: P101 \| Ravi Kumar \| 35 \| Fever \| Dr. Mehta |
| 2 | Boundary (minimum age) | Name: Baby Sen, Age: 0, Disease: Jaundice, Doctor: Dr. Rao | Patient added. ID: P101 \| Baby Sen \| 0 \| Jaundice \| Dr. Rao |
| 3 | Invalid age | Name: Amit Das, Age: abc | Invalid age. Enter a number between 0 and 120. Patient not added. |
| 4 | Update, delete and view | Add P101 (Ravi Kumar, Fever); update P101 disease to Typhoid; delete P101; view all | P101 updated (Disease: Typhoid); P101 deleted. Total patients: 0; No patient records found. |

## Project Structure

```
hospital_management.py   # Main program (menu, functions, CRUD operations)
README.md                # Project documentation
```

## Implementation Notes

- Functions are used for each operation: `add_patient`, `view_patients`, `search_patient`, `update_patient`, `delete_patient`.
- Input validation is handled before any record is created or changed.
- Concepts used: dictionaries, functions, records, and CRUD operations.

## Author

- **Name:** Raushan Kumar
- **ERP ID:** 26-02975
- **Branch:** B.Tech CSE (Core)

## Project Mentor

- **Mentored by:** [Mr. Satyaprakash Sethy](https://github.com/SATYAPRAKASHSETHY)
- **GitHub:** [@SATYAPRAKASHSETHY](https://github.com/SATYAPRAKASHSETHY)
- **Role:** Python Mentor / Technical Guide
