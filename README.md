# CS-255
Welcome to CS-255 final project Repo
# DriverPass - Driving School Management System

![System Status](https://img.shields.io/badge/Status-Design%20Phase-blue) ![Platform](https://img.shields.io/badge/Platform-Web%20%7C%20Mobile-green) ![Architecture](https://img.shields.io/badge/Architecture-UML-orange)

**DriverPass** is a comprehensive system design project for a modern driving school management application. It streamlines the interaction between students, instructors, and administrators, facilitating real-time scheduling, secure payments, and progress tracking.

---

## 📖 Project Overview

This repository contains the **System Design Document** and architectural models for the DriverPass application. The system is designed to solve common logistical challenges in driving schools, such as double-booking, manual payment tracking, and lost student records.

**Key Features:**
* **Student Portal:** Users can browse packages, view instructor availability, and book lessons in real-time.
* **Instructor Dashboard:** Tablet-compatible interface for instructors to view schedules and log test results in the field.
* **Secure Payments:** Integration with third-party merchants (CCMerchant) to ensure no booking is confirmed without payment verification.
* **Admin Management:** Role-based access for managing users, generating reports, and overseeing operations.

---

## 🏗 System Architecture

The project utilizes standard **UML (Unified Modeling Language)** to define the system's structure and behavior.

### 1. Use Case Diagram
* **Scope:** Defines interactions between Customers, Drivers, Administrators, and the Payment Gateway.
* **Highlights:**
    * `<<include>>` relationship between *Purchase Package* and *Process Payment* to enforce financial compliance.
    * `<<extend>>` relationship for *Verify DMV Document* to handle conditional validation logic.

### 2. Activity Diagrams
* **Schedule Driving Lesson:** Detailed logic flow using swimlanes to separate Student actions from System validation. Features decision nodes to prevent double-booking.
* **Take Online Practice Test:** Workflow for students to complete assessments with automated scoring and dashboard updates.

### 3. Sequence Diagram
* **Booking Workflow:** Visualizes the API calls and database interactions required to secure a lesson slot, including the "happy path" and error handling for failed payments.

### 4. Class Diagram
* **Data Model:** Defines the relationships (1..*) between entities like `Customer`, `Appointment`, `Schedule`, and `Vehicle`.
* **Inheritance:** Utilizes a `User` superclass extended by `Customer`, `Driver`, and `Administrator`.

---

## 🛠 Technical Requirements

The system is designed with the following infrastructure in mind:

* **Frontend:** Web/Mobile Interface (HTML5/React) accessible via Desktop and Smartphones.
* **Backend:** Application Server handling business logic (Java/Spring Boot or Python/Django).
* **Database:** Relational Database (MySQL/PostgreSQL) strictly enforcing referential integrity.
* **Security:**
    * **SSL/TLS Encryption** for all data in transit.
    * **Role-Based Access Control (RBAC)** for sensitive administrative functions.
* **Hardware:** Requires mobile tablets (iPad/Android) for instructors.

---

## 📂 Repository Contents

* `CS_255_System_Design_Final.docx` - Full System Design Document including all UML models.
* `CS_255_Client_Presentation.pptx` - Executive summary presentation for stakeholders.
* `/diagrams` - Source files and images for Use Case, Activity, Sequence, and Class diagrams.

---

## 🚀 Future Improvements

* **Offline Mode:** Developing a local caching
