# Custom Workflow Automation Builder

A white-label, self-hosted workflow automation platform similar to n8n. Build, manage, and execute complex automation workflows with a visual drag-and-drop interface.

## Features

- **Visual Workflow Builder**: Drag-and-drop interface for creating automation workflows
- **Multiple Node Types**: Trigger, Action, Filter, AI Agent, Database, Webhook, Transform, Delay
- **User Authentication**: Secure JWT-based authentication system
- **Admin Dashboard**: Manage users, view system statistics, and monitor activity
- **Stream Management**: Create, edit, and delete automation workflows (streams)
- **Node Linking**: Connect nodes to create complex automation logic
- **Self-Hosted**: Deploy on your own infrastructure with Docker

## Architecture

```
custom_workflow_builder/
├── frontend/              # React.js frontend application
│   ├── src/
│   │   ├── components/   # Reusable React components
│   │   ├── pages/        # Page components (Dashboard, StreamBuilder, etc.)
│   │   ├── styles/       # CSS stylesheets
│   │   ├── App.js        # Main app component with routing
│   │   └── index.js      # React entry point
│   ├── public/           # Static assets
│   └── package.json      # Frontend dependencies
├── backend/              # Node.js/Express backend API
│   ├── src/
│   │   ├── routes/       # API route handlers
│   │   ├── models/       # Data models (User, Stream)
│   │   ├── middleware/   # Authentication & authorization
│   │   └── index.js      # Express server setup
│   ├── .env              # Environment variables
│   └── package.json      # Backend dependencies
├── docker/               # Docker configuration
│   ├── Dockerfile.backend
│   ├── Dockerfile.frontend
│   ├── docker-compose.yml
│   └── nginx.conf
└── README.md
```

## Tech Stack

- **Frontend**: React 18, React Router, Axios, CSS3
- **Backend**: Node.js, Express.js, JWT, bcryptjs
- **Database**: PostgreSQL (production) / In-memory (development)
- **Authentication**: JWT tokens with bcrypt password hashing
- **Containerization**: Docker & Docker Compose
- **Reverse Proxy**: Nginx

## Quick Start

### Prerequisites

- Docker & Docker Compose
- Node.js 18+ (for local development)
- npm or yarn

### Option 1: Docker Compose (Recommended)

```bash
# Navigate to the docker directory
cd docker

# Build and start all services
docker-compose up --build

# Services will be available at:
# Frontend: http://localhost:3000
# Backend API: http://localhost:5000
# Nginx Proxy: http://localhost:80
```

### Option 2: Local Development

#### Backend Setup

```bash
cd backend

# Install dependencies
npm install

# Create .env file (already provided)
# PORT=5000
# NODE_ENV=development
# JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
# DATABASE_URL=postgresql://user:password@localhost:5432/workflows
# CORS_ORIGIN=http://localhost:3000

# Start the backend server
npm run dev
```

#### Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Start the development server
npm start

# Frontend will open at http://localhost:3000
```

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/verify` - Verify JWT token

### Streams (Workflows)
- `GET /api/streams` - Get all user streams
- `POST /api/streams` - Create a new stream
- `GET /api/streams/:streamId` - Get specific stream
- `PUT /api/streams/:streamId` - Update stream
- `DELETE /api/streams/:streamId` - Delete stream
- `POST /api/streams/:streamId/execute` - Execute stream

### Nodes
- `POST /api/nodes/:streamId/add` - Add node to stream
- `DELETE /api/nodes/:streamId/:nodeId` - Remove node
- `PUT /api/nodes/:streamId/:nodeId` - Update node config
- `POST /api/nodes/:streamId/link` - Link two nodes
- `DELETE /api/nodes/:streamId/connection/:connectionId` - Remove connection

### Admin
- `GET /api/admin/users` - Get all users (admin only)
- `GET /api/admin/stats` - Get system statistics (admin only)
- `GET /api/admin/users/:userId` - Get user details (admin only)
- `PUT /api/admin/users/:userId/status` - Enable/disable user (admin only)
- `PUT /api/admin/users/:userId/admin` - Promote/demote admin (admin only)

## Node Types

1. **Trigger** (▶️) - Start the workflow
2. **Action** (⚡) - Perform an action
3. **Filter** (🔍) - Conditional logic
4. **AI Agent** (🤖) - AI-powered node
5. **Database** (💾) - Database operations
6. **Webhook** (🌐) - HTTP requests
7. **Transform** (🔄) - Data transformation
8. **Delay** (⏱️) - Add delays

## User Guide

### Creating a Workflow

1. **Login** to your account at `http://localhost:3000`
2. **Click "Create New Stream"** on the Dashboard
3. **Enter a stream name** and click Create
4. **Open the stream** to edit it
5. **Add nodes** by clicking on node types in the left sidebar
6. **Connect nodes** by linking them together
7. **Configure each node** using the right panel
8. **Save** your workflow
9. **Execute** to test the workflow

### Admin Panel

1. Navigate to `/admin` (admin users only)
2. View system statistics (total users, streams, nodes)
3. Manage users (enable/disable, promote to admin)
4. Monitor system health

## Environment Variables

### Backend (.env)
```
PORT=5000
NODE_ENV=development
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
DATABASE_URL=postgresql://user:password@db:5432/workflows
CORS_ORIGIN=http://localhost:3000
```

### Frontend
Set via `docker-compose.yml`:
```
REACT_APP_API_URL=http://localhost:5000/api
```

## Production Deployment

### Using Docker Compose

```bash
# Update environment variables in docker-compose.yml
# Change JWT_SECRET to a strong random string
# Update DATABASE_URL for production database
# Update CORS_ORIGIN to your domain

# Build and run
docker-compose -f docker/docker-compose.yml up -d

# Access via Nginx reverse proxy on port 80
```

### Scaling Considerations

1. **Database**: Switch from in-memory storage to PostgreSQL
2. **Load Balancing**: Use multiple backend instances behind Nginx
3. **Caching**: Implement Redis for session management
4. **Security**: 
   - Use HTTPS/SSL certificates
   - Implement rate limiting
   - Add CSRF protection
   - Validate all inputs

## Development

### Adding a New Node Type

1. Update `NODE_TYPES` in `/frontend/src/components/Sidebar.js`
2. Handle the new type in the backend routes
3. Add configuration UI in the node panel

### Modifying the Database Schema

1. Edit the models in `/backend/src/models/`
2. Update the database migrations
3. Restart the backend service

## Troubleshooting

### Backend won't start
```bash
# Check logs
docker-compose logs backend

# Ensure PostgreSQL is running
docker-compose logs db
```

### Frontend can't connect to API
- Check CORS_ORIGIN in backend .env
- Verify API_URL in frontend environment
- Check network connectivity between containers

### Database connection issues
```bash
# Reset database
docker-compose down -v
docker-compose up --build
```

## Security Notes

⚠️ **Important**: This is an MVP. Before production deployment:

1. Change the JWT_SECRET to a strong random string
2. Use HTTPS/SSL certificates
3. Implement rate limiting on API endpoints
4. Add input validation and sanitization
5. Use a production-grade database
6. Implement proper error handling and logging
7. Add comprehensive test coverage
8. Implement backup and disaster recovery

## License

MIT License - Feel free to use and modify for your needs.

## Support

For issues, feature requests, or questions:
1. Check the troubleshooting section
2. Review API documentation
3. Check backend/frontend logs for errors
4. Ensure all environment variables are set correctly

## Roadmap

- [ ] Database persistence (PostgreSQL integration)
- [ ] Workflow execution engine
- [ ] Webhook integrations
- [ ] AI agent integration
- [ ] Real-time collaboration
- [ ] Workflow versioning
- [ ] Audit logs
- [ ] Advanced scheduling
- [ ] Workflow templates
- [ ] Mobile app

---

AEJB KING!
