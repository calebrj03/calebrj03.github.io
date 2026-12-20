# Caleb Johnson – Computer Science ePortfolio

Southern New Hampshire University  
Bachelor of Science in Computer Science  
CS-499 Computer Science Capstone

## Professional Self-Assessment

Throughout my time in the Computer Science program at Southern New Hampshire University, I have developed skills in software development, algorithms, databases, and cybersecurity. Completing my coursework and developing this ePortfolio has allowed me to reflect on my growth as a computer science professional and demonstrate how I can apply these skills to real-world problems.

### Collaboration and Communication

Throughout the program, I have learned the importance of collaboration, communication, and organization when developing software. Participating in discussions, reviewing code, and documenting projects has helped me improve my ability to communicate technical information. My professional experience in logistics has also reinforced the importance of teamwork, problem-solving, and attention to detail.

### Software Design and Engineering

I have gained experience developing applications using multiple programming languages and frameworks, including JavaScript, Python, C++, Angular, Express, and Node.js. Through my Travlr Getaways project, I developed a full-stack web application and improved its functionality, security, and organization. These experiences have helped me understand the importance of creating maintainable and reliable software.

### Algorithms and Data Structures

Throughout my coursework, I have learned how algorithms and data structures impact application performance and efficiency. I have gained experience evaluating different approaches to solving problems and understanding the trade-offs between different solutions. My coursework in artificial intelligence also provided experience with machine learning and reinforcement learning.

### Databases

I have developed experience working with databases, including MongoDB, and integrating them into software applications. Through Travlr Getaways, I learned how to structure, retrieve, update, and manage data while maintaining consistency between the front end and back end of an application.

### Security

Developing a security mindset has been an important part of my education. Through my capstone enhancements, I improved authentication, authorization, password hashing, and error handling. These improvements demonstrate my understanding of protecting sensitive information and preventing unauthorized access.

### Professional Goals

My goal is to apply my computer science education alongside my professional experience in logistics. I am interested in opportunities involving technology, data analysis, software development, and improving business operations. The skills I have developed throughout this program will allow me to continue growing professionally and contribute to an organization through technical knowledge and problem-solving.

### Portfolio Overview

For my capstone project, I selected Travlr Getaways, a full-stack web application originally developed in CS-465. The application uses the MEAN stack, which consists of MongoDB, Express, Angular, and Node.js.

I selected this artifact because it provided an opportunity to demonstrate my skills across all three enhancement categories: software design and engineering, algorithms and data structures, and databases. The following sections demonstrate the original application, the improvements I implemented, and how these enhancements align with the computer science program outcomes.

---

## Code Review

This code review examines the original Travlr Getaways application and identifies opportunities for improvement across three areas:

- Software Design and Engineering
- Algorithms and Data Structures
- Databases

The video discusses the original functionality, areas for improvement, and planned enhancements for my Computer Science Capstone project.

[Watch My CS-499 Code Review Video](https://youtu.be/FIynVv2okx0)

---

## Original Artifact

[Original Travlr Getaways Source Code](https://github.com/calebrj03/cs465-fullstack/tree/module7)

---

## Enhancement One: Software Design and Engineering

### Artifact Description

Travlr Getaways is a full-stack travel web application originally developed in CS-465. The application uses MongoDB, Express, Angular, and Node.js to provide customer-facing and administrative interfaces.

### Enhancement Narrative

I selected this artifact because it demonstrates my ability to develop, maintain, and improve a full-stack application. My enhancements focused on improving security, reliability, and code organization.

I improved JWT authentication and authorization to protect administrative operations from unauthorized access. I also strengthened password security by increasing PBKDF2 hashing iterations from 1,000 to 600,000 while maintaining compatibility with existing accounts.

Additionally, I improved error handling, reorganized authentication middleware, and updated communication between the front end and back end.

### Skills and Course Outcomes

These enhancements demonstrate my ability to apply software engineering principles, use industry-standard technologies, and develop a security mindset. I also strengthened my understanding of how different components of a full-stack application work together.

Through this process, I learned the importance of maintaining secure, organized, and reliable software while preserving existing functionality.

### Source Code

- [Original Artifact](https://github.com/calebrj03/cs465-fullstack/tree/module7)
- [Enhanced Artifact](https://github.com/calebrj03/cs465-fullstack/tree/cs499-milestone2)
---
## Enhancement Two: Algorithms and Data Structures

### Artifact Description

For this enhancement, I continued working on Travlr Getaways, focusing on improving how administrators search, sort, and filter travel packages.

### Enhancement Narrative

I selected this artifact because it provided an opportunity to apply algorithms and data structures to a practical application.

I implemented a case-insensitive search algorithm that allows administrators to find trips by name or trip code. I also added alphabetical sorting, price sorting, and maximum-price filtering.

I used separate arrays to maintain the original trip data and display the filtered results. This allowed multiple search, sorting, and filtering operations to work together without modifying the original data.

I tested each feature individually and together to ensure the application displayed the correct results, including when no matching trips were found.

### Skills and Course Outcomes

These enhancements demonstrate my ability to apply algorithms, manipulate data structures, and develop practical solutions that improve application usability.

Through this process, I strengthened my understanding of linear search, array filtering, sorting algorithms, and the importance of preserving original data.

### Source Code

- [Original Artifact](https://github.com/calebrj03/cs465-fullstack/tree/module7)
- [Enhanced Artifact](https://github.com/calebrj03/cs465-fullstack/tree/cs499-milestone3)
---

## Enhancement Three: Databases

### Artifact Description

For my final enhancement, I continued working on Travlr Getaways, focusing on improving the MongoDB database, data integrity, and query efficiency.

### Enhancement Narrative

I selected this artifact because it provided an opportunity to improve how data is stored, validated, and retrieved within a full-stack application.

I enhanced the MongoDB schema by requiring unique trip codes, adding database indexes, and implementing automatic timestamps. I also changed the price field from a string to a number and added validation to prevent invalid or negative prices.

Additionally, I implemented database-level sorting and filtering, allowing MongoDB to process queries directly rather than relying entirely on the front end. I also improved error handling for duplicate records, invalid data, and internal database errors.

These improvements help maintain data integrity, support efficient queries, and improve the overall reliability of the application.

### Skills and Course Outcomes

These enhancements demonstrate my ability to design and improve databases, implement data validation, and use database queries to solve practical problems.

Through this process, I strengthened my understanding of MongoDB, Mongoose, database indexing, schema design, and error handling. I also learned the importance of maintaining accurate and consistent data throughout a full-stack application.

### Source Code

- [Original Artifact](https://github.com/calebrj03/cs465-fullstack/tree/module7)
- [Enhanced Artifact](https://github.com/calebrj03/cs465-fullstack/tree/cs499-milestone4)


