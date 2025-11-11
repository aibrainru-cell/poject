# API Testing Guide

Complete guide for testing all API endpoints of the Custom Workflow Automation Builder.

## Prerequisites

- Backend running on http://localhost:5000
- curl, Postman, or similar HTTP client
- Valid JWT token (obtained after login)

## Authentication Endpoints

### 1. Register User

**Endpoint:** `POST /api/auth/register`

```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "testuser@example.com",
    "password": "password123",
    "name": "Test User"
  }'
```

**Expected Response:**
```json
{
  "message": "User registered successfully",
  "user": {
    "id": "uuid",
    "email": "testuser@example.com",
    "name": "Test User",
    "isAdmin": false,
    "isActive": true,
    "createdAt": "2024-01-01T00:00:00.000Z",
    "updatedAt": "2024-01-01T00:00:00.000Z"
  }
}
```

### 2. Login User

**Endpoint:** `POST /api/auth/login`

```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "testuser@example.com",
    "password": "password123"
  }'
```

**Expected Response:**
```json
{
  "message": "Login successful",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "uuid",
    "email": "testuser@example.com",
    "name": "Test User",
    "isAdmin": false,
    "isActive": true,
    "createdAt": "2024-01-01T00:00:00.000Z",
    "updatedAt": "2024-01-01T00:00:00.000Z"
  }
}
```

**Save the token for subsequent requests:**
```bash
export TOKEN="your_token_here"
```

### 3. Verify Token

**Endpoint:** `POST /api/auth/verify`

```bash
curl -X POST http://localhost:5000/api/auth/verify \
  -H "Authorization: Bearer $TOKEN"
```

**Expected Response:**
```json
{
  "valid": true,
  "user": {
    "userId": "uuid",
    "email": "testuser@example.com",
    "isAdmin": false,
    "iat": 1234567890,
    "exp": 1234654290
  }
}
```

## Stream Endpoints

### 1. Create Stream

**Endpoint:** `POST /api/streams`

```bash
curl -X POST http://localhost:5000/api/streams \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "name": "Email Notification Workflow",
    "description": "Send email notifications on trigger"
  }'
```

**Expected Response:**
```json
{
  "message": "Stream created successfully",
  "stream": {
    "id": "stream-uuid",
    "name": "Email Notification Workflow",
    "userId": "user-uuid",
    "description": "Send email notifications on trigger",
    "nodes": [],
    "connections": [],
    "isActive": true,
    "createdAt": "2024-01-01T00:00:00.000Z",
    "updatedAt": "2024-01-01T00:00:00.000Z"
  }
}
```

**Save the stream ID:**
```bash
export STREAM_ID="stream-uuid"
```

### 2. Get All Streams

**Endpoint:** `GET /api/streams`

```bash
curl -X GET http://localhost:5000/api/streams \
  -H "Authorization: Bearer $TOKEN"
```

**Expected Response:**
```json
{
  "count": 1,
  "streams": [
    {
      "id": "stream-uuid",
      "name": "Email Notification Workflow",
      "userId": "user-uuid",
      "description": "Send email notifications on trigger",
      "nodes": [],
      "connections": [],
      "isActive": true,
      "createdAt": "2024-01-01T00:00:00.000Z",
      "updatedAt": "2024-01-01T00:00:00.000Z"
    }
  ]
}
```

### 3. Get Specific Stream

**Endpoint:** `GET /api/streams/:streamId`

```bash
curl -X GET http://localhost:5000/api/streams/$STREAM_ID \
  -H "Authorization: Bearer $TOKEN"
```

**Expected Response:** (Same as create response)

### 4. Update Stream

**Endpoint:** `PUT /api/streams/:streamId`

```bash
curl -X PUT http://localhost:5000/api/streams/$STREAM_ID \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "name": "Updated Workflow Name",
    "description": "Updated description",
    "isActive": true
  }'
```

### 5. Delete Stream

**Endpoint:** `DELETE /api/streams/:streamId`

```bash
curl -X DELETE http://localhost:5000/api/streams/$STREAM_ID \
  -H "Authorization: Bearer $TOKEN"
```

**Expected Response:**
```json
{
  "message": "Stream deleted successfully"
}
```

### 6. Execute Stream

**Endpoint:** `POST /api/streams/:streamId/execute`

```bash
curl -X POST http://localhost:5000/api/streams/$STREAM_ID/execute \
  -H "Authorization: Bearer $TOKEN"
```

**Expected Response:**
```json
{
  "streamId": "stream-uuid",
  "executedAt": "2024-01-01T00:00:00.000Z",
  "status": "success",
  "nodesExecuted": 0,
  "message": "Stream executed with 0 nodes"
}
```

## Node Endpoints

### 1. Add Node to Stream

**Endpoint:** `POST /api/nodes/:streamId/add`

```bash
curl -X POST http://localhost:5000/api/nodes/$STREAM_ID/add \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "nodeType": "trigger",
    "config": {
      "triggerType": "webhook",
      "url": "/webhook/email"
    },
    "position": {
      "x": 100,
      "y": 100
    }
  }'
```

**Expected Response:**
```json
{
  "message": "Node added successfully",
  "node": {
    "id": "node-uuid",
    "type": "trigger",
    "config": {
      "triggerType": "webhook",
      "url": "/webhook/email"
    },
    "position": {
      "x": 100,
      "y": 100
    },
    "createdAt": "2024-01-01T00:00:00.000Z"
  }
}
```

**Save the node ID:**
```bash
export NODE_ID="node-uuid"
```

### 2. Update Node Configuration

**Endpoint:** `PUT /api/nodes/:streamId/:nodeId`

```bash
curl -X PUT http://localhost:5000/api/nodes/$STREAM_ID/$NODE_ID \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "config": {
      "triggerType": "webhook",
      "url": "/webhook/email",
      "method": "POST"
    }
  }'
```

### 3. Delete Node

**Endpoint:** `DELETE /api/nodes/:streamId/:nodeId`

```bash
curl -X DELETE http://localhost:5000/api/nodes/$STREAM_ID/$NODE_ID \
  -H "Authorization: Bearer $TOKEN"
```

**Expected Response:**
```json
{
  "message": "Node removed successfully"
}
```

## Connection Endpoints

### 1. Link Two Nodes

**Endpoint:** `POST /api/nodes/:streamId/link`

First, create two nodes:

```bash
# Create first node (trigger)
curl -X POST http://localhost:5000/api/nodes/$STREAM_ID/add \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "nodeType": "trigger",
    "config": {},
    "position": {"x": 0, "y": 0}
  }' | jq -r '.node.id' > node1.txt

# Create second node (action)
curl -X POST http://localhost:5000/api/nodes/$STREAM_ID/add \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "nodeType": "action",
    "config": {},
    "position": {"x": 200, "y": 0}
  }' | jq -r '.node.id' > node2.txt

# Link them
NODE1=$(cat node1.txt)
NODE2=$(cat node2.txt)

curl -X POST http://localhost:5000/api/nodes/$STREAM_ID/link \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d "{
    \"fromNodeId\": \"$NODE1\",
    \"toNodeId\": \"$NODE2\"
  }"
```

**Expected Response:**
```json
{
  "message": "Nodes linked successfully",
  "connection": {
    "id": "connection-uuid",
    "from": "node1-uuid",
    "to": "node2-uuid",
    "createdAt": "2024-01-01T00:00:00.000Z"
  }
}
```

### 2. Remove Connection

**Endpoint:** `DELETE /api/nodes/:streamId/connection/:connectionId`

```bash
curl -X DELETE http://localhost:5000/api/nodes/$STREAM_ID/connection/connection-uuid \
  -H "Authorization: Bearer $TOKEN"
```

## Admin Endpoints

### 1. Get All Users

**Endpoint:** `GET /api/admin/users` (Admin only)

```bash
curl -X GET http://localhost:5000/api/admin/users \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```

**Expected Response:**
```json
{
  "count": 2,
  "users": [
    {
      "id": "user-uuid",
      "email": "admin@example.com",
      "name": "Admin User",
      "isAdmin": true,
      "isActive": true,
      "createdAt": "2024-01-01T00:00:00.000Z"
    },
    {
      "id": "user-uuid-2",
      "email": "testuser@example.com",
      "name": "Test User",
      "isAdmin": false,
      "isActive": true,
      "createdAt": "2024-01-01T00:00:00.000Z"
    }
  ]
}
```

### 2. Get System Statistics

**Endpoint:** `GET /api/admin/stats` (Admin only)

```bash
curl -X GET http://localhost:5000/api/admin/stats \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```

**Expected Response:**
```json
{
  "totalUsers": 2,
  "activeUsers": 2,
  "totalStreams": 1,
  "totalNodes": 2,
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

### 3. Get User Details

**Endpoint:** `GET /api/admin/users/:userId` (Admin only)

```bash
curl -X GET http://localhost:5000/api/admin/users/user-uuid \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```

### 4. Toggle User Status

**Endpoint:** `PUT /api/admin/users/:userId/status` (Admin only)

```bash
curl -X PUT http://localhost:5000/api/admin/users/user-uuid/status \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -d '{
    "isActive": false
  }'
```

### 5. Toggle Admin Status

**Endpoint:** `PUT /api/admin/users/:userId/admin` (Admin only)

```bash
curl -X PUT http://localhost:5000/api/admin/users/user-uuid/admin \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -d '{
    "isAdmin": true
  }'
```

## Error Handling

### Common Error Responses

**401 Unauthorized - No Token**
```json
{
  "error": "No token provided"
}
```

**401 Unauthorized - Invalid Token**
```json
{
  "error": "Invalid or expired token"
}
```

**403 Forbidden - Admin Required**
```json
{
  "error": "Admin access required"
}
```

**404 Not Found**
```json
{
  "error": "Stream not found"
}
```

**400 Bad Request**
```json
{
  "error": "Stream name is required"
}
```

## Testing Workflow

Complete workflow test:

```bash
#!/bin/bash

# 1. Register user
REGISTER=$(curl -s -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "test123",
    "name": "Test User"
  }')

# 2. Login
LOGIN=$(curl -s -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "test123"
  }')

TOKEN=$(echo $LOGIN | jq -r '.token')
echo "Token: $TOKEN"

# 3. Create stream
STREAM=$(curl -s -X POST http://localhost:5000/api/streams \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "name": "Test Stream",
    "description": "Testing workflow"
  }')

STREAM_ID=$(echo $STREAM | jq -r '.stream.id')
echo "Stream ID: $STREAM_ID"

# 4. Add nodes
NODE1=$(curl -s -X POST http://localhost:5000/api/nodes/$STREAM_ID/add \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "nodeType": "trigger",
    "config": {},
    "position": {"x": 0, "y": 0}
  }' | jq -r '.node.id')

NODE2=$(curl -s -X POST http://localhost:5000/api/nodes/$STREAM_ID/add \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "nodeType": "action",
    "config": {},
    "position": {"x": 200, "y": 0}
  }' | jq -r '.node.id')

echo "Node 1: $NODE1"
echo "Node 2: $NODE2"

# 5. Link nodes
curl -s -X POST http://localhost:5000/api/nodes/$STREAM_ID/link \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d "{
    \"fromNodeId\": \"$NODE1\",
    \"toNodeId\": \"$NODE2\"
  }" | jq .

# 6. Execute stream
curl -s -X POST http://localhost:5000/api/streams/$STREAM_ID/execute \
  -H "Authorization: Bearer $TOKEN" | jq .

echo "✅ Workflow test completed!"
```

## Performance Testing

### Load Testing with Apache Bench

```bash
# Test API endpoint
ab -n 1000 -c 10 http://localhost:5000/api/health

# Results show:
# - Requests per second
# - Response time
# - Throughput
```

### Load Testing with wrk

```bash
# Install wrk
brew install wrk  # macOS
apt-get install wrk  # Ubuntu

# Test endpoint
wrk -t4 -c100 -d30s http://localhost:5000/api/health
```

## Postman Collection

Import this into Postman:

```json
{
  "info": {
    "name": "Workflow Builder API",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "item": [
    {
      "name": "Auth",
      "item": [
        {
          "name": "Register",
          "request": {
            "method": "POST",
            "url": "{{base_url}}/api/auth/register",
            "body": {
              "mode": "raw",
              "raw": "{\"email\": \"test@example.com\", \"password\": \"test123\", \"name\": \"Test\"}"
            }
          }
        },
        {
          "name": "Login",
          "request": {
            "method": "POST",
            "url": "{{base_url}}/api/auth/login",
            "body": {
              "mode": "raw",
              "raw": "{\"email\": \"test@example.com\", \"password\": \"test123\"}"
            }
          }
        }
      ]
    }
  ]
}
```

---

For more information, see README.md and ARCHITECTURE.md
