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
