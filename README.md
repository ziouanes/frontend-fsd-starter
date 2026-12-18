# Frontend FSD Starter

A React and TypeScript frontend for a university portal (student digital workspace), built with Vite and organized following Feature-Sliced Design (FSD) layers. It lists students, teachers and administrators, and lets users browse and upload files through a backend API. The interface text is in French.

## Features

- **Home dashboard**: university logo and service cards (mail, grades, exam calendar, online courses, support).
- **User directories**: Students, Teachers and Administrators pages that fetch users by role from the backend and display them as cards and as a detailed list.
- **Files page**: lists the files available on the backend (name, description, uploader, upload date) as cards and as a table, with download buttons.
- **File upload page**: form with a file input, description and uploader ID, sent as `multipart/form-data` to the backend, with success or error feedback.
- **Login page**: username, password and role selection (student, teacher, admin) with validation of empty fields. Authentication is a front-end demo for now (`useAuth` sets a sample user instead of calling an API).
- Reusable `Card` widget with icons and hover effects, styled with CSS variables.

## Tech Stack

- React 18
- TypeScript
- Vite 4
- React Router DOM 7
- CSS with custom properties
- Font Awesome (loaded from a CDN)

## Project Structure

```
src/
├── app/App.tsx                # Router and top navigation
├── pages/                     # Home, Login, Students, Teachers, Admin, Files, FileUpload
├── features/
│   ├── auth/useAuth.ts        # Demo authentication hook
│   └── users/useUsers.ts      # Fetch users by role
├── entities/user.ts           # User and UserRole types
├── widgets/                   # Card, Header
├── layout/Navbar.tsx
├── public/logo.jpg
├── main.tsx
└── index.css
```

## Getting Started

### Prerequisites

- Node.js and npm
- A backend API running at `http://localhost:8000` (the URL is currently hard-coded in the pages and hooks)

### Install and run

```bash
npm install
npm run dev
```

Vite prints the local URL to open in your browser.

### Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Type-check and build for production |
| `npm run preview` | Preview the production build |

## Usage

### Pages

| Route | Page |
| --- | --- |
| `/` | Home dashboard |
| `/students` | Students list |
| `/teachers` | Teachers list |
| `/admins` | Administrators list |
| `/files` | Available files |
| `/upload` | Upload a file |
| `/login` | Login form |

### Backend endpoints used

| Method | Endpoint | Used by |
| --- | --- | --- |
| `GET` | `/api/users?role=student\|teacher\|admin` | Students, Teachers and Admin pages |
| `GET` | `/files` | Files page |
| `POST` | `/upload` (fields: `file`, `description`, `uploader_id`) | File upload page |

## Development Guidelines

- Keep the FSD layering: pages compose widgets and features, features hold logic and API calls, entities hold shared types.
- Use TypeScript types for all props and state.
- Reuse the CSS variables in `index.css` for consistent styling.
