# Student Exercise

## Objective
Build a full-stack student management application based on the requirements below.

## Requirements
1. Create a **Student CRUD** with these fields:
   - `uuid` (unique, used as primary key)
   - `name`
   - `gender`
   - `address`
   - All fields are required.

2. Create a **School Subject CRUD** (`school_subject`) with these fields:
   - `uuid` (unique, used as primary key)
   - `subject_name`
   - All fields are required.

3. Create a **Grades table** that relates `student` and `school_subject` with these fields:
   - `uuid` (unique, used as primary key)
   - `student_uuid` (foreign key to `student.uuid`)
   - `school_subject_uuid` (foreign key to `school_subject.uuid`)
   - `grade` (must be one of: `A`, `B`, `C`, `D`, `E`)
   - All fields are required.

4. Build the **backend** using **Node.js**.
   - Framework is flexible (for example: Express.js, happisjs,nestjs, etc.).
   - Database must be **MySQL**.
   - Use an ORM such as **Prisma** or **Drizzle**.

5. Build a **frontend** to:
   - Use **React** or **Next.js** or **Tanstack Start**.
   - Use **Tailwind CSS** for styling.
   - Perform CRUD operations for points 1 and 2.
   - Display data from point 3 in a table.

6. Deploy the application using **Docker**.

## Expected Submission
1. Provide two repositories:
   - 1 backend repository
   - 1 frontend repository

2. Provide Docker deployment setup for each app:
   - backend Docker setup
   - frontend Docker setup

3. Apply good engineering quality:
   - clean code
   - reliability
   - readable structure based on a clear design pattern

4. Use good commit practice with **Conventional Commits**.

5. Backend must include:
   - migration
   - seeder (if needed)
   - installation guide in README
   - `.env` and `.env.example`
   - standard API response format

6. Frontend must include:
   - usage of `useState`, `useCallback`, and `useReducer`
   - use hook `zustand` when needed
   - clean code
   - installation guide in README
