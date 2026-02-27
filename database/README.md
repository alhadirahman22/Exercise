# Database Exercise (SQL Raw Query)

## Objective
Focus on database practice only using **raw SQL queries** (no backend, no ORM).

## Stack
- MySQL 8+
- SQL files only

## Requirements
1. Create a database named `exercise_db`.
2. Create these tables (all fields are required):
   - `student`
     - `uuid` (PK, unique)
     - `name`
     - `gender`
     - `address`
   - `school_subject`
     - `uuid` (PK, unique)
     - `subject_name`
   - `grade`
     - `uuid` (PK, unique)
     - `student_uuid` (FK -> `student.uuid`)
     - `school_subject_uuid` (FK -> `school_subject.uuid`)
     - `grade_value` (`A`, `B`, `C`, `D`, `E`)
3. Insert sample data:
   - minimum 10 students
   - minimum 5 subjects
   - minimum 30 grade rows

## Query Tasks (Raw SQL)
1. **JOIN (3 tables)**
   - Show: `student_name`, `subject_name`, `grade_value`.
2. **JOIN + filter**
   - Show only rows where `grade_value` is `A` or `B`.
3. **WHERE IN (static list)**
   - Show students whose name is in a specific list (for example: `('Andi', 'Budi', 'Citra')`).
4. **WHERE IN + SUBQUERY**
   - Show students who have at least one `A` in subject `Math`.
5. **SUBQUERY (aggregate)**
   - Show students whose total subject count is above average student subject count.
6. **LEFT JOIN**
   - Show students who do not have any grade data yet.

## Submission
Provide these files in the `database` folder:
- `schema.sql` (DDL)
- `seed.sql` (sample data)
- `query.sql` (all answers for tasks 1-6)
