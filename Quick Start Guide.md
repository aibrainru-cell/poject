# Quick Start Guide

Get the Custom Workflow Automation Builder up and running in minutes.

## Option 1: Docker Compose (Recommended)

### Prerequisites
- Docker & Docker Compose installed
- 4GB RAM minimum

### Steps

```bash
# 1. Navigate to the docker directory
cd docker

# 2. Build and start all services
docker-compose up --build

# 3. Wait for all services to be healthy (2-3 minutes)
# You should see:
# workflow-db is healthy
# workflow-backend is running
# workflow-frontend is running

# 4. Open in browser
# Frontend: http://localhost:3000
# Backend API: http://localhost:5000/api
# Nginx Proxy: http://localhost:80
```

### First Time Setup

1. **Create Admin Account**
   - Go to http://localhost:3000
   - Click "Sign Up"
   - Enter email and password
   - Click "Sign Up"

2. **Create Your First Stream**
   - Click "Create New Stream"
   - Enter a name (e.g., "My First Automation")
   - Click "Create"

3. **Add Nodes**
   - Click "Edit" on your stream
   - Click on node types in the left sidebar
   - Drag nodes to position them
   - Click output (●) then input (●) to connect

4. **Run Your Stream**
   - Click "▶ Run Stream" to test
   - Click "💾 Save" to persist changes

## Option 2: Local Development

### Prerequisites
- Node.js 18+ and npm
- PostgreSQL 12+ (optional, uses in-memory storage by default)

### Backend Setup

```bash
cd backend

# Install dependencies
npm install

# Start development server
npm run dev

# Server runs on http://localhost:5000
```

### Frontend Setup (New Terminal)

```bash
cd frontend

# Install dependencies
npm install

# Start development server
npm start

# App opens at http://localhost:3000
```

## Test Credentials

For testing, you can use any email/password combination:

```
Email: test@example.com
Password: password123
```

## Common Tasks

### Create a Workflow

1. Go to Dashboard
2. Click "Create New Stream"
3. Enter stream name
4. Click "Create"
5. Click "Edit" to open the builder

### Add Nodes to Workflow

1. Open a stream in the builder
2. Click node types in the left sidebar:
   - **Trigger** (▶️) - Start point
   - **Action** (⚡) - Perform action
   - **Filter** (🔍) - Conditional logic
   - **AI Agent** (🤖) - AI integration
   - **Database** (💾) - DB operations
   - **Webhook** (🌐) - HTTP requests
   - **Transform** (🔄) - Data transformation
   - **Delay** (⏱️) - Add delays

### Connect Nodes

1. Click the output (●) on a node
2. Click the input (●) on another node
3. Connection is created

### Configure Nodes

1. Click on a node to select it
2. Right panel shows node settings
3. Edit JSON config as needed
4. Click "Save" to persist

### Delete Nodes

1. Click on a node to select it
2. Click "Delete Node" in right panel

### Execute Workflow

1. Click "▶ Run Stream" button
2. See execution results
3. Check console for any errors

### Admin Functions

1. Login as admin user
2. Click "Admin" in navbar
3. View system statistics
4. Manage users (enable/disable)

## Troubleshooting

### "Cannot connect to backend"

```bash
# Check if backend is running
curl http://localhost:5000/api/health

# If not running:
cd backend
npm run dev
```

### "Database connection error"

```bash
# If using Docker:
docker-compose logs db

# If using local PostgreSQL:
# Ensure PostgreSQL is running
# Check DATABASE_URL in .env
```

### "Port already in use"

```bash
# Find process using port 3000
lsof -i :3000

# Kill process
kill -9 <PID>

# Or use different port
PORT=3001 npm start
```

### "Module not found"

```bash
# Reinstall dependencies
rm -rf node_modules package-lock.json
npm install
```

## API Examples

### Register User

```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "password123",
    "name": "John Doe"
  }'
```

### Login

```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "password123"
  }'
```

### Create Stream

```bash
curl -X POST http://localhost:5000/api/streams \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{
    "name": "My Workflow",
    "description": "Test workflow"
  }'
```

### Add Node

```bash
curl -X POST http://localhost:5000/api/nodes/STREAM_ID/add \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{
    "nodeType": "trigger",
    "config": {},
    "position": {"x": 100, "y": 100}
  }'
```

## File Structure

```
custom_workflow_builder/
├── frontend/              # React app
│   ├── src/
│   │   ├── components/   # Reusable components
│   │   ├── pages/        # Page components
│   │   └── styles/       # CSS files
│   └── package.json
├── backend/              # Express API
│   ├── src/
│   │   ├── routes/       # API endpoints
│   │   ├── models/       # Data models
│   │   └── middleware/   # Auth middleware
│   └── package.json
├── docker/               # Docker setup
│   ├── Dockerfile.backend
│   ├── Dockerfile.frontend
│   ├── docker-compose.yml
│   └── nginx.conf
└── README.md
```

## Next Steps

1. **Explore the UI** - Create workflows and experiment
2. **Read Architecture** - See ARCHITECTURE.md for technical details
3. **Deploy** - Check DEPLOYMENT.md for production setup
4. **Customize** - Modify components and add features
5. **Integrate** - Connect with external APIs

## Useful Commands

```bash
# Docker commands
docker-compose up -d              # Start in background
docker-compose down               # Stop all services
docker-compose logs -f backend    # View backend logs
docker-compose restart backend    # Restart service
docker-compose ps                 # Show status

# NPM commands
npm install                       # Install dependencies
npm start                         # Start dev server
npm run build                     # Build for production
npm test                          # Run tests
npm run dev                       # Start with nodemon
```

## Getting Help

1. Check the README.md for detailed documentation
2. Review ARCHITECTURE.md for system design
3. Check logs for error messages
4. Verify environment variables are set
5. Ensure all services are running

## Next: Advanced Features

Once comfortable with basics:
- Implement real workflow execution
- Add database persistence
- Create workflow templates
- Integrate external APIs
- Add real-time collaboration
- Set up monitoring and logging

---

AEJB KING!
