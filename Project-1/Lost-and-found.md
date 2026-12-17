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
###  Lost & Found Management Module (Backend/items.py)
  - Post Item: Authenticated students can report a Lost or Found item with item name, campus location, description, and a validated 10-digit mobile number.
  - Search & Filter: Real-time filtering by status (All, Lost, Found) and keyword search by item name or location.
  - Direct Contact & Resolution: Each item card includes Call Now (tel:) and WhatsApp (https://wa.me) buttons, plus a Mark Resolved button to remove claimed items.
## Testing & Validation Summary
  - Unregistered Login Redirect: Entered a non-existent Gmail and password on the login page -> System automatically redirected to the Student Registration page (Passed).
  - Alphanumeric Student ID Validation: Entered special characters (e.g., 24CS@1) during registration -> System blocked submission and displayed an alphanumeric error message (Passed).
  - Gmail Domain Verification: Entered a non-Gmail address (e.g., student@yahoo.com) -> System rejected the input and enforced @gmail.com (Passed).
  - Password Policy Verification: Entered a weak password (12345) -> System blocked registration and required 6+ alphanumeric characters with letters and numbers (Passed).
  - Valid Student Registration: Submitted valid student details -> Account saved cleanly into users.json and redirected to the Login page (Passed).
  - Forgot Password Flow: Entered registered Gmail, matching Student ID, and a valid new password -> Password updated in users.json and redirected to Login (Passed).
  - 10-Digit Phone Validation: Entered an incomplete mobile number while posting an item -> System blocked the post until a valid 10-digit number was provided (Passed).
  - Search, Filter & Resolution: Posted Lost and Found items, searched by keyword, filtered by status, and clicked Mark Resolved -> Items filtered accurately and removed cleanly from items.json (Passed).
  - One-Click Call & WhatsApp Links: Clicked Call Now and WhatsApp buttons on an item card -> Opened the phone dialer and pre-filled WhatsApp chat with the poster's number (Passed).
##  Limitations & Future Scope
  - Current Limitation: On Streamlit Community Cloud's free tier, local JSON files (users.json and items.json) reset whenever the container restarts after inactivity.
  - Future Enhancements:
  - 1. Cloud Database Integration: Migrate JSON storage to Firebase, Supabase, or Google Sheets for permanent data persistence.
  - 2. Image Uploads: Allow students to upload photos of lost and found belongings.
  - 3. Automated Notifications: Send email alerts when a newly posted Found item matches a user's Lost item keywords.
## Conclusion 
  - The College Lost & Found Portal successfully demonstrates how a pure Python stack can solve an everyday campus problem.
  - By combining strict backend input validation, modular code design, one-click mobile communication, and cloud deployment on Streamlit Community Cloud, the platform provides students with an accessible, fast, and reliable way to recover lost belongings.
