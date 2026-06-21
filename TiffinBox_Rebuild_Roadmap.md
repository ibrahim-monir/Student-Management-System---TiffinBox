# TiffinBox — React + Laravel Rebuild Roadmap

**Project:** TiffinBox School Management System  
**Current Stack:** CodeIgniter 3 + PHP + MySQL  
**Target Stack:** React 18 + Laravel 11 + MySQL  
**Date:** June 2026  

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18 + Vite |
| UI Library | Tailwind CSS + shadcn/ui |
| State Management | Zustand / React Query (TanStack) |
| Backend | Laravel 11 (REST API) |
| Auth | Laravel Sanctum (token-based) |
| Database | MySQL |
| PDF | Laravel DomPDF |
| QR Code | react-qr-code (frontend) |
| File Upload | Laravel Storage (local/S3) |

---

## Phase 1 — Project Setup & Architecture
**Duration: 1 Week**

### Backend (Laravel)
- [ ] Laravel 11 project initialization
- [ ] Folder structure & environment setup
- [ ] MySQL database connection
- [ ] Laravel Sanctum installation & configuration
- [ ] CORS configuration for React frontend
- [ ] Standardize API response format (`data`, `message`, `status`)
- [ ] Base API routes structure

### Frontend (React)
- [ ] React + Vite project initialization
- [ ] Tailwind CSS + shadcn/ui setup
- [ ] Base layout (sidebar, topbar)
- [ ] Protected route wrapper
- [ ] Axios instance setup with interceptors (token injection, error handling)
- [ ] React Router v6 setup

---

## Phase 2 — Authentication Module
**Duration: 3–4 Days**

### Backend (Laravel)
- [ ] User migration (id, type_id, full_name, user_name, password, email, mobile, status)
- [ ] UserType migration & seeder (admin, teacher, accountant, librarian)
- [ ] Login API → return Sanctum token
- [ ] Register API with validation
- [ ] Logout API (token revoke)
- [ ] Auth middleware (role-based)
- [ ] Password hashing with bcrypt (upgrade from MD5)

### Frontend (React)
- [ ] Login page (username + password form)
- [ ] Auth context / Zustand store
- [ ] Token persist in localStorage
- [ ] Auto-redirect if already logged in
- [ ] Logout functionality
- [ ] Role-based redirect after login

---

## Phase 3 — School Settings Module
**Duration: 3–4 Days**

### Backend (Laravel)
- [ ] `schools` CRUD API
- [ ] `branches` CRUD API
- [ ] `batches` CRUD API
- [ ] `settings` API (institute name, logo, contact)
- [ ] Logo file upload endpoint

### Frontend (React)
- [ ] School info settings page
- [ ] Branch management table
- [ ] Batch/cohort management
- [ ] Logo upload with preview

---

## Phase 4 — Academic Structure
**Duration: 1 Week**

### Backend (Laravel)
- [ ] `classes` CRUD API
- [ ] `sections` CRUD API
- [ ] `subjects` CRUD API
- [ ] `class_routine` CRUD API (timetable)
- [ ] `day_of_week` seeder (Sat–Thu / Mon–Fri)

### Frontend (React)
- [ ] Class management table (create, edit, delete)
- [ ] Section management (linked to class)
- [ ] Subject management
- [ ] Timetable builder (grid view — day vs time slot)

---

## Phase 5 — Student Management
**Duration: 1–1.5 Weeks**

### Backend (Laravel)
- [ ] `student_details` migration (name, DOB, gender, blood group, photo, guardian info, address)
- [ ] `student_info` migration (class, section, roll, admission year, batch, status)
- [ ] Student CRUD API with photo upload
- [ ] QR code data endpoint
- [ ] Filter API by class/section/batch/year
- [ ] Student search API

### Frontend (React)
- [ ] Student list (filterable, searchable, paginated table)
- [ ] Multi-step Add/Edit student form:
  - Step 1: Personal information
  - Step 2: Guardian information
  - Step 3: Class enrollment
  - Step 4: Photo upload
- [ ] Student detail view with QR code display
- [ ] Download QR code as image
- [ ] Student delete with confirmation dialog

---

## Phase 6 — Employee Management
**Duration: 1 Week**

### Backend (Laravel)
- [ ] `departments` CRUD API
- [ ] `designations` CRUD API
- [ ] `employees` CRUD API (with photo upload)
- [ ] Committee member flag support

### Frontend (React)
- [ ] Department & designation management pages
- [ ] Employee list with filter (department, designation)
- [ ] Add/Edit employee form (with photo upload)
- [ ] Employee detail view

---

## Phase 7 — Attendance Module
**Duration: 4–5 Days**

### Backend (Laravel)
- [ ] `attendance` migration (student_id, class_id, section_id, date, status)
- [ ] Mark attendance API (bulk — full class at once)
- [ ] Get attendance by class/section/date
- [ ] Attendance report API (monthly/weekly)

### Frontend (React)
- [ ] Attendance marking page:
  - Select class → section → date
  - Student list auto-loads
  - Present / Absent / Leave toggle per student
- [ ] Submit bulk attendance
- [ ] Attendance report view (calendar or table)

---

## Phase 8 — Examination Module
**Duration: 1 Week**

### Backend (Laravel)
- [ ] `exams` CRUD API (name, date)
- [ ] `exam_grades` CRUD API (grade name, min marks, max marks, GPA)
- [ ] `exam_results` CRUD API (student_id, exam_id, subject_id, marks, attendance, comments)
- [ ] Result filter by student / class / exam
- [ ] Grade auto-calculate based on marks

### Frontend (React)
- [ ] Exam list and create form
- [ ] Grade scale setup page
- [ ] Result entry form (class → student → subject → marks)
- [ ] Result view / marksheet layout
- [ ] Grade summary per student

---

## Phase 9 — Accounting Module
**Duration: 1 Week**

### Backend (Laravel)
- [ ] `expense_categories` CRUD API
- [ ] `expenses` CRUD API (title, amount, category, date)
- [ ] `fee_types` CRUD API
- [ ] `payments` CRUD API (student fee collection)
- [ ] `payment_history` API
- [ ] Monthly income vs expense summary endpoint

### Frontend (React)
- [ ] Expense category management
- [ ] Expense entry & list
- [ ] Fee collection form (single & bulk student)
- [ ] Payment history table (with filters)
- [ ] Dashboard summary cards (income, expense, balance)

---

## Phase 10 — Library Module
**Duration: 4–5 Days**

### Backend (Laravel)
- [ ] `books` CRUD API (title, author, ISBN, quantity)
- [ ] `book_issues` CRUD API (book_id, user_id, user_type, issue_date, due_date, return_date)
- [ ] Return book API
- [ ] Overdue books list API

### Frontend (React)
- [ ] Book inventory table (search by title/author)
- [ ] Add/Edit book form
- [ ] Issue book form (select student or staff)
- [ ] Return book action
- [ ] Overdue list with highlight

---

## Phase 11 — Noticeboard Module
**Duration: 2–3 Days**

### Backend (Laravel)
- [ ] `notices` CRUD API (title, description, created_by, status)

### Frontend (React)
- [ ] Notice list page
- [ ] Create / Edit notice form
- [ ] Notice detail view
- [ ] Dashboard-এ latest 5 notices widget

---

## Phase 12 — Dashboard
**Duration: 3–4 Days**

### Frontend (React)
- [ ] Summary stat cards:
  - Total students
  - Total staff
  - Monthly income
  - Monthly expense
- [ ] Latest notices widget
- [ ] Quick action links
- [ ] Role-based dashboard (admin sees all, teacher sees limited)

---

## Phase 13 — PDF Reports
**Duration: 3–4 Days**

### Backend (Laravel DomPDF)
- [ ] Student list PDF (by class/section)
- [ ] Student admit card PDF
- [ ] Exam marksheet / result card PDF
- [ ] Payment receipt PDF
- [ ] Attendance report PDF (monthly)

---

## Phase 14 — Role-Based Access Control (RBAC)
**Duration: 3–4 Days**

### Backend (Laravel)
- [ ] Roles: `admin`, `teacher`, `accountant`, `librarian`
- [ ] Laravel Gate / Policy per resource
- [ ] Middleware to restrict routes by role

### Frontend (React)
- [ ] Route guard per role
- [ ] Sidebar menu items show/hide by role
- [ ] Action buttons (edit/delete) show/hide by permission

---

## Phase 15 — Testing & Polish
**Duration: 1 Week**

### Backend
- [ ] API validation on all endpoints (Laravel Form Requests)
- [ ] Laravel Feature tests for critical APIs
- [ ] Error handling (404, 403, 500 JSON responses)

### Frontend
- [ ] Loading states (skeleton loaders)
- [ ] Empty states (no data placeholders)
- [ ] Form error display
- [ ] Toast notifications (success/error)
- [ ] Mobile responsive check
- [ ] Cross-browser testing

---

## Module Summary

| # | Module | Backend | Frontend | Duration |
|---|--------|---------|----------|----------|
| 1 | Project Setup | Laravel init, DB, Sanctum | React + Vite, Routing | 1 week |
| 2 | Authentication | Login/Register/Logout API | Login page, Auth store | 3–4 days |
| 3 | School Settings | School/Branch/Batch API | Settings pages | 3–4 days |
| 4 | Academic Structure | Class/Section/Subject/Routine | CRUD tables, Timetable | 1 week |
| 5 | Student Management | Student CRUD + Photo + QR | Multi-step form, List | 1–1.5 weeks |
| 6 | Employee Management | Employee/Dept/Desig CRUD | CRUD pages | 1 week |
| 7 | Attendance | Bulk attendance API | Marking UI, Report | 4–5 days |
| 8 | Examination | Exam/Grade/Result API | Result entry, View | 1 week |
| 9 | Accounting | Expense/Payment API | Finance pages | 1 week |
| 10 | Library | Book/Issue/Return API | Library UI | 4–5 days |
| 11 | Noticeboard | Notice CRUD | Notice pages | 2–3 days |
| 12 | Dashboard | Summary endpoints | Dashboard UI | 3–4 days |
| 13 | PDF Reports | DomPDF templates | Download buttons | 3–4 days |
| 14 | RBAC | Gate/Policy | Route guards | 3–4 days |
| 15 | Testing & Polish | Feature tests, Validation | UX polish | 1 week |

---

## Estimated Timeline

| Scenario | Duration |
|----------|----------|
| Solo developer | 3–4 months |
| 2 developers (frontend + backend split) | 1.5–2 months |

---

## Recommended Start Order

```
Phase 1 (Setup)
    → Phase 2 (Auth)
        → Phase 3 (School Settings)
            → Phase 4 (Academic Structure)
                → Phase 5 (Students)
                → Phase 6 (Employees)
                    → Phase 7 (Attendance)
                    → Phase 8 (Exams)
                    → Phase 9 (Accounting)
                    → Phase 10 (Library)
                        → Phase 11 (Noticeboard)
                        → Phase 12 (Dashboard)
                        → Phase 13 (PDF)
                        → Phase 14 (RBAC)
                            → Phase 15 (Testing)
```

> Phase 3 & 4 must come before student/employee modules  
> because class, section, branch, batch are required foreign keys.

---

*TiffinBox School Management System — Rebuild Plan v1.0*
