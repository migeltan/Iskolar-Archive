# 🎓 Iskolar Archive

A web-based learning management system in the style of Google Classroom and Canvas, shaped around how our college actually runs classes. Teachers handle courses and sections, post announcements, upload materials (slides, PDFs, links), and create activities. Students join a section with a code, read and download materials, submit activities, and see their grades.

School project of Group 9, Polytechnic University of the Philippines (PUP), fulfilment for the course INTE 301 Systems Integration and Architecture.

## 📚 Project Resources

| Resource                   | Link                                                                 |
| -------------------------- | -------------------------------------------------------------------- |
| 🌐 Live app                | https://ccis-lms.pages.dev                                           |
| 📄 Project plan            | [docs/Project_Plan.md](docs/Project_Plan.md)                         |
| 🖼️ System flow screenshots | [docs/System_Flow_Screenshots.pdf](docs/System_Flow_Screenshots.pdf) |
| 💻 Source code             | https://github.com/migeltan/Iskolar-Archive (`main` branch)          |

## 📸 Screenshots

| Student side                                                                                                   | Teacher side                                                                                         |
| -------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **Dashboard**                                                                                                  | **My courses**                                                                                       |
| ![Student dashboard: enrolled sections and the Join a section button](docs/screenshots/student-dashboard.png)  | ![Teacher dashboard: courses with their sections](docs/screenshots/teacher-courses.png)              |
| **Class view**                                                                                                 | **Classwork**                                                                                        |
| ![Class view: announcements, materials and activities of one section](docs/screenshots/student-class-view.png) | ![Section page: Classwork tab with activities and materials](docs/screenshots/teacher-classwork.png) |
| **Submitting an activity**                                                                                     | **Grading**                                                                                          |
| ![Activity page: submitting a link or file](docs/screenshots/student-activity-submit.png)                      | ![Submissions: grading a student and leaving private comments](docs/screenshots/teacher-grading.png) |

The full walkthrough of the system flow is in [docs/System_Flow_Screenshots.pdf](docs/System_Flow_Screenshots.pdf).

## 💡 About the Project

Google Classroom and Canvas are built for any school, so they don't quite match how our college runs classes: one course is taught to several sections, quizzes already live in Google Forms, and only school accounts should get in. Iskolar Archive keeps the familiar flow (a teacher shares a code, students join) and shapes it around that: courses with sections under them, school-email sign-in, admin-approved teacher accounts, and a grade view for each student.

**Important:** the system is built for about 50 students plus a professor on a free stack. Quizzes are Google Form links, not a built-in quiz engine.

### 👥 Who will use it

| User    | What they will do                                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Student | Signs up with a school email, joins sections with a code, reads and downloads materials, submits activities, and checks grades |
| Teacher | Manages courses and sections, posts announcements and materials, creates activities, and grades submissions                    |
| Admin   | Approves teacher accounts and manages users                                                                                    |

## ✨ Features

**For students**

- Sign up and sign in with an `@iskolarngbayan.pup.edu.ph` email
- Join a section with a join code
- Dashboard of enrolled classes, with a stream, materials and activities for each
- Submit an activity as a file or link, and comment on activities and announcements
- To-do list of upcoming work and a **My grades** page

**For teachers**

- Sign up with an `@pup.edu.ph` email (the account waits for admin approval)
- Create courses, and sections under each course, each with its own join code
- Post announcements, upload materials (PDF, slides, links) and organize them by topic
- Create activities with instructions, due date, points, and an optional Google Form link
- Review submissions, score them, give feedback, and see the whole section's grades table
- People tab listing the students in a section

**For admins**

- Approve or decline pending teacher accounts
- Manage users and roles

## 🔍 How It Works

1. **Sign up.** The user registers with a school email. A database trigger only accepts approved domains: students use `@iskolarngbayan.pup.edu.ph`, staff use `@pup.edu.ph`.
2. **Approve teachers.** A staff sign-up starts as a pending teacher. An admin approves it, and only then does the account get the teacher role. Users can never promote themselves.
3. **Set up a class.** The teacher creates a course, adds a section, and shares the section's join code.
4. **Join and learn.** Students enter the code, then see the section's stream, materials, and activities.
5. **Submit and grade.** Students submit work before the due date. The teacher scores it and leaves feedback, and the student sees the grade.

**Who can see what**

Access rules are enforced in the database with Row-Level Security (RLS), so they hold even if the frontend has a bug.

| Rule                                                | Example                                          |
| --------------------------------------------------- | ------------------------------------------------ |
| Students only see sections they joined              | A student can't open another section's materials |
| Teachers only manage their own courses and sections | A teacher can't grade another teacher's activity |
| Students only see their own submissions and grades  | Classmates can't see each other's scores         |
| Only admins manage roles and allowed email domains  | Nobody can make themselves a teacher             |

### ✅ Definition of Success

- A teacher can create a section, post materials and an activity, and grade a submission.
- A student can join with a code, open materials, submit, and see the grade.
- Only school accounts (plus admin-approved teacher accounts) can get in.
- It is deployed at a public URL and runs for about 50 users, with an offline fallback for the demo.

### 📦 In Scope and Out of Scope

| In scope (MVP)                   | Out of scope (for now)                            |
| -------------------------------- | ------------------------------------------------- |
| School-email sign-in and roles   | Real-time collaborative editing                   |
| Courses, sections, join codes    | Native quiz engine (we link Google Forms instead) |
| Announcements                    | Mobile app                                        |
| Materials upload and viewing     | Video calls or chat                               |
| Activities, submissions, grading | Payments                                          |
| Student grade view               | Email or push notifications                       |

## 👥 Roles

| #   | Member                       | Role                                   | Side                                  | What they did                                                                                  |
| --- | ---------------------------- | -------------------------------------- | ------------------------------------- | ---------------------------------------------------------------------------------------------- |
| 1   | Tan, Migel H.                | Project Manager / DevOps / Integration | Both (infrastructure)                 | e.g. repo, Supabase project, hosting, environment files, reviews and merges, quality assurance |
| 2   | Panen, Alfred Nino Angelo D. | Database / Supabase                    | Backend                               | e.g. schema migrations, RLS policies, storage rules, RPC functions, seed data                  |
| 3   | Baquing, Jaycee S.           | Auth / Admin / App Shell               | Frontend (plus one backend migration) | e.g. login, auth service, route guards, admin page, email-domain migration                     |
| 4   | Aurel, Nicole Margaret R.    | Teacher Side                           | Frontend                              | e.g. courses, sections, stream, classwork, materials                                           |
| 5   | Orate, Francheska Gwen P.    | Student Side + Activities              | Frontend                              | e.g. student dashboard, join section, activity submission, grades                              |

## 🧰 Technology Stack

| Layer           | Tool                                           |
| --------------- | ---------------------------------------------- |
| Frontend        | Angular 22 + Angular Material                  |
| Database        | Supabase Postgres                              |
| Auth            | Supabase Auth (email + password)               |
| File storage    | Supabase Storage                               |
| Access control  | Postgres Row-Level Security (RLS)              |
| Custom logic    | Postgres functions (RPC), e.g. `join_section`  |
| Hosting         | Cloudflare Pages / Vercel                      |
| Version control | Git + GitHub                                   |
| Offline demo    | Docker Desktop + Supabase CLI (local Supabase) |

There is no separate backend server: Supabase provides the database, login, file storage, and an auto-generated API, and the rules live in the database.

```
Iskolar-Archive/
├── frontend/   Angular app (student, teacher and admin screens)
├── backend/    Supabase project (migrations, RLS, functions, seed)
├── docs/       Project plan and diagrams
└── .github/    PR template and keep-alive workflow
```

## 🚀 Setup

You need: Node.js (current LTS) and Git. Docker Desktop is only needed for the offline/local database.

**1. Get the code**

```bash
git clone https://github.com/migeltan/Iskolar-Archive.git
cd Iskolar-Archive
```

**2. Start the frontend**

```bash
cd frontend
npm install
npm start
```

The environment files already point to the cloud Supabase project, so there is nothing to configure.

**3. Open the app**

- http://localhost:4200
- Sign up with a school email: `@iskolarngbayan.pup.edu.ph` for students, `@pup.edu.ph` for teachers (an admin must approve teacher accounts).

**Optional: run fully offline (local Supabase)**

```bash
cd backend
npm install
npx supabase start       # needs Docker Desktop running
npx supabase db reset    # applies all migrations and the seed data

cd ../frontend
npm run start:local
```

The seed creates demo accounts (`demo.admin@`, `demo.teacher@`, `demo.student1@`, `demo.student2@` on `iskolarngbayan.pup.edu.ph`, password `Demo1234!`) and a demo section with join code `DEMO01`. These exist only in the local database.

## ⚠️ Limitations

- Quizzes are Google Form links; their answers stay in Google Forms.
- There is no forgot-password flow yet; users can only change their password in Settings.
- With email confirmation off, anyone can register any address in an allowed domain.
- The free Supabase tier pauses idle projects; a GitHub Action pings it twice a week, but open the app before any demo.
- Section cover images are saved per browser, not in the database.

## 🛠️ Troubleshooting

| Problem                                 | Fix                                                                                      |
| --------------------------------------- | ---------------------------------------------------------------------------------------- |
| "Sign-up is limited to school accounts" | Use an `@iskolarngbayan.pup.edu.ph` or `@pup.edu.ph` email, or ask an admin to add yours |
| Teacher account can't see My courses    | The account is still pending; an admin has to approve it                                 |
| `npm start` complains about Node        | Update Node.js to the current LTS                                                        |
| App loads but no data appears           | The Supabase project may be paused; open the Supabase dashboard and restore it           |
| Port 4200 already in use                | An old dev server is still running. Stop it first                                        |
| Blank page after `git pull`             | Run `npm install` again in `frontend/`                                                   |
