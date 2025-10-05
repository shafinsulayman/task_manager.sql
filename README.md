# Task Manager Database Project  

This project is part of **Module 14 Assignment**.  
The goal is to create a **Task Manager** database and perform basic SQL operations.  

---

##  Database Information  

- **Database Name:** `task_manager`  

###  Tables  

1. **users**  
   - `id` (INT, Primary Key, Auto Increment)  
   - `name` (VARCHAR)  
   - `email` (VARCHAR, Unique)  
   - `created_at` (TIMESTAMP, Default CURRENT_TIMESTAMP)  

2. **tasks**  
   - `id` (INT, Primary Key, Auto Increment)  
   - `user_id` (INT, Foreign Key → users.id)  
   - `title` (VARCHAR)  
   - `description` (TEXT)  
   - `status` (VARCHAR)  
   - `created_at` (TIMESTAMP, Default CURRENT_TIMESTAMP)  

 **Relationship:**  
- One user can have many tasks (**1:N relationship**).  

---

##  SQL Queries  

### 1. Create Database  
```sql
CREATE DATABASE task_manager;
```

### 2. Create Tables  
```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE tasks (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    status VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### 3. Insert Data  
```sql
INSERT INTO users (name, email) VALUES 
('Alice', 'alice@example.com'),
('Bob', 'bob@example.com'),
('Charlie', 'charlie@example.com');

INSERT INTO tasks (user_id, title, description, status) VALUES
(1, 'Task 1', 'Alice’s first task', 'Pending'),
(1, 'Task 2', 'Alice’s second task', 'Completed'),
(2, 'Task 3', 'Bob’s first task', 'Pending'),
(2, 'Task 4', 'Bob’s second task', 'In Progress'),
(3, 'Task 5', 'Charlie’s first task', 'Pending');
```

---

##  SQL Operations  

- **Select all tasks**  
```sql
SELECT * FROM tasks;
```

- **Update a task’s status**  
```sql
UPDATE tasks SET status = 'Completed' WHERE id = 1;
```

- **Delete a task**  
```sql
DELETE FROM tasks WHERE id = 5;
```

- **Show tasks with Sorting and Limit**  
```sql
SELECT * FROM tasks ORDER BY created_at DESC LIMIT 3;
```

- **Aggregator Functions**  
```sql
SELECT user_id, COUNT(*) AS total_tasks FROM tasks GROUP BY user_id;
```

- **Inner Join**  
```sql
SELECT users.name, tasks.title, tasks.status 
FROM users 
INNER JOIN tasks ON users.id = tasks.user_id;
```

- **Left Join**  
```sql
SELECT users.name, tasks.title, tasks.status 
FROM users 
LEFT JOIN tasks ON users.id = tasks.user_id;
```

- **Right Join**  
```sql
SELECT users.name, tasks.title, tasks.status 
FROM users 
RIGHT JOIN tasks ON users.id = tasks.user_id;
```

---

##  Export  
Finally, the database was exported as `task_manager.sql` for submission.  

---

 **Done!**  
This completes the Task Manager database project for **Module 14 Assignment**.  
