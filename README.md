🚀 ProjectFlow — Professional Project Management App
A full-stack project management platform with role-based access control, Kanban boards, and real-time dashboards.
✨ Features

Authentication — JWT-based signup/login with secure password hashing
Role-Based Access Control — Admin and Member roles with granular permissions
Project Management — Create, edit, archive projects with priority & due dates
Kanban Board — Drag-through-status task management (To Do → In Progress → Review → Done)
Task Assignment — Assign tasks to team members with priority levels
Dashboard Analytics — Visual overview of progress, overdue tasks, project health
Team Management — Add/remove members per project (Admin only)

🔐 Demo Credentials
RoleEmailPasswordAdminadmin@projectflow.comAdmin@123Memberjane@projectflow.comMember@123
🛠 Tech Stack

Backend: Node.js + Express.js
Auth: JWT + bcryptjs
Database: In-memory (upgradable to PostgreSQL/MongoDB)
Frontend: React 18 + Vite
Routing: React Router v6
Styling: CSS-in-JS with CSS variables

📁 Project Structure<br>
projectflow/<br>
├── backend/<br>
│   ├── server.js          # Express app entry point<br>
│   ├── db.js              # In-memory database<br>
│   ├── middleware/<br>
│   │   └── auth.js        # JWT authentication middleware<br>
│   └── routes/<br>
│       ├── auth.js        # Signup, login, user management<br>
│       ├── projects.js    # Project CRUD<br>
│       ├── tasks.js       # Task CRUD<br>
│       ├── teams.js       # Member management<br>
│       └── dashboard.js   # Analytics & stats<br>
└── frontend/<br>
    └── src/<br>
        ├── pages/         # Dashboard, Projects, Tasks, Team<br>
        ├── components/    # Sidebar, Layout, Modal<br>
        ├── context/       # AuthContext<br>
        └── utils/         # API helper<br>
