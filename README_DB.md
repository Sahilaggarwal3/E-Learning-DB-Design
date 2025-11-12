# E-Learning Platform Database (README_DB.md)

## 📘 Overview
This database schema supports an **E-Learning Platform** for managing users, instructors, courses, enrollments, assessments, and results.  
It was built for the **CPL-5559 (Full Stack Software Development)** Week 10 WIL Project.

---

## ⚙️ Setup Instructions

### 🐬 Option 1 — Local MySQL Installation
1. Install MySQL (version 8+ recommended).
2. Open your MySQL terminal or MySQL Workbench.
3. Run the SQL file provided:
   ```sql
   SOURCE path/to/elearning_platform_schema.sql;
   ```

### 🐳 Option 2 — Using Docker (recommended)
Run this command to spin up a MySQL container quickly:
```bash
docker run --name elearn-db -e MYSQL_ROOT_PASSWORD=pass -e MYSQL_DATABASE=elearn -p 3306:3306 -d mysql:8
```
Then connect to it:
```bash
docker exec -it elearn-db mysql -u root -p
# Enter password: pass
```
Run the schema file inside MySQL:
```sql
SOURCE /path/to/elearning_platform_schema.sql;
```

---

## 🧱 Database Structure

| Table | Description |
|--------|--------------|
| **users** | Stores students, instructors, and admins |
| **instructors** | Extends user info for instructors (expertise, bio) |
| **courses** | Courses with title, description, and instructor |
| **enrollments** | Tracks which student is enrolled in which course |
| **assessments** | Quizzes/exams for courses |
| **results** | Scores of students for assessments |
| **course_reviews** | Optional feedback table for course ratings |

Refer to the ER Diagram (`elearning_database_er_diagram.png`) for relationships.

---

## 💻 Basic Usage Examples

### Insert Sample Data
```sql
INSERT INTO users (name, email, password, role) VALUES
('Alice Student', 'alice@example.com', 'hashed_pw', 'student'),
('Bob Instructor', 'bob@example.com', 'hashed_pw', 'instructor');

INSERT INTO instructors (user_id, expertise, bio)
VALUES ((SELECT user_id FROM users WHERE email='bob@example.com'),
        'Web Development', '5 years teaching experience');

INSERT INTO courses (title, description, instructor_id, category)
VALUES ('Intro to JS', 'Learn JavaScript basics',
        (SELECT instructor_id FROM instructors WHERE user_id=(SELECT user_id FROM users WHERE email='bob@example.com')),
        'Web Development');
```

### Enroll a Student
```sql
INSERT INTO enrollments (user_id, course_id) VALUES (1, 1);
```

### Update Progress
```sql
UPDATE enrollments SET progress = 50 WHERE user_id = 1 AND course_id = 1;
```

### Record Assessment Results
```sql
INSERT INTO assessments (course_id, title, max_score) VALUES (1, 'Quiz 1', 100);
INSERT INTO results (assessment_id, user_id, score) VALUES (1, 1, 85);
```

### Fetch Student Dashboard Data
```sql
SELECT c.title, e.progress, e.status, AVG(r.score) AS avg_score
FROM enrollments e
JOIN courses c ON e.course_id = c.course_id
LEFT JOIN results r ON r.user_id = e.user_id
LEFT JOIN assessments a ON r.assessment_id = a.assessment_id AND a.course_id = e.course_id
WHERE e.user_id = 1
GROUP BY c.course_id;
```

---

## 🔒 Security Guidelines
- Always hash passwords (use bcrypt in backend).
- Use **parameterized queries** to prevent SQL injection.
- Limit DB user permissions (avoid full root access in production).
- Regularly back up data using:
  ```bash
  mysqldump elearn > backup_elearn.sql
  ```

---

## 🚀 Performance & Scalability
- Indexed `user_id`, `course_id`, and `assessment_id` for faster lookups.
- Use `ON DELETE CASCADE` to maintain referential integrity.
- For high traffic, consider read replicas or caching (e.g., Redis).

---

## 🧪 Testing Checklist
1. ✅ Schema runs without errors.
2. ✅ All foreign keys and indexes are valid.
3. ✅ Enrollment works and prevents duplicates.
4. ✅ Progress updates and completion status function correctly.
5. ✅ Assessment results linked properly to users and courses.
6. ✅ Cascading deletes work as intended.
7. ✅ SELECT queries return correct relationships.

