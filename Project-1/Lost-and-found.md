# Lost and Found 
##  Abstract 
  - Every day across college campuses, students misplace personal belongings such as ID cards, calculators, water bottles, books, and electronics.
  -  Currently, reporting and recovering these items relies on informal channels like class WhatsApp groups, word of mouth, or physical notice boards, which often leads to missed messages and unrecovered items.
  - This project presents a centralized, 100% Python-based College Lost & Found Web Portal built using Streamlit and modular backend scripts.
  - The system restricts access to verified students, validates user data at the backend, allows real-time posting, searching, and filtering of Lost and Found items, and integrates one-click Call and WhatsApp communication for rapid item recovery.
##  Problem Statement
  - Fragmented Communication: Lost and found alerts are scattered across multiple department and hostel chat groups.
  - Lack of Searchability: Important messages quickly get buried in active chats, making it hard to check if an item was already found.
  - Unverified Posts: Open notice boards lack student verification and structured contact details.
  - Delayed Contact: Students must manually note down phone numbers or emails before reaching out to the poster.
## Objectives
  - To develop a unified, user-friendly web portal dedicated to reporting lost and found items on campus.
  - To implement strict backend validation (type checking, alphanumeric IDs, Gmail verification, department checks, and 10-digit mobile validation).
  - To provide a seamless authentication flow (Login, Registration, and Forgot Password).
  - To enable fast item discovery using keyword search and status filters (All, Lost, Found).
  - To simplify communication with one-click Call Now and pre-filled WhatsApp links.
## Technology Stack
  - Programming Language: Python 3
  - Frontend Framework: Streamlit (interactive UI, forms, layouts, and st.session_state routing)
  - Backend Modules:
  - json — Lightweight key-value storage (users.json and items.json)
  - os & sys — Cross-platform file path resolution and module linking
  - re — Regular expression enforcement for alphanumeric passwords
  - urllib.parse — Safe URL encoding for pre-filled WhatsApp messages
  - Version Control & Hosting: GitHub & Streamlit Community Cloud.
## Key Modules & Workflow
###  Authentication & Verification Module (Backend/auth.py)
  - Student Login (Default Page): Verifies email and password against users.json. If credentials are valid, the student is redirected to the Home Page; if unregistered or invalid, the system automatically redirects them to the Registration Page.
  - Student Registration: Validates all fields before storing data:
  - Type Checking: Confirms all inputs are valid strings.
  - Alphanumeric Check: Ensures Student IDs contain only letters and numbers.
  - Gmail Verification: Restricts signups to @gmail.com addresses.
  - Department Validation: Verifies selection against approved college departments.
  - Password Policy: Requires at least 6 characters containing both letters and numbers.
  - Forgot Password: Allows students to reset their password securely by verifying their registered Gmail and Student ID.
