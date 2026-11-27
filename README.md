# XYZ - Guru Ghasidas Vishwavidyalaya (A Central University)

An authentic, highly secure academic resource web portal built with **PHP** and **MySQL (XAMPP)** for students and faculty across all **11 Schools of Studies** at **Guru Ghasidas Vishwavidyalaya (GGU), Bilaspur, Chhattisgarh**.

Students can easily filter, view, and download **Previous Year Question Papers (PYQs)** and **Faculty Lecture Notes** by School, Department, and Semester.

---

## 🏛️ All 11 Schools of Studies & Official Portals

1. **[School of Studies of Engineering and Technology](https://ggu.ac.in/sos-ent/departments)**: CSE, IT, ECE, EE, ME, CE, Chemical, Industrial & Production.
2. **[School of Studies of Arts](https://ggu.ac.in/sos-of-arts/departments)**: English, Hindi, Journalism & Mass Communication, Library Science.
3. **[School of Studies of Life Science](https://ggu.ac.in/sos-ls/departments)**: Anthropology & Tribal Development, Botany, Zoology.
4. **[School of Studies of Social Science](https://ggu.ac.in/sos-ss/departments)**: Economics, History, Political Science & Public Admin, Social Work.
5. **[School of Studies of Mathematical and Computational Science](https://ggu.ac.in/sos-mcs/departments)**: Computer Science & IT (CSIT), Mathematics.
6. **[School of Studies of Natural Resources](https://ggu.ac.in/sos-nr/departments)**: Forestry, Wildlife & Env Sciences, Pharmacy.
7. **[School of Studies of Physical Science](https://ggu.ac.in/sos-physci/departments)**: Chemistry, Pure & Applied Physics.
8. **[School of Studies of Commerce and Management](https://ggu.ac.in/sos-cnm/departments)**: Commerce, Management Studies.
9. **[School of Studies of Law](https://ggu.ac.in/sos-law/departments)**: Department of Law.
10. **[School of Studies of Education](https://ggu.ac.in/sos-education/departments)**: Education, Physical Education.
11. **[School of Studies of Interdisciplinary Education and Research](https://ggu.ac.in/sos-ier/departments)**: Biotechnology, Rural Technology, Forensic Science.

---

## 👥 User Roles & Multi-Department Authorization

### 1. Invisible Super Admin (`/auth/super_login.php`)
- **Multi-Department & Multi-School Admin Delegation**:
  - Super Admin can create Department Admins and grant them upload permissions for **single or multiple departments across any of the 11 schools**.
  - Interactive creation modal features quick "Select All in this School" buttons and granular checkboxes for each department.
  - Can edit existing admin permissions dynamically.
  - Can reset or change passwords for any Department Admin.
  - Can upload or manage materials for **any** department across the entire university.
  - Can customize the Super Admin public contact details (Phone, Email, Office, Bio) shown on the homepage.
  - Forensic Security & Audit Logs viewer.

### 2. Faculty / Department Admin (`/auth/login.php`)
- **Strict BOLA Enforcement across Multiple Assigned Departments**:
  - Admins can upload PYQs and Notes **only** to the specific departments granted to them.
  - In the upload form, the target department dropdown automatically groups all their authorized departments by school.
  - Backend strictly rejects and logs any attempt to upload to or modify materials belonging to foreign departments (HTTP 403 Forbidden).
  - Can filter their dashboard and archive across all their assigned departments.

### 3. Students / Public (`/index.php`)
- **2-Level Interactive Filtering**:
  - Select School: Choose from any of the 11 GGU Schools of Studies (or "All Schools"). Includes external links to official GGU department pages.
  - Select Department: Dynamically displays the departments belonging to the selected school.
  - Select Semester: Semesters 1 through 8.
  - Category & Live Search: PYQs vs Notes vs All, search by subject or course code.
  - Instant PDF modal previewer and safe download stream.
  - Contact Us section with verified Super Admin credentials.

---

## 🛡️ Implementation of the 10 Strict Security Rules

| # | Security Rule | Implementation in XYZ |
|---|---|---|
| **1** | **SQL Injection Prevention** | 100% PDO prepared statements with parameter binding. `PDO::ATTR_EMULATE_PREPARES => false`. Zero string concatenation. |
| **2** | **Block Cross-Site Scripting (XSS)** | `Security::e()` escapes all outputs with `ENT_QUOTES \| ENT_HTML5, 'UTF-8'`. Strict Content Security Policy (CSP), `X-XSS-Protection`, and `X-Content-Type-Options: nosniff`. |
| **3** | **CSRF Protection** | Cryptographically secure tokens (`random_bytes(32)`), verified via timing-attack safe `hash_equals()`. Enforced on all mutations and uploads. |
| **4** | **Validate File Uploads** | Strict magic byte verification (`finfo_file`), extension whitelist (`pdf, png, jpg`), execution prevention in `uploads/.htaccess` (`php_flag engine off`), and random hashed filenames. |
| **5** | **Fix Broken Object Level Authorization (BOLA)** | Multi-department access verified on backend via session and `admin_department_access` junction table. Parameter tampering is blocked with HTTP 403. |
| **6** | **Rate Limiting** | Database-backed brute-force limiter blocks IPs/usernames after 5 failed attempts for 15 minutes. |
| **7** | **Secure Sessions & Secrets** | `session.cookie_httponly = 1`, `session.cookie_samesite = 'Strict'`, `session.use_strict_mode = 1`, and `session_regenerate_id(true)` upon authentication. |
| **8** | **Server-Side API Keys** | All database credentials, secrets, and cryptographic keys are kept server-side in PHP files shielded by `.htaccess`. |
| **9** | **Secure Password Hashing** | Native `password_hash($pass, PASSWORD_BCRYPT, ['cost' => 12])` with `password_verify()`. |
| **10**| **Anti-AI Tropes & Loophole Pentest** | Bespoke academic navy & gold design. Includes an automated red-team test suite (`tests/security_pentest.php`) with 20 passing security assertions. |

---

## 🔐 Modern Two-Way Email Authentication (.env Powered)

For all Administrators (Super Admin & Faculty Admins), logins are verified by **Email** using two distinct methods:

1. **Way 1: 6-Digit Email OTP**:
   - Administrator enters their registered email (e.g., `ratanpatel3457@gmail.com`).
   - The system checks authorization, rate limits spam requests, and sends a 6-digit OTP code to their inbox.
   - Timing-safe verification (`hash_equals`) ensures defense against side-channel timing attacks.
   - Automatically directs Super Admin to `/superadmin/` and Faculty Admins to `/admin/`.
   - Real-world 6-digit verification codes are delivered directly to the inbox via STARTTLS Gmail SMTP.

2. **Way 2: Google Identity Verification (Client ID & Secret)**:
   - One-click "Sign in with Google" button.
   - Google verified token is evaluated against `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` configured in `.env`.
   - If the verified email matches `SUPER_ADMIN_EMAIL` (`ratanpatel3457@gmail.com`), the user enters the Master Console.
   - If the verified email belongs to an active Faculty Admin, they enter the Department Admin dashboard.
   - Unauthorized Google accounts are strictly rejected with HTTP 403.

---

## ⚙️ Environment Configuration (`.env`)

All critical application secrets, database credentials, Google OAuth keys, and administrative emails are now securely stored in `.env`. Direct web access to `.env` is blocked by Apache `.htaccess`.

```env
# Application Environment (production)
APP_ENV=production
APP_SECRET_KEY=ggu_sos_et_exam_buddy_secure_secret_key_2024_@#!

# Super Administrator Email (Master Controller)
# You can change this variable anytime to update the Super Admin email address.
SUPER_ADMIN_EMAIL=ratanpatel3457@gmail.com

# Database Connection (MySQL / MariaDB on XAMPP)
DB_HOST=127.0.0.1
DB_PORT=3306
DB_NAME=exam_buddy
DB_USER=root
DB_PASS=

# Google Authentication Credentials (Google Identity Services / OAuth 2.0)
GOOGLE_CLIENT_ID=YOUR_GOOGLE_CLIENT_ID.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=YOUR_GOOGLE_CLIENT_SECRET_SERVER_ONLY
```

---

## 🚀 Setup & Launch with XAMPP

1. **Start Apache & MySQL in XAMPP Control Panel**.
2. **Open your browser** and navigate to:
   ```
   http://localhost/Exam%20buddy/
   ```

### Administrative Login:

#### 1. Master Command Console (Super Admin):
- **URL**: `http://localhost/Exam%20buddy/auth/super_login.php` (or `/auth/login.php`)
- **Super Admin Email**: `ratanpatel3457@gmail.com` (variable in `.env`)
- **Login Options**:
  - **Email OTP**: Enter `ratanpatel3457@gmail.com` -> click "Send Master Verification OTP".
  - **Google Sign-In**: Click "Super Admin Google Verification" via Google Identity Services.
  - **Passphrase**: `SuperAdmin@GGU2024#Secure`

#### 2. Faculty / Department Admin Login:
- **URL**: `http://localhost/Exam%20buddy/auth/login.php`
- **Login Options**:
  - **Email OTP**: Enter registered faculty email (e.g. `faculty@ggu.ac.in`).
  - **Google Sign-In**: Click "Sign in with Google".
  - **Password Fallback**: Click "Alternative: Sign in with Password".
