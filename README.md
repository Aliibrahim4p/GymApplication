# NFA021 – Gym Management Web Application

## Introduction
This project was developed as part of the **NFA021 course**.  
It is a **fully responsive, web-based gym management system** designed to support gym operations through **role-based interfaces** for **administrators, trainers, and clients**.

The system enables **gym scheduling, personal training management, trainer–client interaction, workout sharing, and an integrated e-commerce store** for supplements and equipment.  
It was implemented using **PHP, JavaScript, HTML, and CSS**, with **AJAX** for asynchronous interactions and **PHPMailer** for automated email communication.

This application was developed as a **first-year web development academic project**, emphasizing foundational full-stack concepts such as server-side programming, role-based system architecture, responsive user interface design, and practical validation logic.  
The system incorporates **basic, non-production security measures only**; advanced security features (including encryption, hardened authentication, and penetration resistance) were **outside the scope of this academic work**.



---

## Technology Stack

- **Backend:** PHP  
- **Frontend:** HTML, CSS, JavaScript  
- **Asynchronous Communication:** AJAX  
- **Email Service:** PHPMailer  
- **Architecture:** Modular, role-based system  
- **Responsiveness:** Fully responsive (desktop, tablet, mobile)

---

## User Roles and Access Control

### Administrator
Administrators have **full system access**, including:
- User management
- Schedule management
- Store and order management
- System monitoring and logging

### Trainer
Trainers have controlled access limited to:
- Their schedules
- Their ratings
- Workout content management

### Client
Clients can:
- Create accounts
- View schedules
- Book sessions
- Purchase products
- View trainers and workouts

---

## Core Features

- Role-based authentication and authorization  
- Public gym scheduling for all members  
- Personal training (PT) session management  
- Trainer availability and day-off handling  
- Workout sharing platform  
- Integrated online store  
- Order and delivery management  
- Rating and review system  
- Admin activity logging  
- Fully responsive user interface  

---

## Application Functionalities – System Overview

### 1. User Management

#### Account Creation
- Anyone can create a **client account**
- All **trainer accounts must be created by an administrator**
- Administrators can:
  - Add users
  - Search users
  - Assign balances to users

---

### 2. Gym Scheduling System

#### Public Schedule
- Shared gym schedule visible to all members
- Fully manageable by administrators

#### Personal Training Sessions
- Trainers manage their own PT schedules
- Clients can book available sessions

**Constraints and Rules:**
- Fully booked sessions cannot accept new bookings
- Trainers cannot be booked if unavailable
- Trainers may take a day off **only if**:
  - There are no sessions scheduled for that day, **or**
  - The sessions are empty
- Administrators can override and edit all schedules when required

---

### 3. Trainer Management

- Trainers can:
  - View their schedules
  - View client ratings
  - Upload workout routines
- Each trainer has:
  - A public rating system
  - Associated training categories

---

### 4. Workout Sharing Platform

- Trainers upload workouts
- Workouts are organized by categories (e.g., strength, cardio, flexibility)
- Clients can browse workouts by category
- Enhances trainer–client engagement

---

### 5. Store and Product Management

#### Store Features
- Online store for:
  - Supplements
  - Gym equipment
- Products include:
  - Price
  - Available quantity
  - Training-related information

#### Validation
- Orders are blocked when product quantity is insufficient
- Stock levels update automatically after each purchase

---

### 6. Order and Delivery Management

- Administrators manage the full order lifecycle:
  - Assign orders
  - Mark as delivered
  - Finalize orders
- Orders can be assigned to a delivery company
- **PHPMailer** is used to notify delivery services via email

---

### 7. Ratings System

- Trainers can be rated by clients
- Products can also receive ratings
- Ratings are publicly visible

---

### 8. CRUD Operations

Administrators can perform full **CRUD (Create, Read, Update, Delete)** operations on:
- Users
- Trainers
- Products
- Schedules
- Orders
- Workouts

---

### 9. Search and Administration Tools

- Search users by different criteria
- Edit any schedule when needed
- Full administrative control over system data

---

### 10. Logging System

- Logs track:
  - Administrative changes
  - Schedule modifications
  - Order status updates
- Ensures accountability and traceability

---

## Validation and Edge Case Handling

| Scenario | Handling |
|--------|----------|
| Fully booked session | ❌ Rejected |
| Trainer unavailable | ❌ Rejected |
| Trainer day off with active sessions | ❌ Rejected |
| Trainer day off with empty schedule | ✅ Allowed |
| Insufficient product quantity | ❌ Rejected |
| Admin schedule override | ✅ Allowed |
| Duplicate accounts | ❌ Restricted |

---



## Security and System Design

- Role-based access control
- Server-side validation using PHP
- Secure email handling with PHPMailer
- Controlled administrative privileges

---

## Conclusion

This Gym Management Web Application demonstrates:
- Advanced role-based system design
- Complex scheduling and validation logic
- Integrated e-commerce functionality
- Scalable and maintainable architecture

The system is extensible and suitable for real-world gym operations.
