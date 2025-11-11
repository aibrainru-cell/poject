# Custom Workflow Automation Builder - Project Structure & UI Guide

## 📁 Complete Project Directory Structure

```
custom_workflow_builder/
│
├── docker-compose.yml                 # Main Docker orchestration file
├── .env                               # Environment variables
├── .gitignore                         # Git ignore file
│
├── frontend/                          # React Frontend
│   ├── public/
│   │   ├── index.html
│   │   ├── favicon.ico               # Your custom logo
│   │   └── logo.png                  # Your branding
│   │
│   ├── src/
│   │   ├── components/
│   │   │   ├── Navbar.js             # Top navigation bar
│   │   │   ├── Sidebar.js            # Left sidebar with node types
│   │   │   ├── Canvas.js             # Main workflow canvas
│   │   │   ├── Node.js               # Individual node component
│   │   │   ├── Connection.js         # Connection between nodes
│   │   │   └── AdminPanel.js         # Admin dashboard
│   │   │
│   │   ├── pages/
│   │   │   ├── Login.js              # Login page
│   │   │   ├── Register.js           # Registration page
│   │   │   ├── Dashboard.js          # Main dashboard
│   │   │   ├── StreamBuilder.js      # Workflow builder page
│   │   │   ├── Profile.js            # User profile page
│   │   │   └── AdminDashboard.js     # Admin panel
│   │   │
│   │   ├── styles/
│   │   │   ├── App.css               # Global styles
│   │   │   ├── Canvas.css            # Canvas styling
│   │   │   └── Navbar.css            # Navigation styling
│   │   │
│   │   ├── utils/
│   │   │   ├── api.js                # API calls
│   │   │   └── auth.js               # Authentication helpers
│   │   │
│   │   ├── App.js                    # Main app component
│   │   ├── index.js                  # React entry point
│   │   └── index.css
│   │
│   ├── package.json
│   └── .env.local                    # Frontend env variables
│
├── backend/                           # Node.js/Express Backend
│   ├── src/
│   │   ├── index.js                  # Server entry point
│   │   ├── config/
│   │   │   └── database.js           # Database connection
│   │   │
│   │   ├── models/
│   │   │   ├── User.js               # User model
│   │   │   ├── Stream.js             # Stream/Workflow model
│   │   │   └── Node.js               # Node model
│   │   │
│   │   ├── routes/
│   │   │   ├── auth.js               # Authentication routes
│   │   │   ├── streams.js            # Stream routes
│   │   │   ├── nodes.js              # Node routes
│   │   │   ├── users.js              # User routes
│   │   │   └── admin.js              # Admin routes
│   │   │
│   │   ├── controllers/
│   │   │   ├── authController.js
│   │   │   ├── streamController.js
│   │   │   └── nodeController.js
│   │   │
│   │   ├── middleware/
│   │   │   ├── auth.js               # JWT authentication
│   │   │   └── errorHandler.js       # Error handling
│   │   │
│   │   ├── services/
│   │   │   ├── streamService.js      # Stream logic
│   │   │   └── executionService.js   # Stream execution
│   │   │
│   │   └── utils/
│   │       └── validators.js         # Input validation
│   │
│   ├── package.json
│   └── .env                          # Backend env variables
│
├── database/                          # Database files
│   ├── workflows.db                  # SQLite (if using SQLite)
│   └── migrations/                   # Database migrations
│       └── init.sql                  # Initial schema
│
└── docker/                            # Docker configuration
    ├── Dockerfile.backend
    ├── Dockerfile.frontend
    └── nginx.conf                    # Nginx config for frontend
```

---

## 🎨 UI/UX Layout - How It Should Look

### **1. Login Page**
```
┌─────────────────────────────────────────┐
│                                         │
│     [Your Logo/Brand]                   │
│                                         │
│     Custom Workflow Builder             │
│                                         │
│     ┌─────────────────────────────┐    │
│     │ Email                       │    │
│     │ [________________]          │    │
│     │                             │    │
│     │ Password                    │    │
│     │ [________________]          │    │
│     │                             │    │
│     │ [  Sign In  ]  [Sign Up]    │    │
│     └─────────────────────────────┘    │
│                                         │
└─────────────────────────────────────────┘
```

### **2. Dashboard (After Login)**
```
┌──────────────────────────────────────────────────────────┐
│ [Logo] Custom Workflow Builder  [Profile] [Admin] [Logout]│
├──────────────────────────────────────────────────────────┤
│                                                            │
│  Welcome, User!                                            │
│                                                            │
│  Your Automation Streams:                                  │
│  ┌────────────────────────────────────────────────────┐   │
│  │ [+ Create New Stream]                              │   │
│  └────────────────────────────────────────────────────┘   │
│                                                            │
│  ┌─────────────────┐  ┌─────────────────┐                │
│  │ Stream 1        │  │ Stream 2        │                │
│  │ 5 nodes         │  │ 3 nodes         │                │
│  │ [Edit] [Delete] │  │ [Edit] [Delete] │                │
│  └─────────────────┘  └─────────────────┘                │
│                                                            │
│  ┌─────────────────┐  ┌─────────────────┐                │
│  │ Stream 3        │  │ Stream 4        │                │
│  │ 2 nodes         │  │ 8 nodes         │                │
│  │ [Edit] [Delete] │  │ [Edit] [Delete] │                │
│  └─────────────────┘  └─────────────────┘                │
│                                                            │
└──────────────────────────────────────────────────────────┘
```

### **3. Stream Builder (Main Workflow Canvas)**
```
┌──────────────────────────────────────────────────────────────┐
│ [Logo] Custom Workflow Builder  [Save] [Run] [Profile] [Logout]│
├──────────────────────────────────────────────────────────────┤
│                                                                │
│  Stream: "Email to Slack Automation"                          │
│                                                                │
│  ┌─────────────────────┐  ┌──────────────────────────────┐   │
│  │ Node Types:         │  │                              │   │
│  │ ┌─────────────────┐ │  │                              │   │
│  │ │ Trigger         │ │  │                              │   │
│  │ ├─────────────────┤ │  │    [Trigger]                 │   │
│  │ │ Action          │ │  │       │                      │   │
│  │ ├─────────────────┤ │  │       ↓                      │   │
│  │ │ Filter          │ │  │    [Action]                  │   │
│  │ ├─────────────────┤ │  │       │                      │   │
│  │ │ AI Agent        │ │  │       ↓                      │   │
│  │ ├─────────────────┤ │  │    [Filter]                  │   │
│  │ │ Webhook         │ │  │       │                      │   │
│  │ ├─────────────────┤ │  │       ↓                      │   │
│  │ │ Database        │ │  │    [AI Agent]                │   │
│  │ └─────────────────┘ │  │                              │   │
│  │                     │  │                              │   │
│  │ (Drag nodes here)   │  │                              │   │
│  └─────────────────────┘  └──────────────────────────────┘   │
│                                                                │
│  [Save Stream] [Test Run] [Delete Stream]                     │
│                                                                │
└──────────────────────────────────────────────────────────────┘
```

### **4. Node Configuration Panel**
```
┌──────────────────────────────────────────┐
│ Node Settings: Trigger                   │
├──────────────────────────────────────────┤
│                                          │
│ Node Type: Trigger                       │
│ Node ID: node_12345                      │
│                                          │
│ Configuration:                           │
│ ┌──────────────────────────────────────┐ │
│ │ Event Type:                          │ │
│ │ [Dropdown: Email / Webhook / Timer]  │ │
│ │                                      │ │
│ │ Email Address (if Email):            │ │
│ │ [_____________________]              │ │
│ │                                      │ │
│ │ [Save Config] [Delete Node]          │ │
│ └──────────────────────────────────────┘ │
│                                          │
└──────────────────────────────────────────┘
```

### **5. Admin Panel**
```
┌──────────────────────────────────────────────────────────┐
│ [Logo] Admin Dashboard          [Profile] [Logout]       │
├──────────────────────────────────────────────────────────┤
│                                                            │
│ Admin Panel                                                │
│                                                            │
│ ┌────────────────────────────────────────────────────┐   │
│ │ Statistics:                                         │   │
│ │ Total Users: 45  |  Total Streams: 234  |  Nodes: 1200│
│ └────────────────────────────────────────────────────┘   │
│                                                            │
│ ┌────────────────────────────────────────────────────┐   │
│ │ Users Management:                                   │   │
│ │ ┌──────────────────────────────────────────────┐   │   │
│ │ │ User Email           │ Streams │ Status │ Action│   │
│ │ ├──────────────────────────────────────────────┤   │   │
│ │ │ user1@example.com    │   5    │ Active │ Disable│   │
│ │ │ user2@example.com    │   3    │ Active │ Disable│   │
│ │ │ user3@example.com    │   0    │ Inactive│ Enable│   │
│ │ │ user4@example.com    │   8    │ Active │ Disable│   │
│ │ └──────────────────────────────────────────────┘   │   │
│ │                                                     │   │
│ │ [Previous] [1] [2] [3] [Next]                       │   │
│ └────────────────────────────────────────────────────┘   │
│                                                            │
└──────────────────────────────────────────────────────────┘
```

### **6. User Profile Page**
```
┌──────────────────────────────────────────────────────────┐
│ [Logo] Custom Workflow Builder  [Dashboard] [Logout]     │
├──────────────────────────────────────────────────────────┤
│                                                            │
│ User Profile                                               │
│                                                            │
│ ┌────────────────────────────────────────────────────┐   │
│ │ Name: John Doe                                      │   │
│ │ Email: john@example.com                             │   │
│ │ Member Since: Nov 4, 2025                           │   │
│ │                                                     │   │
│ │ [Edit Profile] [Change Password]                    │   │
│ └────────────────────────────────────────────────────┘   │
│                                                            │
│ Your Streams:                                              │
│ ┌────────────────────────────────────────────────────┐   │
│ │ 1. Email to Slack       │ 5 nodes │ [Edit] [Delete]│   │
│ │ 2. Data Processing      │ 3 nodes │ [Edit] [Delete]│   │
│ │ 3. Report Generator     │ 8 nodes │ [Edit] [Delete]│   │
│ └────────────────────────────────────────────────────┘   │
│                                                            │
└──────────────────────────────────────────────────────────┘
```

---

## 📊 Database Schema

### **Users Table**
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  name VARCHAR(255),
  is_admin BOOLEAN DEFAULT false,
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### **Streams Table**
```sql
CREATE TABLE streams (
  id UUID PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES users(id),
  name VARCHAR(255) NOT NULL,
  description TEXT,
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### **Nodes Table**
```sql
CREATE TABLE nodes (
  id UUID PRIMARY KEY,
  stream_id UUID NOT NULL REFERENCES streams(id),
  node_type VARCHAR(50) NOT NULL,
  config JSON,
  position_x INT,
  position_y INT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### **Connections Table**
```sql
CREATE TABLE connections (
  id UUID PRIMARY KEY,
  stream_id UUID NOT NULL REFERENCES streams(id),
  from_node_id UUID NOT NULL REFERENCES nodes(id),
  to_node_id UUID NOT NULL REFERENCES nodes(id),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## 🚀 API Endpoints Overview

### **Authentication**
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user

### **Streams**
- `GET /api/streams` - Get all user streams
- `POST /api/streams` - Create new stream
- `GET /api/streams/:id` - Get specific stream
- `PUT /api/streams/:id` - Update stream
- `DELETE /api/streams/:id` - Delete stream

### **Nodes**
- `POST /api/streams/:streamId/nodes` - Add node
- `DELETE /api/streams/:streamId/nodes/:nodeId` - Remove node
- `PUT /api/streams/:streamId/nodes/:nodeId` - Update node config

### **Connections**
- `POST /api/streams/:streamId/connections` - Create connection
- `DELETE /api/streams/:streamId/connections/:connectionId` - Delete connection

### **Admin**
- `GET /api/admin/users` - Get all users
- `PUT /api/admin/users/:userId/status` - Enable/disable user
- `GET /api/admin/stats` - Get system statistics

---

## 🎯 Node Types Available

1. **Trigger** - Start the automation (Email, Webhook, Timer, etc.)
2. **Action** - Perform an action (Send email, Post to Slack, etc.)
3. **Filter** - Conditional logic (If/Else)
4. **AI Agent** - AI-powered node (OpenAI, Ollama, etc.)
5. **Database** - Database operations (Read, Write, Update)
6. **Webhook** - Send/receive HTTP requests
7. **Transform** - Data transformation
8. **Delay** - Add delays between actions

---

## 💾 Environment Variables

### **Backend (.env)**
```
PORT=5000
DATABASE_URL=postgresql://user:password@db:5432/workflows
JWT_SECRET=your_super_secret_key_here
NODE_ENV=development
```

### **Frontend (.env.local)**
```
REACT_APP_API_URL=http://localhost:5000/api
```

---

## 🐳 Docker Commands

```bash
# Build and start all services
docker-compose up --build

# Start without rebuilding
docker-compose up

# Stop all services
docker-compose down

# View logs
docker-compose logs -f

# Access specific service logs
docker-compose logs -f backend
docker-compose logs -f frontend
```

---

## ✅ What This Gives You

✓ **Full-stack application** (Frontend + Backend + Database)
✓ **User authentication** with JWT tokens
✓ **Workflow builder** with drag-and-drop nodes
✓ **Node mechanics** (add, remove, link)
✓ **Admin panel** for user management
✓ **Docker containerization** for easy deployment
✓ **Scalable architecture** ready for VPS deployment
✓ **Custom branding** (your logo, colors, domain)

---

## 🔄 Next Steps

1. Create the folder structure
2. Initialize Node.js and React
3. Set up Docker files
4. Implement backend routes
5. Build frontend components
6. Connect frontend to backend
7. Test with Docker Compose
8. Deploy to VPS

AEJB KING!
