# Task Manager — Role-Based Access Control & Activity Tracking

> **"Build a production-grade task management system where every action is tracked, every route is guarded, and every user knows their place."**

## Quick Start

### 1. Backend
```bash
cd backend
npm install
cp .env.example .env        # Edit MONGODB_URI and JWT_SECRET
node seed.js                # Seed demo users and tasks
npm run dev                 # Starts on http://localhost:5000
```

### 2. Frontend
```bash
cd frontend
npm install
cp .env.example .env        # Verify REACT_APP_API_URL
npm start                   # Starts on http://localhost:3000
```

### Demo Credentials
| Role  | Email               | Password  |
|-------|---------------------|-----------|
| Admin | admin@example.com   | Admin@123 |
| User  | user1@example.com   | User@123  |
| User  | user2@example.com   | User@123  |

---

## Features

| Feature | Admin | User |
|---|---|---|
| View all users | ✅ | ❌ |
| Delete any user | ✅ | ❌ |
| Toggle user status | ✅ | ❌ |
| View all tasks | ✅ | ❌ |
| Delete any task | ✅ | ❌ |
| View activity logs | ✅ | ❌ |
| Analytics dashboard | ✅ | ❌ |
| Own task CRUD | ✅ | ✅ |

---

## Project Structure

```
├── backend/
│   ├── config/db.js              # MongoDB connection
│   ├── models/
│   │   ├── User.js               # Role + status fields, bcrypt hook
│   │   ├── Task.js               # userId-indexed task schema
│   │   └── ActivityLog.js        # Audit trail schema
│   ├── middleware/
│   │   ├── auth.js               # JWT verification → req.user
│   │   ├── adminAuth.js          # Admin-role enforcement
│   │   └── activityLogger.js     # Post-response logging factory
│   ├── controllers/
│   │   ├── authController.js     # register, login
│   │   ├── taskController.js     # User task CRUD
│   │   └── adminController.js    # Admin operations + analytics
│   ├── routes/
│   │   ├── auth.js
│   │   ├── tasks.js
│   │   └── admin.js
│   ├── server.js
│   └── seed.js
│
└── frontend/
    └── src/
        ├── context/AuthContext.js    # Global auth state
        ├── services/api.js           # Axios + JWT interceptor
        ├── components/
        │   ├── Navbar.js             # Role-aware navigation
        │   ├── ProtectedRoute.js     # Auth guard
        │   └── AdminRoute.js         # Admin guard
        └── pages/
            ├── Login.js
            ├── Register.js
            ├── Dashboard.js          # User task board
            └── admin/
                ├── AdminDashboard.js # Analytics cards
                ├── UserManagement.js # User table with actions
                ├── TaskMonitoring.js # All tasks with filter
                └── ActivityLogs.js   # Searchable audit log
```

---

## API Reference

### Auth — `/api/auth`
| Method | Endpoint | Description |
|---|---|---|
| POST | `/register` | Register new user (role: user) |
| POST | `/login` | Returns JWT + user object |

### Tasks — `/api/tasks` (JWT required)
| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Own tasks only |
| POST | `/` | Create task |
| PATCH | `/:id` | Update own task |
| DELETE | `/:id` | Delete own task |

### Admin — `/api/admin` (Admin JWT required)
| Method | Endpoint | Description |
|---|---|---|
| GET | `/users` | All users |
| DELETE | `/users/:id` | Delete user |
| PATCH | `/users/:id/status` | Set active/inactive |
| GET | `/tasks` | All tasks with owner info |
| DELETE | `/tasks/:id` | Delete any task |
| GET | `/activity-logs` | Full audit log (200 newest) |
| GET | `/analytics` | User and task counts |

---

## Architecture

Authorization uses the **Strategy Pattern** — each route picks its middleware strategy:

```js
// Admin-only
router.use(authenticate, adminAuth);

// User (ownership enforced inside handler)
router.get('/tasks', authenticate, getMyTasks);
```

Activity logging uses a **factory middleware** that runs post-response:

```js
activityLogger('TASK_CREATED')  // returns middleware, never blocks the request
```
