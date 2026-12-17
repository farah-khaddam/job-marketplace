# Khotwa (خطوة)

> A bilingual job marketplace connecting job seekers with employers through profile matching, structured applications, and role-based recruitment workflows.

---

## Overview

**Khotwa** is a full-stack job marketplace designed to simplify recruitment for job seekers and employers.

Job seekers can create role-specific profiles, upload CVs and profile images, search and filter available jobs, submit applications, and receive semantic job recommendations. Employers can publish and manage vacancies, review applicants, maintain a company profile, and receive administrative approval before recruiting publicly. The platform also supports English and Arabic interfaces and includes a dedicated administrator workspace.

## Key Features

### Job Seekers

- Create an account and verify it through email/OTP.
- Build and maintain a detailed seeker profile.
- Upload a PDF CV and profile image with backend validation.
- Browse jobs and use search/category filters.
- View job details and submit or track applications.
- Receive recommendations generated from profile and job-description embeddings.

### Employers

- Register as a company and complete profile information.
- Submit for administrator approval before publishing jobs.
- Create, edit, and remove job postings.
- Manage job categories and active listings.
- Review applications and applicant CV/profile information.

### Platform and Administration

- Role-based authentication for seekers, companies, and administrators.
- Password reset and Google account login integration.
- English and Arabic interfaces with automatic RTL/LTR layout switching.
- Admin dashboard for reviewing seekers, companies, jobs, CVs, and categories.
- REST API with centralized request and error handling.
- Responsive React UI powered by Vite and Tailwind CSS.

---

## Screenshots / UI Preview

| View | Preview |
| --- | --- |
| Home Page | ![Khotwa landing page](screenshots/home-page.png) |
| Job Listings and Filters | ![Job listings and filters](screenshots/job-listings.png) |
| Job Details and Application | ![Job details and application flow](screenshots/job-details.png) |
| Company Dashboard | ![Employer dashboard](screenshots/employer-dashboard.png) |
| Seeker Profile | ![Job seeker profile](screenshots/seeker-profile.png) |
| Admin Dashboard | ![Admin dashboard](screenshots/admin-dashboard.png) |
| Mobile / Responsive View | ![Mobile responsive view](screenshots/mobile-view.png) |

---

## Tech Stack

### Frontend

| Technology | Role |
| --- | --- |
| React 19 | Component-based user interface |
| Vite 8 | Development server and production bundling |
| React Router 7 | Client-side route and page navigation |
| Tailwind CSS 4 | Utility-first styling |
| i18next | English/Arabic localization |
| Axios | HTTP communication with the Django API |
| Framer Motion / Lucide React | Interface animation and icons |

### Backend

| Technology | Role |
| --- | --- |
| Python 3 | Primary backend language |
| Django 5.2 | Project structure, ORM, admin, and security |
| Django REST Framework | REST API serializers, views, authentication, and permissions |
| dj-rest-auth / django-allauth | Registration, password recovery, and external authentication |
| Simple JWT / token authentication | Role-scoped API authentication |

### Data and AI

| Technology | Role |
| --- | --- |
| SQLite | Default local database |
| PostgreSQL | Production database through `DATABASE_URL` |
| Sentence Transformers | Semantic embeddings for profile/job matching |
| NumPy / scikit-learn | Vector similarity and recommendation calculations |

### Architecture

The React frontend communicates with a REST API exposed by Django. Django apps separate responsibilities for users, seeker profiles, companies, jobs, applications, recommendations, and administration. PostgreSQL or SQLite stores domain data, while Django media storage keeps uploaded CVs and images. Role-specific authentication and permissions control access to seeker, employer, and admin resources.

```text
React/Vite Frontend  ──HTTP/JSON──>  Django REST API
                                              │
                                              ├── Django ORM
                                              ├── SQLite (local)
                                              ├── PostgreSQL (production)
                                              └── Media and AI services
```

---

## Getting Started

### Prerequisites

- Python 3.11 or newer
- Node.js 20 or newer
- npm
- PostgreSQL, optional for local development
- A Google OAuth client, optional for Google sign-in
- An SMTP account, optional for email delivery

### 1. Clone the Repository

```bash
git clone https://github.com/farah-khaddam/job-marketplace
cd Khotwa
```

### 2. Configure the Backend

```bash
cd backend
python -m venv .venv
```

Activate the virtual environment:

```powershell
# Windows PowerShell
.venv\Scripts\Activate.ps1
```

```bash
# macOS/Linux
source .venv/bin/activate
```

Install dependencies and prepare the database:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

The API will run at `http://localhost:8000/`.

Create `backend/.env` from this template:

```dotenv
# Leave unset to use backend/db.sqlite3
DATABASE_URL=sqlite:///db.sqlite3

# Frontend origin used by password-reset and account flows
FRONTEND_URL=http://localhost:5173

# Optional Google OAuth configuration
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

# Optional SMTP configuration
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=
EMAIL_HOST_PASSWORD=
```

For PostgreSQL, use a URL such as:

```dotenv
DATABASE_URL=postgresql://<USER>:<PASSWORD>@<HOST>:<PORT>/<DATABASE>
```

### 3. Configure and Run the Frontend

Open a second terminal:

```bash
cd frontend
npm install
```

Create `frontend/.env`:

```dotenv
VITE_API_URL=http://localhost:8000/api
```

Start the development server:

```bash
npm run dev
```

The frontend will normally run at `http://localhost:5173/`.

### 4. Verify the Setup

- Open `http://localhost:5173/`
- Open `http://localhost:8000/admin/`
- Confirm API requests reach `http://localhost:8000/api/`
- Run a production frontend build:

```bash
cd frontend
npm run lint
npm run build
```

---

## Folder Structure

```text
Khotwa/
├── backend/
│   ├── jobportal/             # Django settings and root routes
│   ├── users/                 # Custom users and authentication
│   ├── seeker_profiles/       # Job seeker profiles and CVs
│   ├── company_profile/       # Employer profiles
│   ├── jobs/                  # Job postings and categories
│   ├── applications/          # Job applications
│   ├── recommendations/       # Semantic job recommendations
│   ├── admin_dashboard/       # Administrative API and permissions
│   ├── media/                 # Uploaded profile and CV files
│   ├── manage.py
│   ├── requirements.txt
│   └── db.sqlite3
├── frontend/
│   ├── src/
│   │   ├── api/               # API request modules
│   │   ├── components/        # Shared UI components
│   │   ├── pages/             # Public, seeker, employer, and admin pages
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── public/
│   ├── package.json
│   └── vite.config.js
├── postman/
│   ├── collections/
│   ├── environments/
│   └── POSTMAN_COLLECTION_REPORT.md
├── documentation.pdf
├── presentation.pdf
└── README.md
```

---

## Future Improvements / Roadmap

- [ ] Add real-time or email notifications for application and approval updates.
- [ ] Extend recruiter tools with candidate filtering, shortlisting, and interview scheduling.
- [ ] Improve recommendation quality with feedback-driven ranking and richer candidate profiles.
- [ ] Add automated tests and CI/CD pipelines for backend, frontend, and deployment.

Additional roadmap items: production secret management, API rate limiting, pagination audit, accessibility checks, and mobile application support.

---

## Author and Contact


| | Details |
| --- | --- |
| Team | - Farah Khaddam <br> - Alaa Ayrout <br> - Suaad Othman|
| GitHub | - https://github.com/farah-khaddam <br> - https://github.com/alaaayroyt <br> - https://github.com/souad2211 |
| LinkedIn | - https://www.linkedin.com/in/farah-khaddam/ <br> - https://www.linkedin.com/in/alaa-ayrout-430627380/ |
| Email | farahkhaddam35@gmail.com |

