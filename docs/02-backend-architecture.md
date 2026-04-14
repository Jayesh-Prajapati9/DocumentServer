# OnlyOffice Document Server - Backend Architecture

## Table of Contents
1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Core Services](#core-services)
4. [Callback Mechanism](#callback-mechanism)
5. [Document Processing](#document-processing)
6. [Collaboration System](#collaboration-system)
7. [Storage and Database](#storage-and-database)
8. [Security](#security)

---

## Overview

The OnlyOffice Document Server backend is a Node.js-based server infrastructure that handles document processing, real-time collaboration, file conversion, and integration with client applications through a comprehensive callback system.

### Key Technologies
- **Runtime**: Node.js (v8.0.0+)
- **Web Framework**: Express.js
- **Real-time Communication**: Socket.IO / SockJS
- **Message Queue**: RabbitMQ / ActiveMQ
- **Database**: PostgreSQL / MySQL / MSSQL / Oracle
- **Cache**: Redis
- **Document Processing**: C++ core libraries (x2t converter)

### Directory Structure
```
server/
├── Common/                      # Shared utilities
│   ├── sources/
│   │   ├── commondefines.js    # Constants and definitions
│   │   ├── logger.js           # Logging system
│   │   ├── utils.js            # Utility functions
│   │   ├── operationContext.js # Request context
│   │   ├── license.js          # License management
│   │   └── storage/            # Storage abstraction
│   └── config/                 # Configuration files
│       ├── default.json        # Default configuration
│       ├── production-linux.json
│       └── production-windows.json
├── DocService/                  # Document collaboration service
│   └── sources/
│       ├── server.js           # Express server setup
│       ├── DocsCoServer.js     # Collaboration server
│       ├── canvasservice.js    # Rendering service
│       ├── converterservice.js # Conversion requests
│       ├── taskresult.js       # Callback management
│       ├── utilsDocService.js  # Service utilities
│       └── databaseConnectors/ # Database implementations
├── FileConverter/               # File conversion service
│   └── sources/
│       ├── converter.js        # Conversion logic
│       └── convertermaster.js  # Conversion orchestration
└── schema/                      # Database schemas
    ├── mysql/
    ├── postgresql/
    └── mssql/
```

---

## Architecture

### Service Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Client Application                    │
│              (Web Browser / Mobile App)                  │
└─────────────────────────────────────────────────────────┘
                          ↓ ↑
                    HTTP / WebSocket
                          ↓ ↑
┌─────────────────────────────────────────────────────────┐
│                   Document Service                       │
│  (DocService - Port 8000)                               │
│  - Collaboration Server (DocsCoServer.js)               │
│  - Canvas Service (Rendering)                           │
│  - File Upload Service                                  │
└─────────────────────────────────────────────────────────┘
                          ↓ ↑
                    RabbitMQ / Redis
                          ↓ ↑
┌─────────────────────────────────────────────────────────┐
│                 File Converter Service                   │
│  (FileConverter)                                        │
│  - Format conversion (DOCX, PDF, etc.)                  │
│  - Document assembly                                    │
└─────────────────────────────────────────────────────────┘
                          ↓ ↑
┌─────────────────────────────────────────────────────────┐
│                    Storage Layer                         │
│  - File System / S3 / Azure Blob                        │
│  - Database (PostgreSQL / MySQL)                        │
│  - Redis Cache                                          │
└─────────────────────────────────────────────────────────┘
                          ↓
                    HTTP Callback
                          ↓
┌─────────────────────────────────────────────────────────┐
│                 Client Backend Server                    │
│  (Your Application - Receives Callbacks)                │
└─────────────────────────────────────────────────────────┘
```

### Request Flow

1. **Document Open**:
   - Client requests document from application
   - Application generates config with `callbackUrl`
   - Client loads editor with document URL
   - Document Server downloads document
   - Document Server opens WebSocket for collaboration

2. **Document Edit**:
   - User makes changes in editor
   - Changes sent via WebSocket to Document Server
   - Changes broadcast to other collaborators
   - Changes stored in memory/Redis

3. **Document Save**:
   - Auto-save timer triggers or user clicks save
   - Document Server assembles changes
   - Converted document sent to storage
   - **Callback sent to client's `callbackUrl`**

---

## Core Services

### 1. Document Service (DocService)

**File**: `server/DocService/sources/server.js`

The main Express server handling HTTP requests and WebSocket connections:

```javascript
const express = require('express');
const http = require('http');
const docsCoServer = require('./DocsCoServer');
const converterService = require('./converterservice');
const canvasService = require('./canvasservice');
const fileUploaderService = require('./fileuploaderservice');

const app = express();
const server = http.createServer(app);

// Middleware
app.use(bodyParser.json());
app.use(bodyParser.urlencoded({ extended: true }));

// Routes
app.post('/coauthoring/CommandService.ashx', docsCoServer.commandFromServer);
app.get('/healthcheck', healthCheck);

// Converter endpoints
app.post('/ConvertService.ashx', converterService.convertXml);

// File upload
app.post('/uploadimage/:docid', fileUploaderService.uploadImageFile);

// Start server
server.listen(8000, function() {
    console.log('Document Server listening on port 8000');
});
```

### 2. Collaboration Server (DocsCoServer)

**File**: `server/DocService/sources/DocsCoServer.js`

Manages real-time collaboration:

**Key Features**:
- WebSocket connection management
- User presence tracking
- Document locking mechanism
- Change broadcasting
- Chat functionality

**Connection Lifecycle**:
```javascript
// User connects
onConnect(socket, docId, userId) {
    // Add user to document session
    // Send current document state
    // Notify other users
}

// User sends changes
onChanges(socket, changes) {
    // Validate changes
    // Store in memory/Redis
    // Broadcast to other users
    // Trigger auto-save if needed
}

// User disconnects
onDisconnect(socket) {
    // Remove user from session
    // Release locks
    // Notify other users
    // Trigger save if last user
}
```

**Co-editing Modes**:

1. **Fast Mode** (default for editing):
   - Changes sent immediately
   - Real-time collaboration
   - Auto-save every 5 seconds (configurable)

2. **Strict Mode** (default for viewing):
   - Changes saved explicitly
   - Document locked during editing
   - Manual save required

### 3. Converter Service

**File**: `server/FileConverter/sources/converter.js`

Handles document format conversion:

**Supported Conversions**:
- DOCX ↔ DOC, RTF, TXT, PDF, HTML, EPUB
- XLSX ↔ XLS, CSV, PDF
- PPTX ↔ PPT, PDF

**Conversion Process**:
```javascript
async function convert(ctx, task) {
    // 1. Download source file
    const sourceFile = await downloadFile(task.url);
    
    // 2. Call x2t converter (C++ binary)
    const result = await executeConverter(sourceFile, task.format);
    
    // 3. Upload converted file to storage
    const outputUrl = await uploadFile(result);
    
    // 4. Send response
    return {
        fileUrl: outputUrl,
        fileType: task.format
    };
}
```

### 4. Canvas Service

**File**: `server/DocService/sources/canvasservice.js`

Generates document thumbnails and previews:

```javascript
// Generate thumbnail
app.post('/canvas-service', async (req, res) => {
    const { docId, pageNum, width, height } = req.body;
    
    // Render page to image
    const thumbnail = await renderPage(docId, pageNum, width, height);
    
    res.send(thumbnail);
});
```

---

## Callback Mechanism

### Overview

The callback mechanism is how OnlyOffice Document Server communicates document events back to your application. This is **critical for document persistence**.

### Callback URL Configuration

**Set in editor config**:
```javascript
editorConfig: {
    callbackUrl: "https://your-app.com/api/onlyoffice/callback"
}
```

### Callback Request Format

**File**: `server/DocService/sources/taskresult.js`

OnlyOffice sends POST requests to your `callbackUrl`:

```json
{
    "key": "document_key",
    "status": 2,
    "url": "https://documentserver.com/cache/files/document.docx",
    "changesurl": "https://documentserver.com/cache/files/changes.zip",
    "history": {
        "serverVersion": "8.0.0",
        "changes": [...]
    },
    "users": ["user_id_1", "user_id_2"],
    "actions": [
        {
            "type": 0,
            "userid": "user_id_1"
        }
    ],
    "lastsave": "2024-01-15T10:30:00.000Z",
    "notmodified": false,
    "token": "jwt_token_if_enabled"
}
```

### Callback Status Codes

| Status | Name | Description | Action Required |
|--------|------|-------------|-----------------|
| 0 | NotFound | Document not found | Log error |
| 1 | Editing | Document is being edited | No action |
| 2 | MustSave | Document ready for saving | **Download and save document** |
| 3 | Corrupted | Document save error | Log error, notify user |
| 4 | Closed | Document closed with no changes | No action |
| 6 | MustForceSave | Forced save initiated | **Download and save document** |
| 7 | CorruptedForceSave | Forced save error | Log error |

### Implementing Callback Handler

**Your backend must implement this endpoint**:

```javascript
// Express.js example
app.post('/api/onlyoffice/callback', async (req, res) => {
    const { key, status, url, users } = req.body;
    
    try {
        // Verify JWT token if enabled
        if (req.body.token) {
            const verified = verifyJWT(req.body.token);
            if (!verified) {
                return res.status(403).json({ error: 0 });
            }
        }
        
        // Handle different statuses
        switch (status) {
            case 1: // Editing
                console.log(`Document ${key} is being edited by:`, users);
                break;
                
            case 2: // MustSave
            case 6: // MustForceSave
                // Download document from url
                const document = await downloadDocument(url);
                
                // Save to your storage
                await saveDocument(key, document);
                
                // Download change history if needed
                if (req.body.changesurl) {
                    const changes = await downloadDocument(req.body.changesurl);
                    await saveChanges(key, changes);
                }
                
                console.log(`Document ${key} saved successfully`);
                break;
                
            case 3: // Corrupted
            case 7: // CorruptedForceSave
                console.error(`Document ${key} save failed`);
                // Notify user of error
                break;
                
            case 4: // Closed
                console.log(`Document ${key} closed without changes`);
                break;
        }
        
        // MUST return success response
        res.json({ error: 0 });
        
    } catch (error) {
        console.error('Callback error:', error);
        // Return error code
        res.json({ error: 1 });
    }
});
```

### Callback Response

**Your endpoint MUST respond with**:

```json
{
    "error": 0
}
```

- `error: 0` = Success
- `error: 1` = Error (OnlyOffice will retry)

### Callback Retry Logic

**File**: `server/Common/config/default.json`

```json
{
    "services": {
        "CoAuthoring": {
            "callbackBackoffOptions": {
                "retries": 3,
                "timeout": {
                    "factor": 2,
                    "minTimeout": 1000,
                    "maxTimeout": 2147483647
                },
                "httpStatus": "429,500-599"
            }
        }
    }
}
```

OnlyOffice will retry callbacks on:
- Network errors
- HTTP 429 (Too Many Requests)
- HTTP 500-599 (Server errors)
- No response from your server

### Callback Security

**JWT Token Protection**:

Enable JWT for callbacks:

```json
{
    "services": {
        "CoAuthoring": {
            "token": {
                "enable": {
                    "request": {
                        "outbox": true
                    }
                },
                "outbox": {
                    "algorithm": "HS256",
                    "expires": "5m"
                }
            },
            "secret": {
                "outbox": {
                    "string": "your-secret-key"
                }
            }
        }
    }
}
```

Verify JWT in your callback handler:

```javascript
const jwt = require('jsonwebtoken');

function verifyCallback(req) {
    const token = req.body.token;
    const secret = 'your-secret-key';
    
    try {
        const decoded = jwt.verify(token, secret);
        return decoded;
    } catch (error) {
        console.error('JWT verification failed:', error);
        return null;
    }
}
```

### Callback Timeout Configuration

```json
{
    "services": {
        "CoAuthoring": {
            "server": {
                "callbackRequestTimeout": {
                    "connectionAndInactivity": "10m",
                    "wholeCycle": "10m"
                }
            }
        }
    }
}
```

---

## Document Processing

### Document Lifecycle

```
┌─────────────┐
│   Upload    │
└──────┬──────┘
       │
       ↓
┌─────────────┐
│   Convert   │ ← If needed (DOC → DOCX)
└──────┬──────┘
       │
       ↓
┌─────────────┐
│    Open     │ ← Load in editor
└──────┬──────┘
       │
       ↓
┌─────────────┐
│    Edit     │ ← Real-time collaboration
└──────┬──────┘
       │
       ↓
┌─────────────┐
│  Auto-Save  │ ← Periodic saves
└──────┬──────┘
       │
       ↓
┌─────────────┐
│  Callback   │ ← Notify your app
└──────┬──────┘
       │
       ↓
┌─────────────┐
│    Close    │
└─────────────┘
```

### Document Key Management

**File**: `server/DocService/sources/taskresult.js`

The document `key` is critical:

```javascript
// Key format
const key = `${documentId}_${version}_${timestamp}`;

// Example
const key = "doc123_v2_1705315200000";
```

**Key Rules**:
1. Must be unique for each document version
2. Same key = same document version
3. Change key to force reload
4. Max length: 128 characters
5. Allowed characters: a-z, A-Z, 0-9, -, _, .

### Change Tracking

**File**: `server/DocService/sources/database.js`

Changes are stored in database:

```sql
CREATE TABLE doc_changes (
    id SERIAL PRIMARY KEY,
    tenant VARCHAR(255),
    doc_id VARCHAR(255),
    change_id INTEGER,
    user_id VARCHAR(255),
    user_id_original VARCHAR(255),
    user_name VARCHAR(255),
    change_data TEXT,
    change_date TIMESTAMP
);
```

**Change Format**:
```json
{
    "changes": [
        {
            "created": "2024-01-15T10:30:00.000Z",
            "user": {
                "id": "user_id",
                "name": "John Doe"
            },
            "data": "base64_encoded_change_data"
        }
    ]
}
```

### Document Assembly

When saving, OnlyOffice:

1. Collects all changes from Redis/memory
2. Applies changes to base document
3. Generates new document version
4. Uploads to storage
5. Sends callback with download URL

**Configuration**:

```json
{
    "services": {
        "CoAuthoring": {
            "server": {
                "assemblyFormatAsOrigin": true,
                "savetimeoutdelay": 5000
            },
            "autoAssembly": {
                "enable": false,
                "interval": "5m",
                "step": "1m"
            }
        }
    }
}
```

---

## Collaboration System

### User Sessions

**File**: `server/DocService/sources/editorDataMemory.js`

Each document maintains active user sessions:

```javascript
class DocumentSession {
    constructor(docId) {
        this.docId = docId;
        this.users = new Map();  // userId -> UserConnection
        this.locks = new Map();  // elementId -> userId
        this.changes = [];
        this.lastSave = Date.now();
    }
    
    addUser(userId, connection) {
        this.users.set(userId, connection);
        this.broadcastUserJoined(userId);
    }
    
    removeUser(userId) {
        this.users.delete(userId);
        this.releaseLocks(userId);
        this.broadcastUserLeft(userId);
    }
}
```

### Locking Mechanism

To prevent conflicts, elements are locked:

```javascript
// User requests lock
socket.on('getLock', (elementId) => {
    if (!session.isLocked(elementId)) {
        session.lock(elementId, userId);
        socket.emit('lockAcquired', elementId);
    } else {
        socket.emit('lockDenied', elementId);
    }
});

// User releases lock
socket.on('releaseLock', (elementId) => {
    session.unlock(elementId, userId);
    socket.broadcast.emit('lockReleased', elementId);
});
```

**Lock Types**:
- Paragraph lock
- Table lock
- Image lock
- Header/Footer lock

### Change Broadcasting

**File**: `server/DocService/sources/DocsCoServer.js`

```javascript
// User sends changes
socket.on('saveChanges', (changes) => {
    // Store changes
    session.addChanges(userId, changes);
    
    // Broadcast to other users
    socket.broadcast.to(docId).emit('authChanges', {
        user: userId,
        changes: changes
    });
    
    // Trigger auto-save if needed
    if (shouldAutoSave(session)) {
        triggerSave(docId);
    }
});
```

### Presence System

Track user activity:

```javascript
// Heartbeat every 30 seconds
setInterval(() => {
    socket.emit('heartbeat');
}, 30000);

// Update last seen
socket.on('heartbeat', () => {
    session.updateUserActivity(userId);
});

// Remove inactive users
setInterval(() => {
    session.removeInactiveUsers(5 * 60 * 1000); // 5 minutes
}, 60000);
```

### Chat System

Built-in chat for collaborators:

```javascript
// Send message
socket.on('sendMessage', (message) => {
    const chatMessage = {
        userId: userId,
        userName: userName,
        message: message,
        timestamp: Date.now()
    };
    
    // Store in Redis
    redis.lpush(`chat:${docId}`, JSON.stringify(chatMessage));
    
    // Broadcast to all users
    io.to(docId).emit('chatMessage', chatMessage);
});

// Get message history
socket.on('getMessages', async () => {
    const messages = await redis.lrange(`chat:${docId}`, 0, 100);
    socket.emit('chatHistory', messages);
});
```

---

## Storage and Database

### Storage Abstraction

**File**: `server/Common/sources/storage/storage-base.js`

OnlyOffice supports multiple storage backends:

```javascript
// File System
{
    "storage": {
        "name": "storage-fs",
        "fs": {
            "folderPath": "/var/www/onlyoffice/Data",
            "urlExpires": 900
        }
    }
}

// Amazon S3
{
    "storage": {
        "name": "storage-s3",
        "region": "us-east-1",
        "endpoint": "https://s3.amazonaws.com",
        "bucketName": "onlyoffice-docs",
        "accessKeyId": "YOUR_ACCESS_KEY",
        "secretAccessKey": "YOUR_SECRET_KEY"
    }
}

// Azure Blob Storage
{
    "storage": {
        "name": "storage-az",
        "endpoint": "https://account.blob.core.windows.net",
        "bucketName": "onlyoffice",
        "accessKeyId": "account_name",
        "secretAccessKey": "account_key"
    }
}
```

### Database Schema

**File**: `server/schema/postgresql/createdb.sql`

**doc_changes table**:
```sql
CREATE TABLE doc_changes (
    id SERIAL PRIMARY KEY,
    tenant VARCHAR(255) DEFAULT '',
    doc_id VARCHAR(255) NOT NULL,
    change_id INTEGER NOT NULL,
    user_id VARCHAR(255) NOT NULL,
    user_id_original VARCHAR(255) NOT NULL,
    user_name VARCHAR(255) NOT NULL,
    change_data TEXT,
    change_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(tenant, doc_id, change_id)
);
```

**task_result table**:
```sql
CREATE TABLE task_result (
    id SERIAL PRIMARY KEY,
    tenant VARCHAR(255) DEFAULT '',
    key VARCHAR(255) NOT NULL,
    status INTEGER NOT NULL,
    status_info INTEGER NOT NULL,
    last_open_date TIMESTAMP,
    creation_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    user_index INTEGER NOT NULL,
    change_id INTEGER NOT NULL,
    callback TEXT,
    baseurl TEXT,
    password TEXT,
    additional TEXT,
    UNIQUE(tenant, key)
);
```

### Redis Cache

**File**: `server/Common/config/default.json`

```json
{
    "services": {
        "CoAuthoring": {
            "redis": {
                "host": "127.0.0.1",
                "port": 6379,
                "prefix": "ds:",
                "options": {}
            },
            "expire": {
                "saveLock": 60,
                "presence": 300,
                "locks": 604800,
                "changeindex": 86400,
                "message": 86400,
                "lastsave": 604800,
                "forcesave": 604800,
                "saved": 3600,
                "files": 86400
            }
        }
    }
}
```

**Redis Keys**:
- `ds:locks:{docId}` - Document locks
- `ds:changes:{docId}` - Pending changes
- `ds:presence:{docId}` - Active users
- `ds:chat:{docId}` - Chat messages
- `ds:callback:{docId}` - Callback URLs

### Message Queue (RabbitMQ)

**File**: `server/Common/config/default.json`

```json
{
    "rabbitmq": {
        "url": "amqp://localhost:5672",
        "queueconverttask": {
            "name": "ds.converttask6",
            "options": {
                "durable": true,
                "maxPriority": 6
            }
        },
        "queueconvertresponse": {
            "name": "ds.convertresponse",
            "options": {
                "durable": true
            }
        }
    }
}
```

**Queue Usage**:
- Conversion tasks
- Delayed operations
- Background jobs
- Inter-service communication

---

## Security

### JWT Token Authentication

**File**: `server/DocService/sources/DocsCoServer.js`

```javascript
// Verify JWT token
async function checkJwt(ctx, token, secretType) {
    const secret = getSecret(secretType);
    
    try {
        const decoded = jwt.verify(token, secret, {
            algorithms: ['HS256'],
            clockTolerance: 60
        });
        
        return {
            decoded: decoded,
            description: 'success'
        };
    } catch (error) {
        return {
            decoded: null,
            description: error.message
        };
    }
}
```

**Token Types**:

1. **Browser Token** (from client to server):
```json
{
    "document": {
        "key": "doc_key",
        "url": "https://example.com/doc.docx"
    },
    "editorConfig": {
        "user": {
            "id": "user_id",
            "name": "John Doe"
        },
        "callbackUrl": "https://example.com/callback"
    }
}
```

2. **Outbox Token** (from server to client):
```json
{
    "key": "doc_key",
    "status": 2,
    "url": "https://documentserver.com/file.docx"
}
```

### Configuration

```json
{
    "services": {
        "CoAuthoring": {
            "token": {
                "enable": {
                    "browser": true,
                    "request": {
                        "inbox": true,
                        "outbox": true
                    }
                },
                "inbox": {
                    "header": "Authorization",
                    "prefix": "Bearer "
                },
                "outbox": {
                    "algorithm": "HS256",
                    "expires": "5m"
                }
            },
            "secret": {
                "browser": {
                    "string": "your-secret-key"
                },
                "inbox": {
                    "string": "your-secret-key"
                },
                "outbox": {
                    "string": "your-secret-key"
                }
            }
        }
    }
}
```

### IP Filtering

```json
{
    "services": {
        "CoAuthoring": {
            "ipfilter": {
                "rules": [
                    {"address": "192.168.1.0/24", "allowed": true},
                    {"address": "*", "allowed": false}
                ],
                "useforrequest": true,
                "errorcode": 403
            }
        }
    }
}
```

### Request Filtering

```json
{
    "services": {
        "CoAuthoring": {
            "request-filtering-agent": {
                "allowPrivateIPAddress": false,
                "allowMetaIPAddress": false
            }
        }
    }
}
```

Prevents SSRF attacks by blocking:
- Private IP ranges (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16)
- Localhost (127.0.0.0/8)
- Link-local (169.254.0.0/16)
- Metadata endpoints (169.254.169.254)

---

## Conclusion

The OnlyOffice Document Server backend provides a robust, scalable infrastructure for document collaboration. Key features include:

1. **Callback System**: Reliable document save notifications
2. **Real-time Collaboration**: WebSocket-based co-editing
3. **Document Processing**: Format conversion and assembly
4. **Flexible Storage**: Support for multiple storage backends
5. **Security**: JWT authentication and request filtering
6. **Scalability**: Redis caching and RabbitMQ queuing

The callback mechanism is the primary integration point - ensure your application properly handles callback requests to persist document changes.
