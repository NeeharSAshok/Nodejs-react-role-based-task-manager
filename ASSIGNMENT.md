# Assignment: Role-Based Access Control & Activity Tracking

> **"Build a production-grade task management system where every action is tracked, every route is guarded, and every user knows their place."**

---

## Project Overview

This assignment extends a Node.js + React task management application by layering **role-based access control (RBAC)** and a **full activity audit trail** on top of it. You will implement two distinct user roles — `Admin` and `User` — each with their own permissions, views, and boundaries.

### Feature Table

| Feature | Admin | User |
|---|---|---|
| View all users | ✅ | ❌ |
| Delete any user | ✅ | ❌ |
| Update user status (Active / Inactive) | ✅ | ❌ |
| View all tasks (any user) | ✅ | ❌ |
| Delete any task | ✅ | ❌ |
| View activity logs | ✅ | ❌ |
| View analytics dashboard | ✅ | ❌ |
| Create / View / Update / Delete own tasks | ✅ | ✅ |

---

## Architecture

```
Incoming Request
      │
      ▼
┌─────────────────┐
│  authenticate   │  ← Verifies JWT, attaches req.user
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  authorizeAdmin │  ← Admin-only routes
│      OR         │
│  (authenticated)│  ← Any logged-in user
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Route Handler  │  ← Business logic
└─────────────────┘
         │
         ▼
┌─────────────────┐
│  activityLogger │  ← Writes audit log
└─────────────────┘
```

---

## Setup

```bash
# Backend
cd backend && npm install
cp .env.example .env
node seed.js      # optional demo data
npm run dev

# Frontend
cd frontend && npm install
npm start
```

Demo credentials after seeding:
- Admin: admin@example.com / Admin@123
- User:  user1@example.com / User@123
