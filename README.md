# 🕒 HRMS Attendance & Payroll Portal

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://hrms-app-nx7pwnxgx8x6ctibsue9yr.streamlit.app/)

![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/Database-Supabase%20PostgreSQL-3ECF8E?logo=supabase&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow)

A full-stack, role-based Human Resource Management System (HRMS) built with **Streamlit** and backed by **Supabase (PostgreSQL)** for attendance tracking, leave approvals, and billable-hour payroll.

By combining database transactions, PDF reporting, and Groq/LangChain summaries, this portal provides employees and HR teams with a centralized workspace for managing attendance, leave requests, and payroll operations.

---

## 🚀 Live Demo

Experience the live application here:

**[HRMS Attendance & Payroll Portal](https://hrms-app-nx7pwnxgx8x6ctibsue9yr.streamlit.app/)**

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

* **Role-Based Access Control (RBAC):** Session-state authentication separating HR and Employee views.
* **SQL Injection Protection:** Parameterized SQL queries via SQLAlchemy.
* **Cloud Database:** Supabase PostgreSQL integration for persistent data storage.
* **Session Management:** Streamlit session state for maintaining authenticated user sessions.

---

## 🧪 How to Test the App

You can explore the live application using the following demo accounts, which are already configured in the Supabase `users` table.

### Demo Login Credentials

| Role | Username | Password | User ID | Name |
| :--- | :--- | :--- | :--- | :--- |
| **HR Admin** | `hr_admin` | `password123` | `1` | Abhay Sharma |
| **Employee** | `emp_saksham` | `password123` | `2` | Saksham Kumar |

**Note:** These are shared demo credentials intended for testing the HRMS application.

### Example Test Walkthrough

**1. Employee Actions (`user_id = 2`)**

Log in using:

- Username: `emp_saksham`
- Password: `password123`

Then:

* Use **Clock In**, **Break Start / Break End**, and **Clock Out** to test live shift logging and billable-hour updates.
* Submit a test leave request (for example, `2026-07-01` to `2026-07-03`).
* View personal attendance history and leave records.

**2. HR Actions (`user_id = 1`)**

Log in using:

- Username: `hr_admin`
- Password: `password123`

Then:

* Review employee leave requests.
* Approve or reject pending leave requests.
* Calculate employee payroll based on logged billable hours and hourly rates.
* Generate monthly PDF attendance and payroll reports.
* Run the AI HR Assistant to generate attendance and payroll summaries.

---

## 🗄️ Database Schema

The application uses Supabase PostgreSQL with the following tables:

1. **`users`**
   * `id` (`int4`, Primary Key)
   * `username` (`text`)
   * `password` (`text`)
   * `full_name` (`text`)
   * `role` (`text` — `HR` or `Employee`)
   * `hourly_rate` (`numeric`)

2. **`attendance`**
   * `id` (`int4`, Primary Key)
   * `user_id` (`int4`, Foreign Key → `users.id`)
   * `date` (`date`)
   * `clock_in` (`timestamptz`)
   * `break_start` (`timestamptz`)
   * `break_end` (`timestamptz`)
   * `clock_out` (`timestamptz`)
   * `total_billable_hours` (`numeric`)

3. **`leave_requests`**
   * `id` (`int4`, Primary Key)
   * `user_id` (`int4`, Foreign Key → `users.id`)
   * `start_date` (`date`)
   * `end_date` (`date`)
   * `total_days` (`int4`)
   * `status` (`text` — `Pending`, `Approved`, `Rejected`)

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Frontend & Routing | Streamlit |
| Programming Language | Python |
| Database | Supabase PostgreSQL |
| Database Connectivity | SQLAlchemy |
| AI Summary Assistant | LangChain, Groq (`langchain-groq`) |
| Data Processing | Pandas |
| PDF Reporting | `fpdf2` |
| Data Visualization | Matplotlib |
| Deployment | Streamlit Community Cloud |
| Version Control | Git & GitHub |

---

## 📁 Project Structure

```text
HRMS-portal/
│
├── app.py                  # Entry point & login authentication
│
├── pages/
│   ├── Employee_Dashboard.py
│   ├── HR_Dashboard.py
│   └── HR_AI_assistant.py
│
├── .streamlit/
│   └── secrets.toml        # Database and API credentials
│
├── requirements.txt        # Python dependencies
│
└── README.md
```

---

## ⚙️ Local Setup

### 1. Clone the Repository

```bash
git clone https://github.com/SEAFARI/HRMS-portal.git

cd HRMS-portal
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Streamlit Secrets

Create a `.streamlit/secrets.toml` file in the project root:

```toml
DATABASE_URL = "postgresql://postgres:<password>@<host>:5432/postgres"

GROQ_API_KEY = "your_groq_api_key"
```

Replace the placeholders with your actual Supabase database credentials and Groq API key.

**Important:** Never commit `secrets.toml` or expose database credentials in your GitHub repository.

### 5. Run the Application

```bash
streamlit run app.py
```

The application will be available at:

`http://localhost:8501`

---

## ☁️ Deployment

This application is deployed using **Streamlit Community Cloud**.

To deploy your own instance:

1. Fork or clone the GitHub repository.
2. Connect your GitHub repository to [Streamlit Community Cloud](https://share.streamlit.io/).
3. Select `app.py` as the main application file.
4. Configure the required secrets in the Streamlit Cloud settings.
5. Deploy the application.

---

## 🔐 Security Notes

* Database credentials and API keys are stored using Streamlit Secrets.
* SQL queries use parameterized inputs to help prevent SQL injection.
* Role-based access control separates HR and Employee dashboards.
* Demo login credentials are provided for testing purposes.

---

## 📄 License

This project is licensed under the MIT License.

---
