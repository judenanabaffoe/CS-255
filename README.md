# System Analysis and Design Portfolio: DriverPass

**Author:** Jude Nana Baffoe

## Project Overview
This repository contains the system analysis and design artifacts for **DriverPass**, a software project designed to modernize the operations of a driver education company. The documents included demonstrate the transition from identifying business needs to designing a technical solution using UML modeling and requirements gathering.

### Included Documents
* **Project One:** [Business Requirements Document (BRD)](./CS%20255%20Business%20Requirements%20Document%20-%20Nana.docx)
* **Project Two:** [System Design Document (SDD)](./CS%20255%20System%20Design%20Final%20Nana%20Baffoe.docx)

---

## Reflection

### 1. Project Summary
**Briefly summarize the DriverPass project. Who was the client? What type of system did they want you to design?**

[cite_start]The client for this project was **DriverPass**, a company initiated by Liam and supported by IT officer Ian[cite: 15]. [cite_start]They faced a problem where many people were failing DMV driving tests due to inadequate preparation[cite: 22]. [cite_start]To solve this, they requested a robust, web/cloud-based system accessible from PCs and mobile devices[cite: 18].

The system design focused on three main components:
* [cite_start]**Online Education:** Comprehensive classes and updated practice exams[cite: 24, 25].
* [cite_start]**Scheduling Management:** A system for customers to book on-the-road training and for instructors (drivers) to view their schedules via tablets[cite: 26, 27, 156].
* [cite_start]**Administration:** Tools for user management, security roles, and reporting[cite: 29, 31].

### 2. Success Analysis
**What did you do particularly well?**

I believe I excelled in the **System Design** phase (Project Two), specifically in the creation of the **UML Sequence and Activity Diagrams**.
* [cite_start]In the Sequence Diagram, I successfully mapped out the complex logic of checking slot availability, verifying payments with the "CCMerchant," and updating the schedule database in a single coherent flow[cite: 128].
* [cite_start]In the Class Diagram, I clearly defined the relationships between the `Customer`, `Cart`, `Package`, and `CCMerchant` classes to ensure data integrity[cite: 129, 161].
* [cite_start]I also ensured the **Nonfunctional Requirements** in the BRD were robust, specifically addressing security needs like brute-force protection and SSL/TLS encryption for data exchange[cite: 76, 170].

### 3. Areas for Improvement
**If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?**

If I were to revise these documents, I would narrow down the **Technical Requirements** section of the System Design Document. [cite_start]Currently, the document suggests multiple options for the backend framework (Java Spring Boot, Python Django, or C# .NET)[cite: 163].
To improve this, I would select a single specific technology stack (e.g., the MERN stack or .NET Core) and write the specifications based strictly on that choice. This would make the hardware requirements and server configurations more precise rather than keeping them broad for flexibility.

### 4. User-Centric Design
**How did you interpret the user’s needs and implement them into your system design? Why is it so important to consider the user’s needs when designing?**

[cite_start]I interpreted the user needs by analyzing the specific "actors" defined in my Use Case Diagram[cite: 126].
* [cite_start]**For Instructors:** I recognized they are mobile workers, so I specified requirements for "Driver/Employee Tablets" with cellular connectivity so they can update records from the vehicle[cite: 156].
* [cite_start]**For Administrators:** I realized they need oversight, so I included specific Use Cases for "Generate Reports" and "Manage Users" to handle security and tracking[cite: 136, 139].

It is critical to consider these needs because a system is only successful if it fits the user's workflow. If the system required instructors to return to the office to input grades on a desktop, it would have failed to solve the client's efficiency problems.

### 5. Future Methodology
**How do you approach designing software? What techniques or strategies would you use in the future to analyze and design a system?**

My approach to software design is structured and data-driven. [cite_start]I start by identifying the core "Problem to Solve" [cite: 22] before moving to technical solutions.
[cite_start]In future projects, I would continue to use **CASE tools** like Lucidchart or Draw.io, as they were essential for visualizing the Gantt charts and UML diagrams[cite: 121, 175]. However, I would likely adopt an **Agile/Scrum methodology** earlier in the process. [cite_start]While the Gantt chart in this project followed a linear timeline[cite: 121], breaking the development into smaller "sprints" would allow for faster feedback on critical features like the scheduling algorithm or payment integration.
