# Caleb Johnson – Computer Science ePortfolio

Southern New Hampshire University  
Bachelor of Science in Computer Science  
CS-499 Computer Science Capstone

## Table of Contents

- [Professional Self-Assessment](#professional-self-assessment)
- [Code Review](#code-review)
- [Original Artifact](#original-artifact)
- [Enhancement One: Software Design and Engineering](#enhancement-one-software-design-and-engineering)
- [Enhancement Two: Algorithms and Data Structures](#enhancement-two-algorithms-and-data-structures)
- [Enhancement Three: Databases](#enhancement-three-databases)

---

## Professional Self-Assessment

Throughout my time in the Computer Science program at Southern New Hampshire University, I have developed skills in software development, algorithms, databases, artificial intelligence, and cybersecurity. Completing my coursework and developing this ePortfolio has allowed me to recognize my strengths, improve my technical abilities, and prepare for a career involving technology and problem-solving.

### Collaboration and Communication

Through courses such as CS-250 Software Development Lifecycle, I learned the importance of teamwork, Agile development, and adapting to changing requirements. I also learned how effective communication between developers and stakeholders contributes to the success of a project.

Creating software design documents, participating in discussions, and conducting code reviews helped me improve my ability to communicate technical information to different audiences. My professional experience in logistics has also reinforced the importance of collaboration, organization, and problem-solving when working toward organizational goals.

### Software Design and Engineering

Throughout the program, I gained experience using JavaScript, Python, C++, Angular, Express, and Node.js. My coursework taught me how to develop applications, identify problems, test functionality, and improve existing software.

Through CS-465 Full Stack Development, I developed Travlr Getaways, a web application that connects customer-facing and administrative interfaces to a database. This project strengthened my understanding of software architecture, application development, and the importance of creating maintainable and reliable software.

### Algorithms and Data Structures

My coursework taught me how algorithms and data structures affect application performance and efficiency. I learned to evaluate different approaches to solving problems and consider the trade-offs between different solutions.

In CS-370 Artificial Intelligence, I developed a pirate intelligent agent that used deep Q-learning to navigate a maze and locate treasure. After adjusting training parameters and improving the learning process, the agent achieved a 96.9% training win rate at epoch 150 and successfully completed training at epoch 155.

This experience strengthened my understanding of reinforcement learning, algorithm optimization, testing, and problem-solving.

### Databases

I developed experience working with MongoDB and integrating databases into software applications. Through Travlr Getaways, I learned how to structure, retrieve, update, and manage data while maintaining consistency between the front end and back end.

During my capstone, I improved database validation, indexing, and query functionality. These enhancements helped me understand the importance of data integrity, efficient data retrieval, and reliable database design.

### Security

Developing a security mindset has been an important part of my education. I learned that security should be considered throughout the development process rather than added after an application is completed.

Through my capstone enhancements, I improved authentication, authorization, password hashing, and error handling. I increased password hashing iterations from 1,000 to 600,000 while maintaining compatibility with existing accounts. I also used environment variables to keep authentication secrets separate from the source code.

These improvements demonstrate my ability to identify potential vulnerabilities and implement solutions that help protect sensitive information and prevent unauthorized access.

### Professional Goals

My goal is to apply my computer science education alongside my professional experience in logistics. I am interested in opportunities involving technology, data analysis, software development, and improving business operations.

Throughout the program, I have developed a greater appreciation for continuous learning, security, efficiency, and collaboration. These values will help me continue growing professionally and contribute to an organization through technical knowledge and problem-solving.

### Portfolio Overview

For my capstone project, I selected Travlr Getaways, a full-stack web application originally developed in CS-465. The application uses the MEAN stack, which consists of MongoDB, Express, Angular, and Node.js.

I selected this artifact because it provided an opportunity to demonstrate my skills across all three enhancement categories:

- **Software Design and Engineering:** Improved application security, authentication, and code organization.
- **Algorithms and Data Structures:** Improved search, sorting, and filtering functionality.
- **Databases:** Improved schema design, data validation, indexing, and database queries.

Together, these enhancements demonstrate my ability to develop secure, reliable, and efficient software while applying the knowledge and skills I gained throughout the Computer Science program.

The following sections present my code review, original artifact, enhanced artifacts, and narratives explaining my growth as a computer science professional.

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

Travlr Getaways was originally developed during CS-465 Full Stack Development in the fall of 2026. The application includes a customer-facing travel website, an administrative interface, REST API endpoints, and a MongoDB database.

This original artifact serves as the foundation for the three enhancements completed during my Computer Science Capstone.

[Original Travlr Getaways Source Code](https://github.com/calebrj03/cs465-fullstack/tree/module7)

---

## Enhancement One: Software Design and Engineering

### Artifact Description

Travlr Getaways is a full-stack travel web application originally developed in CS-465 in the fall of 2026. The application uses MongoDB, Express, Angular, and Node.js to provide customer-facing and administrative interfaces.

### Enhancement Narrative

I selected this artifact because it demonstrates my ability to develop, maintain, and improve a full-stack application. My enhancements focused on security, reliability, and code organization.

I improved JWT authentication and authorization to protect administrative operations from unauthorized access. I also strengthened password security by increasing PBKDF2 hashing iterations from 1,000 to 600,000 while maintaining compatibility with existing accounts.

Additionally, I improved error handling, reorganized authentication middleware, and updated communication between the front end and back end.

### Reflection and Challenges

One challenge I faced was maintaining existing application functionality while implementing stronger security measures. After introducing authentication requirements, I encountered issues with administrative operations because the front end was not properly sending authentication tokens.

I resolved this issue by updating the Angular service to include authorization headers when communicating with protected API endpoints. Testing with Postman and the administrative interface helped me identify and resolve these issues.

Through this enhancement, I learned the importance of testing, maintaining backward compatibility, and considering security throughout the software development process.

### Course Outcome Alignment

- **Outcome 1 – Collaboration:** Organized and documented code to make it easier for other developers to understand and maintain.
- **Outcome 2 – Communication:** Demonstrated technical communication through my code review and written documentation.
- **Outcome 3 – Computing Solutions:** Considered the trade-offs between stronger password hashing, performance, and backward compatibility.
- **Outcome 4 – Computing Tools and Techniques:** Applied Angular, Express, Node.js, JWT, and Postman to improve application functionality.
- **Outcome 5 – Security Mindset:** Strengthened authentication, authorization, password hashing, and protection of sensitive information.

This enhancement primarily addresses Outcomes 3, 4, and 5 while partially supporting Outcomes 1 and 2. Direct team-based collaboration was not demonstrated through this individual enhancement.

### Source Code

- [Original Artifact](https://github.com/calebrj03/cs465-fullstack/tree/module7)
- [Enhanced Artifact](https://github.com/calebrj03/cs465-fullstack/tree/cs499-milestone2)

---

## Enhancement Two: Algorithms and Data Structures

### Artifact Description

For this enhancement, I continued working on Travlr Getaways, originally developed in CS-465 in the fall of 2026. My focus was improving how administrators search, sort, and filter travel packages.

### Enhancement Narrative

I selected this artifact because it provided an opportunity to apply algorithms and data structures to a practical application.

I implemented a case-insensitive search algorithm that allows administrators to find trips by name or trip code. I also added alphabetical sorting, price sorting, and maximum-price filtering.

I used separate arrays to maintain the original trip data and display the filtered results. This allowed multiple search, sorting, and filtering operations to work together without modifying the original data.

These improvements made the administrative interface more useful by allowing users to locate relevant travel packages without manually reviewing every record.

### Reflection and Challenges

One challenge involved managing multiple search, sorting, and filtering operations while preserving the original trip data.

Maintaining separate arrays allowed the application to display modified results without permanently changing the original collection. This approach also helped maintain consistency when users changed or removed filtering options.

Through this enhancement, I strengthened my understanding of linear search, array manipulation, sorting, and the trade-offs between processing efficiency and memory usage.

I also learned that selecting appropriate algorithms and data structures can improve both application functionality and the overall user experience.

### Course Outcome Alignment

- **Outcome 1 – Collaboration:** Organized the search and filtering logic to support future maintenance by other developers.
- **Outcome 2 – Communication:** Documented the purpose and functionality of the implemented algorithms.
- **Outcome 3 – Computing Solutions:** Applied searching, sorting, filtering, and array manipulation to solve a practical problem.
- **Outcome 4 – Computing Tools and Techniques:** Used JavaScript, TypeScript, and Angular to improve application usability.
- **Outcome 5 – Security Mindset:** Preserved the existing authentication structure while introducing additional functionality.

This enhancement primarily addresses Outcomes 3 and 4 while partially supporting Outcomes 1 and 2. Outcome 5 was not a primary focus of this enhancement.

### Source Code

- [Original Artifact](https://github.com/calebrj03/cs465-fullstack/tree/module7)
- [Enhanced Artifact](https://github.com/calebrj03/cs465-fullstack/tree/cs499-milestone3)

---

## Enhancement Three: Databases

### Artifact Description

For my final enhancement, I continued working on Travlr Getaways, originally developed in CS-465 in the fall of 2026. My focus was improving the MongoDB database, data integrity, and query efficiency.

### Enhancement Narrative

I selected this artifact because it provided an opportunity to improve how data is stored, validated, and retrieved within a full-stack application.

I enhanced the MongoDB schema by requiring unique trip codes, adding database indexes, and implementing automatic timestamps. I also changed the price field from a string to a number and added validation to prevent invalid or negative prices.

Additionally, I implemented database-level sorting and filtering, allowing MongoDB to process queries directly rather than relying entirely on the front end.

I also improved error handling for duplicate records, invalid data, and internal database errors. These improvements help maintain data integrity, support efficient queries, and improve application reliability.

### Reflection and Challenges

One challenge involved changing the price field from a string to a numeric data type while maintaining compatibility between the database, API, and administrative interface.

This required updating multiple components of the application so that price information could be stored, retrieved, and processed consistently.

Another consideration was determining which operations should be performed within the database rather than the front end. Moving sorting and filtering into MongoDB allowed the database to handle these operations directly.

Through this enhancement, I strengthened my understanding of MongoDB, Mongoose, database indexing, schema design, data validation, and error handling.

I also learned that database design decisions can have a significant impact on application reliability, scalability, and performance.

### Course Outcome Alignment

- **Outcome 1 – Collaboration:** Improved schema organization and error handling to support future development and maintenance.
- **Outcome 2 – Communication:** Provided clearer API error messages and documented database improvements.
- **Outcome 3 – Computing Solutions:** Applied database-level sorting, filtering, and indexing to improve data retrieval.
- **Outcome 4 – Computing Tools and Techniques:** Used MongoDB, Mongoose, Express, and REST API endpoints to implement database improvements.
- **Outcome 5 – Security Mindset:** Improved input validation, data integrity, and handling of internal database errors.

This enhancement primarily addresses Outcomes 3, 4, and 5 while partially supporting Outcomes 1 and 2. Direct team-based collaboration was not demonstrated through this individual enhancement.

### Source Code

- [Original Artifact](https://github.com/calebrj03/cs465-fullstack/tree/module7)
- [Enhanced Artifact](https://github.com/calebrj03/cs465-fullstack/tree/cs499-milestone4)

---

## Conclusion

Completing the Computer Science program and developing this ePortfolio has allowed me to demonstrate my growth in software development, algorithms, databases, and security.

Through the enhancements made to Travlr Getaways, I applied the knowledge and skills gained throughout my coursework to improve an existing application. Each enhancement provided an opportunity to solve problems, evaluate design decisions, and develop more reliable software.

I look forward to applying these skills throughout my professional career and continuing to grow as a computer science professional.

---

Caleb Johnson  
Southern New Hampshire University  
Bachelor of Science in Computer Science  
2026
