# Custom Workflow Automation Builder - Architecture Documentation

## Overview

The Custom Workflow Automation Builder is a white-label, self-hosted workflow automation platform designed to be similar to n8n. It provides a visual interface for creating, managing, and executing automation workflows with multiple node types and connections.

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Client Browser                           │
│                   (React Frontend)                           │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTP/HTTPS
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                    Nginx Reverse Proxy                       │
│              (Load Balancing & Routing)                      │
└──────────────────────────┬──────────────────────────────────┘
                           │
        ┌──────────────────┴──────────────────┐
        │                                     │
┌───────▼────────────┐            ┌──────────▼─────────┐
│  Frontend Service  │            │  Backend API       │
│  (React App)       │            │  (Express.js)      │
│  Port: 3000        │            │  Port: 5000        │
└────────────────────┘            └──────────┬─────────┘
                                             │
                                  ┌──────────▼─────────┐
                                  │  PostgreSQL DB     │
                                  │  Port: 5432        │
                                  └────────────────────┘
```

## Component Details

### Frontend (React)

**Location**: `/frontend`

#### Key Components

1. **App.js** - Main router and authentication state management
2. **Pages**:
   - `Login.js` - User authentication
   - `Register.js` - User registration
   - `Dashboard.js` - Stream management and creation
   - `StreamBuilder.js` - Workflow editor (main interface)
   - `Profile.js` - User profile and settings
   - `AdminDashboard.js` - Admin panel for user management

3. **Components**:
   - `Navbar.js` - Navigation header
   - `Canvas.js` - Visual workflow canvas with SVG rendering
   - `Sidebar.js` - Node palette for drag-and-drop

4. **Styling**:
   - Global styles in `index.css`
   - Component-specific CSS in `/styles` directory
   - Responsive design using CSS Grid and Flexbox

#### State Management

- Local component state with `useState`
- Authentication state in localStorage
- API calls via Axios

#### Routing

```
/login              - Login page
/register           - Registration page
/dashboard          - User dashboard
/stream/:streamId   - Workflow editor
/profile            - User profile
/admin              - Admin dashboard (admin only)
```

### Backend (Node.js/Express)

**Location**: `/backend`

#### Architecture

```
Backend Server (Express)
├── Routes
│   ├── auth.js       - Authentication endpoints
│   ├── streams.js    - Stream CRUD operations
│   ├── nodes.js      - Node operations
│   └── admin.js      - Admin operations
├── Models
│   ├── User.js       - User data model
│   └── Stream.js     - Stream/Workflow model
├── Middleware
│   └── auth.js       - JWT verification & admin check
└── index.js          - Server setup
```

#### API Structure

All API endpoints follow RESTful conventions:

```
POST   /api/auth/register           - Register user
POST   /api/auth/login              - Login user
POST   /api/auth/verify             - Verify token

GET    /api/streams                 - List user streams
POST   /api/streams                 - Create stream
GET    /api/streams/:streamId       - Get stream details
PUT    /api/streams/:streamId       - Update stream
DELETE /api/streams/:streamId       - Delete stream
POST   /api/streams/:streamId/execute - Execute stream

POST   /api/nodes/:streamId/add     - Add node
DELETE /api/nodes/:streamId/:nodeId - Remove node
PUT    /api/nodes/:streamId/:nodeId - Update node
POST   /api/nodes/:streamId/link    - Link nodes
DELETE /api/nodes/:streamId/connection/:connectionId - Remove connection

GET    /api/admin/users             - List users (admin)
GET    /api/admin/stats             - System stats (admin)
GET    /api/admin/users/:userId     - User details (admin)
PUT    /api/admin/users/:userId/status - Toggle user (admin)
PUT    /api/admin/users/:userId/admin - Toggle admin (admin)
```

#### Data Models

**User Model**
```javascript
{
  id: UUID,
  email: string,
  name: string,
  passwordHash: string (bcrypt),
  isAdmin: boolean,
  isActive: boolean,
  createdAt: timestamp,
  updatedAt: timestamp
}
```

**Stream Model**
```javascript
{
  id: UUID,
  name: string,
  userId: UUID,
  description: string,
  nodes: Array<Node>,
  connections: Array<Connection>,
  isActive: boolean,
  createdAt: timestamp,
  updatedAt: timestamp
}
```

**Node Structure**
```javascript
{
  id: UUID,
  type: string (trigger|action|filter|ai-agent|database|webhook|transform|delay),
  config: object,
  position: { x: number, y: number },
  createdAt: timestamp
}
```

**Connection Structure**
```javascript
{
  id: UUID,
  from: UUID (nodeId),
  to: UUID (nodeId),
  createdAt: timestamp
}
```

#### Authentication Flow

1. User registers with email/password
2. Password hashed with bcryptjs (10 rounds)
3. On login, password verified against hash
4. JWT token generated with userId and isAdmin claims
5. Token sent to client, stored in localStorage
6. Token included in Authorization header for protected routes
7. Backend verifies token signature and expiration

#### Authorization

- **authMiddleware**: Verifies JWT token, extracts userId
- **adminMiddleware**: Checks if user has isAdmin=true
- Stream operations: Verify userId matches stream owner
- Admin operations: Require adminMiddleware

### Database

**Type**: PostgreSQL (production) / In-memory Map (development)

#### Tables

```sql
-- Users table
CREATE TABLE users (
  id UUID PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  name VARCHAR(255),
  password_hash VARCHAR(255) NOT NULL,
  is_admin BOOLEAN DEFAULT false,
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Streams table
CREATE TABLE streams (
  id UUID PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES users(id),
  name VARCHAR(255) NOT NULL,
  description TEXT,
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Nodes table
CREATE TABLE nodes (
  id UUID PRIMARY KEY,
  stream_id UUID NOT NULL REFERENCES streams(id),
  type VARCHAR(50) NOT NULL,
  config JSONB,
  position_x INT,
  position_y INT,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Connections table
CREATE TABLE connections (
  id UUID PRIMARY KEY,
  stream_id UUID NOT NULL REFERENCES streams(id),
  from_node_id UUID NOT NULL REFERENCES nodes(id),
  to_node_id UUID NOT NULL REFERENCES nodes(id),
  created_at TIMESTAMP DEFAULT NOW()
);
```

### Docker Architecture

#### Services

1. **PostgreSQL Database**
   - Image: postgres:15-alpine
   - Port: 5432
   - Volume: postgres_data (persistent)
   - Health check: pg_isready

2. **Backend API**
   - Build: Dockerfile.backend
   - Port: 5000
   - Environment: NODE_ENV, JWT_SECRET, DATABASE_URL, CORS_ORIGIN
   - Depends on: db (healthy)

3. **Frontend**
   - Build: Dockerfile.frontend
   - Port: 3000
   - Multi-stage build (builder + production)
   - Depends on: backend

4. **Nginx Reverse Proxy**
   - Image: nginx:alpine
   - Port: 80
   - Config: nginx.conf
   - Routes: / → frontend, /api/ → backend

#### Build Process

**Backend Dockerfile**:
- Base: node:18-alpine
- Install dependencies
- Copy source code
- Expose port 5000
- Run: npm start

**Frontend Dockerfile**:
- Stage 1 (Builder): Build React app with npm
- Stage 2 (Production): Serve build with `serve` package
- Expose port 3000

## Security Architecture

### Authentication & Authorization

1. **Password Security**
   - Bcryptjs with 10 salt rounds
   - Never store plain passwords
   - Hash comparison for validation

2. **Token Security**
   - JWT with HS256 algorithm
   - 24-hour expiration
   - Signed with JWT_SECRET
   - Verified on every protected request

3. **CORS**
   - Configured to accept requests from frontend origin
   - Prevents unauthorized cross-origin requests

4. **Authorization**
   - User can only access their own streams
   - Admin operations require isAdmin flag
   - Stream ownership verified on every operation

### Input Validation

- Email format validation
- Password requirements
- Stream name validation
- Node type validation
- Position bounds checking

## Workflow Execution

### Current Implementation

The MVP includes a simulated execution endpoint that:
1. Validates stream ownership
2. Returns execution metadata
3. Reports number of nodes executed

### Future Enhancement

Real workflow execution would:
1. Validate workflow structure (all nodes connected)
2. Execute nodes in dependency order
3. Pass data between nodes
4. Handle errors and retries
5. Log execution history
6. Support async operations

## Scalability Considerations

### Current Limitations

- In-memory data storage (lost on restart)
- Single-threaded Node.js process
- No clustering or load balancing
- No caching layer

### Scaling Strategies

1. **Database**
   - Migrate to PostgreSQL with proper indexing
   - Implement connection pooling
   - Use read replicas for scaling reads

2. **Backend**
   - Use PM2 or clustering for multi-core
   - Implement Redis for session management
   - Add message queue (RabbitMQ/Kafka) for async tasks
   - Use CDN for static assets

3. **Frontend**
   - Implement code splitting and lazy loading
   - Use service workers for offline capability
   - Optimize bundle size
   - Implement caching strategies

4. **Monitoring**
   - Add logging (Winston/Morgan)
   - Implement APM (Application Performance Monitoring)
   - Set up alerts for errors and performance

## Development Workflow

### Local Development

```bash
# Backend
cd backend
npm install
npm run dev

# Frontend (in another terminal)
cd frontend
npm install
npm start
```

### Docker Development

```bash
cd docker
docker-compose up --build
```

### Testing

```bash
# Backend tests
cd backend
npm test

# Frontend tests
cd frontend
npm test
```

## Deployment

### Development Environment

- Local machine with Node.js and npm
- SQLite or PostgreSQL for database
- Frontend on port 3000, Backend on port 5000

### Production Environment

- Docker containers orchestrated with Docker Compose
- PostgreSQL database with persistent volumes
- Nginx reverse proxy for load balancing
- SSL/TLS certificates for HTTPS
- Environment variables for sensitive data

### CI/CD Pipeline

Recommended setup:
1. Git push triggers CI/CD
2. Run tests
3. Build Docker images
4. Push to registry
5. Deploy to production
6. Run smoke tests

## Monitoring & Logging

### Current State

- Console logs in backend
- Browser console logs in frontend

### Recommended Enhancements

1. **Logging**
   - Winston for backend logging
   - Structured logging (JSON format)
   - Log levels (error, warn, info, debug)
   - Log aggregation (ELK stack, Splunk)

2. **Monitoring**
   - Application metrics (requests, errors, latency)
   - Database metrics (connections, queries)
   - Infrastructure metrics (CPU, memory, disk)
   - Alerting on anomalies

3. **Tracing**
   - Distributed tracing for request flow
   - Performance profiling
   - Error tracking (Sentry, Rollbar)

## Future Enhancements

1. **Workflow Engine**
   - Real execution with proper node ordering
   - Data transformation between nodes
   - Error handling and retries
   - Scheduled execution

2. **Integrations**
   - Webhook support
   - Third-party API integrations
   - Database connectors
   - AI/ML integrations

3. **Advanced Features**
   - Workflow versioning
   - Collaboration features
   - Real-time updates
   - Workflow templates
   - Advanced scheduling

4. **Performance**
   - Caching layer (Redis)
   - Database optimization
   - Frontend optimization
   - CDN integration

5. **Security**
   - OAuth2/SSO support
   - Two-factor authentication
   - Encryption at rest
   - Audit logging
   - Rate limiting

---

This architecture provides a solid foundation for a scalable, secure workflow automation platform. The modular design allows for easy enhancement and customization.



AEJB KING