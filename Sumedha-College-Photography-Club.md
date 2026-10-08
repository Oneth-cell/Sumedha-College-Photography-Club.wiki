**Sumedha College Photography Club**

Welcome to the official documentation wiki for the **Sumedha College Photography Club** digital platform.

## 📸 About the Project

The Sumedha College Photography Club platform is a full-stack digital portal designed to bring the Photography Club's activities, photography, video content, learning resources, announcements, meetings, and student submissions into one centralized system.

The platform provides both a **public website** and a secure **Learning Management System (LMS)** for club members.

---

## 🌐 Main Features

### Public Website

- Cinematic animated home page
- Photography Club information
- Public photography gallery
- Photo and video viewing
- Weekly Best content
- Likes
- 1–5 star ratings
- Comments
- Executive committee / Board page
- Events and announcements
- Responsive design for desktop and mobile

### 🎓 Learning Management System

Registered club members can access:

- Student dashboard
- Club meetings
- Online meeting access
- Daily work
- Learning resources
- Announcements
- Task management
- Task submissions
- Submission progress
- Student profile
- Club communication

### 👨‍💼 Administration

Administrators can manage:

- Student registrations
- Student accounts
- Board members
- Photography and video content
- Tasks
- Meetings
- Announcements
- Events
- Comments
- Subscribers
- LMS content
- User permissions
- Submissions

---

## 🔐 Authentication & Security

The platform includes:

- Student registration
- Administrator approval
- Email verification
- Six-digit verification codes
- Verification code expiration
- Secure password hashing
- HTTP-only session cookies
- Role-based access
- Protected LMS pages
- Protected administration pages

---

## 📷 Media System

The platform supports both photography and video content.

### Supported Images

- JPG
- JPEG
- PNG
- WEBP
- GIF

### Supported Videos

- MP4
- MOV
- WEBM
- M4V

Large media submissions are handled using cloud object storage rather than the Vercel server filesystem.

---

## ☁️ Cloud Architecture

The application uses a modern cloud-based architecture:

```text
                     ┌──────────────────┐
                     │     Visitors     │
                     └────────┬─────────┘
                              │
                              ▼
                     ┌──────────────────┐
                     │      Vercel      │
                     │    Next.js App   │
                     └───────┬───┬──────┘
                             │   │
                 ┌───────────┘   └────────────┐
                 ▼                            ▼
        ┌─────────────────┐          ┌─────────────────┐
        │    Supabase     │          │  Cloudflare R2  │
        │   PostgreSQL    │          │ Media Storage   │
        └─────────────────┘          └─────────────────┘