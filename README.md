# 📱 Social Media Platform Database (SQL)

# 📌 Project Overview

This project demonstrates the design and implementation of a Social Media Platform Database using SQL. It models core functionalities such as user management, posting content, liking posts, commenting, and following other users.

The database is built using a relational schema with well-defined relationships, ensuring data integrity and scalability.

---

# 🛠️ Technologies Used

- Database: MySQL / PostgreSQL
- Language: SQL
- Concepts:
  - Relational Database Design
  - Normalization
  - Primary & Foreign Keys
  - Joins & Aggregations

---

# 🗂️ Database Schema

👤 Users Table

Stores user account details.

CREATE TABLE Users (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(100) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

---

📝 Posts Table

Stores content created by users.

CREATE TABLE Posts (
    post_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT,
    content TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES Users(user_id)
);

---

❤️ Likes Table

Tracks user likes on posts.

CREATE TABLE Likes (
    like_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT,
    post_id INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES Users(user_id),
    FOREIGN KEY (post_id) REFERENCES Posts(post_id)
);

---

💬 Comments Table

Stores comments on posts.

CREATE TABLE Comments (
    comment_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT,
    post_id INT,
    comment TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES Users(user_id),
    FOREIGN KEY (post_id) REFERENCES Posts(post_id)
);

---

🔗 Followers Table

Represents user-to-user following relationships.

CREATE TABLE Followers (
    follower_id INT,
    following_id INT,
    PRIMARY KEY (follower_id, following_id),
    FOREIGN KEY (follower_id) REFERENCES Users(user_id),
    FOREIGN KEY (following_id) REFERENCES Users(user_id)
);

---

# 🔄 Relationships

- One User can create many Posts
- One Post can have many Likes and Comments
- Users can like multiple posts (Many-to-Many)
- Users can follow other users (Self-referencing Many-to-Many)

---

# 🔍 SQL Queries

➤ Insert a New User

INSERT INTO Users (username, email, password)
VALUES ('john_doe', 'john@example.com', 'password123');

---

➤ Create a Post

INSERT INTO Posts (user_id, content)
VALUES (1, 'Hello world!');

---

➤ Like a Post

INSERT INTO Likes (user_id, post_id)
VALUES (1, 1);

---

➤ Add a Comment

INSERT INTO Comments (user_id, post_id, comment)
VALUES (1, 1, 'Nice post!');

---

➤ Follow a User

INSERT INTO Followers (follower_id, following_id)
VALUES (1, 2);

---

➤ Fetch Posts with User Details

SELECT p.post_id, u.username, p.content, p.created_at
FROM Posts p
JOIN Users u ON p.user_id = u.user_id;

---

➤ Count Likes per Post

SELECT post_id, COUNT(*) AS total_likes
FROM Likes
GROUP BY post_id;

---

➤ Retrieve Comments on a Post

SELECT c.comment, u.username
FROM Comments c
JOIN Users u ON c.user_id = u.user_id
WHERE c.post_id = 1;

---

# ⚙️ Key Features

- Structured relational schema
- Data integrity using constraints
- Efficient querying with joins
- Scalable design for future enhancements

---

# 🚀 Future Enhancements

- Add hashtags system
- Implement notifications module
- Support media uploads (images/videos)
- Introduce indexing for performance optimization
- Add privacy and security settings

---
# Conclusion

This project provides a strong foundation for building a social media platform using SQL. It demonstrates best practices in database design, relationships, and query handling, making it suitable for academic projects and real-world applications.

---

# 📎 How to Use

1. Create a database in MySQL/PostgreSQL
2. Execute the table creation scripts
3. Insert sample data using provided queries
4. Run SELECT queries to explore functionality

---

# 👩‍💻 Author

Nandhini S
Aspiring Data Analyst

---
