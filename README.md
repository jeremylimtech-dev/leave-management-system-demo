# Employee Leave Management System

An internal web-based system designed to manage employee leave requests, approvals, and records in a structured and centralized way.

This project demonstrates how manual leave tracking (via chat, email, or spreadsheets) can be replaced with a clear approval workflow, automated notifications, and centralized records.

---

## 🧩 The Problem

Many small to medium-sized teams still handle leave requests through:
- Chat messages or email threads
- Manual tracking in spreadsheets
- Delayed approvals and unclear statuses
- No single source of truth for leave records

This often results in:
- Lost or overlooked requests  
- Inconsistent approvals  
- Extra administrative workload for HR  

---

## 💡 The Solution

This system provides a simple internal platform where:

1. Employees submit leave requests through a web interface  
2. Managers or admins review and approve requests online  
3. Approval decisions automatically update a central Google Sheet  
4. Email notifications are sent to employees after review  

The goal is to create a lightweight but structured workflow that improves visibility, accountability, and record-keeping.

---

## 👥 User Roles

### Employee
- Submit leave requests
- View request status

### Manager
- Review and approve leave requests
- Trigger status updates

### HR
- Monitor leave records
- Maintain centralized leave data

### Admin
- Oversee system usage
- Manage approvals and records

---

## 🔁 Approval Workflow

1. Employee submits a leave request via the website  
2. Manager/Admin reviews the request on the web interface  
3. Approval or rejection is recorded  
4. The request status is updated in Google Sheets  
5. The employee receives an email notification  

This creates a clear and auditable flow without relying on manual follow-ups.

---

## ✉️ Notifications

- Email notifications are sent to employees after approval or rejection
- Email content includes:
  - Leave status
  - Leave details
  - Reviewer information

*(In-app notifications are a planned future improvement.)*

---

## 🛠️ Tech Stack

- **Frontend:** HTML, CSS, JavaScript  
- **Backend:** Google Apps Script (Web App)  
- **Database:** Google Sheets  
- **Notifications:** Email (via Apps Script)  

---

## 📸 Screenshots

Screenshots showcasing:
- Employee leave request form  
- Admin / manager approval interface  
- Leave records stored in Google Sheets  
- Sample email notification  

*(See `/screenshots` folder)*

---

## 🚀 Project Status

**Demo-only**

This project is intended as a portfolio case study and demonstration of internal system design.  
Client-specific data, branding, and credentials have been removed or anonymized.

---

## 📈 What This Project Demonstrates

- Role-based internal systems  
- Approval workflows  
- Integration between web apps and Google Sheets  
- Email notification handling  
- Real-world business logic for HR operations  

---

## 🔮 Possible Improvements

- Leave balance tracking and validation  
- In-app notifications  
- Multi-department support  
- Exportable reports (CSV / PDF)  
- Audit logs for approvals  

---

## 📌 Notes

This repository is a **sanitized portfolio version** of the system.  
It focuses on demonstrating system architecture, workflows, and problem-solving rather than production deployment.
