# Phoenix Edu Care

### Education Management System

**Live Website:** https://www.phoenixeducare.site/

Phoenix Edu Care is a modern education management platform designed to support students, teachers, and administrators through a centralized digital learning environment.

The platform combines academic management, student performance tracking, course management, teacher management, digital resources, examinations, and AI-assisted learning features into a single system.

Phoenix Edu Care is focused on delivering an engaging and technology-driven learning experience for HSC Science students. The platform currently serves students in Kulaura, Moulvibazar, with a vision of making quality science education more accessible through technology.

---

## Live Project

**Website:** https://www.phoenixeducare.site/

The live platform provides access to:

* Student learning environment
* Course and class management
* Teacher information
* Admission information
* Academic resources
* Olympiad activities
* Student performance features
* Interactive learning components
* AI-assisted educational features

---

## Key Features

### Student Management

* Student profile and information management
* Student dashboard
* Course and class access
* Academic performance tracking
* Learning resources
* Performance analysis

### Teacher Management

* Teacher profiles
* Teacher dashboard
* Course and subject management
* Student performance monitoring
* Academic content management

### Course & Class Management

* Course management
* Class organization
* Subject-based academic structure
* Course information and resources
* Student enrollment management

### Assignment & Academic Management

* Assignment management
* Assignment creation and organization
* Student assignment workflow
* Submission tracking
* Academic evaluation support

### Performance Analytics

Phoenix Edu Care includes performance-oriented features designed to help students understand their academic progress.

The platform includes a performance heatmap concept and analytical tools for identifying areas that require improvement.

### AI-Powered Learning

The system integrates AI-assisted functionality to provide students with a more interactive learning experience.

AI features are designed to support:

* Learning assistance
* Academic interaction
* Personalized insights
* Student engagement

### Interactive Learning

The platform includes interactive educational components such as simulations and visual learning experiences to make complex science concepts easier to understand.

For example, the platform includes an interactive 4-stroke engine simulation demonstrating:

1. Intake
2. Compression
3. Power
4. Exhaust

### OMR & Examination Tools

The project also contains examination-related functionality including:

* OMR generation
* OMR scanning
* Examination management
* Result analysis

### Olympiad

Phoenix Edu Care includes dedicated functionality for academic Olympiad activities and student participation.

---

# Technology Stack

## Frontend

* React
* TypeScript
* Vite
* HTML5
* CSS
* Responsive UI

## Backend

* Node.js
* Express
* TypeScript
* REST API

## Database

* PostgreSQL
* Supabase

## AI

* Google Gemini / Generative AI

## Deployment

* Vercel
* Firebase

---

# Project Structure

```text
phoenix-edu-care/
│
├── api/
│   ├── _lib/
│   └── index.ts
│
├── components/
│   ├── Chatbot.tsx
│   ├── CounterAnimation.tsx
│   ├── Footer.tsx
│   ├── InteractiveEngine.tsx
│   ├── Navbar.tsx
│   ├── OMRGenerator.tsx
│   ├── OMRScanner.tsx
│   └── SyllabusTracker.tsx
│
├── constants/
│   └── translations.ts
│
├── pages/
│   ├── About.tsx
│   ├── AdminDashboard.tsx
│   ├── Admission.tsx
│   ├── AnalysisBoard.tsx
│   ├── Classes.tsx
│   ├── Contact.tsx
│   ├── Courses.tsx
│   ├── Home.tsx
│   ├── Login.tsx
│   ├── OMRDashboard.tsx
│   ├── Olympiad.tsx
│   ├── Resources.tsx
│   ├── StudentDashboard.tsx
│   ├── TeacherDashboard.tsx
│   └── Teachers.tsx
│
├── services/
│   ├── geminiService.ts
│   └── supabaseService.ts
│
├── App.tsx
├── index.tsx
├── server.ts
├── types.ts
├── utils.ts
│
├── package.json
├── tsconfig.json
├── vite.config.ts
│
├── supabase_schema.sql
├── analytics_schema.sql
├── omr_schema.sql
├── olympiad_db_schema.sql
└── syllabus_schema.sql
```

---

# Database

The project uses **Supabase PostgreSQL** as its primary database solution.

Database schema files are included in the repository to help developers understand and reproduce the database structure.

Major database areas include:

* User management
* Student information
* Teacher information
* Courses
* Classes
* Subjects
* Assignments
* Submissions
* Academic analytics
* Olympiad data
* OMR-related data
* Syllabus tracking

---

# Environment Configuration

Create a `.env` file in the project root.

Use `.env.example` as the reference for the required environment variables.

Example:

```env
SUPABASE_URL=your_supabase_url
SUPABASE_ANON_KEY=your_supabase_anon_key
GEMINI_API_KEY=your_gemini_api_key
```

> Never commit real API keys, passwords, or other sensitive credentials to GitHub.

---

# Installation

## 1. Clone the Repository

```bash
git clone https://github.com/mubinsylvator404/education-management-system.git
```

## 2. Navigate to the Project

```bash
cd education-management-system
```

## 3. Install Dependencies

```bash
npm install
```

## 4. Configure Environment Variables

Create a `.env` file and configure the required environment variables based on `.env.example`.

## 5. Run the Development Server

```bash
npm run dev
```

The application will normally be available at:

```text
http://localhost:5173
```

---

# Production

The live version of Phoenix Edu Care is available at:

**https://www.phoenixeducare.site/**

---

# Academic Vision

Phoenix Edu Care aims to combine quality academic instruction with modern technology.

The platform focuses on:

* Interactive science learning
* Personalized academic support
* Data-driven performance analysis
* Digital academic resources
* Teacher-student interaction
* Technology-assisted education

The goal is to create an ecosystem where students can learn, practice, analyze their performance, and continuously improve.

---

# Project Information

**Project:** Phoenix Edu Care
**Category:** Education Management System
**Target Users:** Students, Teachers, Administrators
**Primary Focus:** HSC Science Education
**Location:** Kulaura, Moulvibazar, Bangladesh
**Live Website:** https://www.phoenixeducare.site/

---

# Author

**Abdullah Al Mubin**

Software Engineering / CSE

---

# License

This project is developed for educational and demonstration purposes.


## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`
