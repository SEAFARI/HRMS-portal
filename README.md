# 🕒 HRMS Attendance & Payroll Portal

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://hrms-app-nx7pwnxgx8x6ctibsue9yr.streamlit.app/)
![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/Database-Supabase%20PostgreSQL-3ECF8E?logo=supabase&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow)

A full-stack, role-based Human Resource Management System (HRMS) built with **Streamlit** and backed by **Supabase (PostgreSQL)** for attendance tracking, leave approvals, and billable-hour payroll. By combining atomic database transactions, PDF reporting, and Groq/LangChain summaries, this portal gives employees and HR teams a clear operational workspace with zero spreadsheet guesswork.

---

## 🚀 Live Demo

Experience the live application here: **[HRMS Attendance & Payroll Portal](https://hrms-app-nx7pwnxgx8x6ctibsue9yr.streamlit.app/)**

---

## ✨ Features

### Employee Dashboard
* **Live Attendance & Break Tracking:** Clock in, start/end breaks, and clock out with automatic calculation of `total_billable_hours`.
* **Leave Management:** Submit new leave requests with date-range validation and track status (`Approved`, `Rejected`, `Pending`).
* **Personal History:** View past shift logs and leave records in real time.

### HR Dashboard
* **Leave Approvals:** Review, approve, or reject employee leave requests using atomic database transactions.
* **Payroll Calculation:** Compute employee earnings from logged billable hours and individual hourly rates.
* **Monthly PDF Reports:** Export monthly attendance and payroll reports with charts using `fpdf2` and `matplotlib`.
* **AI HR Assistant:** Generate automated attendance and payroll summaries using **Groq** and **LangChain**.

### Security & Architecture
* **Role-Based Access Control (RBAC):** Session-state authentication separating `HR` and `Employee` views.
* **SQL Injection Protection:** Parameterized SQL queries via **SQLAlchemy**.

---

## 🧪 How to Test the App

Log in on the [live Streamlit app](https://hrms-app-nx7pwnxgx8x6ctibsue9yr.streamlit.app/) using the demo credentials below (or match them to your seeded `users` table rows):

| Role | Username | Password | User ID | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Employee** | `user` | `user123` | `2` | Pre-loaded with June 2026 shifts & leaves |
| **HR Admin** | `hr` | `hr123` | `1` | Access to leave approvals, payroll, PDFs & AI summary |

### Example Test Walkthrough
1. **Employee Actions (`user_id = 2`):**
   * Use **Clock In**, **Break Start / Break End**, and **Clock Out** to test live shift logging and billable-hour updates.
   * Submit a test leave request (for example, `2026-07-01` to `2026-07-03`).
2. **HR Actions (`June 2026`, `user_id = 2`):**
   * Inspect **June 2026** attendance for `user_id = 2`: **13 shifts** (`2026-06-01` to `2026-06-17`) totalling **98.76 billable hours** (including a shift with break timestamps on `2026-06-17`).
   * Check existing **June 2026** leave records for `user_id = 2`: `2026-06-18` to `2026-06-22` (`Approved`, 5 days), `2026-06-19` to `2026-06-21` (`Approved`, 3 days), and `2026-06-25` to `2026-06-29` (`Rejected`, 5 days).
   * Approve or reject the new test leave request, generate the **June 2026** PDF report, and run the AI summary assistant.

---

## 🗄️ Database Schema

1. **`users`**: `id` (`int4`, PK), `username` (`text`), `password` (`text`), `full_name` (`text`), `role` (`text` — `HR` or `Employee`), `hourly_rate` (`numeric`).
2. **`attendance`**: `id` (`int4`, PK), `user_id` (`int4`, FK → `users.id`), `date` (`date`), `clock_in` (`timestamptz`), `break_start` (`timestamptz`), `break_end` (`timestamptz`), `clock_out` (`timestamptz`), `total_billable_hours` (`numeric`).
3. **`leave_requests`**: `id` (`int4`, PK), `user_id` (`int4`, FK → `users.id`), `start_date` (`date`), `end_date` (`date`), `total_days` (`int4`), `status` (`text` — `Pending`, `Approved`, `Rejected`).[cite: 1, 2]

---

## 🛠️ Tech Stack

* **Frontend & Routing:** Streamlit (Multi-page app with Session State)
* **Database & ORM:** Supabase (PostgreSQL), SQLAlchemy
* **AI Summary Assistant:** LangChain, Groq (`langchain-groq`)
* **Reporting & Visualisation:** `fpdf2`, Matplotlib, Pandas

---

## 📁 Project Structure

```text
HRMS-portal/
├── app.py                  # Entry point & login authentication
├── pages/                  # Role-gated Streamlit pages (Employee & HR dashboards)
├── requirements.txt        # Python dependencies
└── README.md
```

---

## ⚙️ Local Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/SEAFARI/HRMS-portal.git](https://github.com/SEAFARI/HRMS-portal.git)
   cd HRMS-portal
   ```

2. **Create a virtual environment and install dependencies:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Add Streamlit secrets:**
   Create `.streamlit/secrets.toml` in the project root:
   ```toml
   DATABASE_URL = "postgresql://postgres:<password>@<host>:5432/postgres"
   GROQ_API_KEY = "your_groq_api_key"
   ```

4. **Run the app:**
   ```bash
   streamlit run app.py
   ```
