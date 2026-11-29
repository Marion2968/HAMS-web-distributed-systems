# Homework and Assignment Management System (HAMS) — Web Application

| Project Metadata | Details |
| :--- | :--- |
| **Project Title** | Homework and Assignment Management System (HAMS) |
| **Developer** | Kaladi Esther Marion |
| **Institution** | Gulu University |
| **Programme** | Bachelor of Information and Communication Technology |
| **Submission Date** | November 2026 |
| **Repository** | `Marion2968/HAMS-web-distributed-systems` |

---

## 1. Executive Summary

The **Homework and Assignment Management System (HAMS)** is a web-based academic management platform engineered to modernize and streamline how educational institutions assign, collect, evaluate, and monitor student coursework. Designed for both **Primary** and **Secondary** school environments, the platform bridges communication gaps among teachers, students, and parents/guardians by centralizing assignment workflows, submission tracking, grading records, and institutional announcements.

---

## 2. Problem Statement & System Objectives

### 2.1 Problem Statement
Traditional paper-based homework administration frequently results in misplaced assignments, delayed feedback, ambiguous deadline communication, and limited visibility for parents or guardians regarding student academic progress.

### 2.2 Core Objectives
* **Centralized Assignment Lifecycle:** Enable teachers to create, schedule, publish, and organize homework tasks with clear instructions and submission deadlines.
* **Role-Based User Experience:** Deliver dedicated interfaces and permissions tailored to **Teachers**, **Students**, and **Parents/Guardians**.
* **Multi-Level Academic Support:** Accommodate curriculum and class structures across both **Primary** and **Secondary** school levels.
* **Transparent Evaluation & Feedback:** Standardize assignment submission, grading, and performance feedback delivery.
* **Normalized Relational Persistence:** Store academic entities—including users, classes, assignments, submissions, grades, and announcements—within a structured MySQL relational database.

---

## 3. System Architecture & Technology Stack

HAMS follows a modular client-side Single-Page Application (SPA) architecture backed by a relational MySQL database schema.

| Layer | Technology | Role in System |
| :--- | :--- | :--- |
| **Frontend Framework** | React (Vite) | Component-based user interface and fast development/build pipeline |
| **Styling & Layout** | CSS3 | Responsive layout, dashboard views, and role-specific interface styling |
| **Database Engine** | MySQL (`school_homework_db.sql`) | Relational storage for academic records, users, and coursework data |
| **Local Server Environment** | XAMPP (Apache & phpMyAdmin) | Local database administration and SQL schema deployment |
| **Runtime & Package Manager** | Node.js & npm | Dependency resolution and local development server execution |

### 3.1 Repository Directory Structure

```text
HAMS-web-distributed-systems/
├── public/                 # Static assets served directly by Vite
├── src/                    # Application source code (components, views, styles, logic)
├── index.html              # Root HTML entry point
├── package.json            # Project metadata, dependencies, and npm scripts
├── package-lock.json       # Deterministic dependency tree lockfile
├── vite.config.js          # Vite bundler and development server configuration
├── school_homework_db.sql  # Complete MySQL database schema and initial dataset
├── .gitignore              # Version control exclusion rules
├── .oxlintrc.json          # Linter configuration rules
└── README.md               # Formal project documentation and deployment guide
```

---

## 4. Functional Modules

1. **Role-Based Dashboard & Navigation**
   Provides distinct operational views for teachers, students, and parents/guardians, ensuring each user accesses relevant academic tools and records.
2. **Academic Level Management (Primary & Secondary)**
   Organizes subjects, classes, and coursework workflows according to primary and secondary educational levels.
3. **Homework Creation & Publishing**
   Allows instructors to define assignment titles, subject areas, descriptions, target classes, and due dates.
4. **Submission & Grading Workflow**
   Enables students to submit completed assignments and review scores/remarks, while allowing teachers to evaluate submissions and record grades.
5. **Announcements & Academic Notices**
   Facilitates timely distribution of class reminders, test schedules, and general school updates.
6. **Relational Database Schema (`school_homework_db.sql`)**
   Defines structured tables, primary/foreign key constraints, and seed records to ensure referential integrity across all system entities.

---

## 5. Installation & Local Deployment Guide

Follow the procedure below to deploy the database and execute the web application locally.

### 5.1 System Prerequisites
* **Node.js** (v18.0 or later) and **npm** installed on the host machine.
* **XAMPP** (or an equivalent local MySQL/MariaDB and phpMyAdmin environment).

### 5.2 Database Configuration
1. Launch the **XAMPP Control Panel** and start both the **Apache** and **MySQL** services.
2. Navigate to **phpMyAdmin** via a web browser at `http://localhost/phpmyadmin/`.
3. Create a new database named **`school_homework_db`**.
4. Select **`school_homework_db`** from the left navigation panel, open the **Import** tab, select `school_homework_db.sql` from the root directory of this repository, and execute the import.

### 5.3 Frontend Installation & Execution
1. Download or clone this repository and extract the archive to a local directory.
2. Open a terminal (Command Prompt, PowerShell, or Bash) inside the root project folder containing `package.json`.
3. Install all required Node.js dependencies:
   ```bash
   npm install
   ```
   > **Note for Windows PowerShell Users:** If script execution policies restrict `npm`, execute `npm.cmd install` instead.
4. Start the local Vite development server:
   ```bash
   npm run dev
   ```
   > **Note for Windows PowerShell Users:** If script execution policies restrict `npm`, execute `npm.cmd run dev` instead.
5. Open the local server URL displayed in the terminal (default: `http://localhost:5173/`) in any modern web browser.

---

## 6. Verification & Quality Assurance

Prior to submission, this repository was independently validated from a clean archive download (`Download ZIP`) into an isolated directory:
* **Dependency Integrity:** `npm install` resolved and installed all required packages cleanly from `package.json` and `package-lock.json`.
* **Runtime Execution:** `npm run dev` compiled and served the React application without missing asset paths (`src/` or `public/`) or runtime console errors.
* **Database Portability:** `school_homework_db.sql` imported cleanly into MySQL via phpMyAdmin without syntax or constraint errors.
