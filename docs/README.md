# OnlyOffice Document Server - Complete Documentation

This documentation provides comprehensive coverage of the OnlyOffice Document Server, specifically focusing on the Document Editor (Word processor) component.

## Documentation Structure

### 📄 [01 - Frontend/UI Architecture](./01-frontend-ui-architecture.md)

**Complete guide to the client-side editor implementation**

Topics covered:
- Editor initialization and configuration
- UI component architecture (MVC pattern)
- JavaScript SDK API reference
- Component-to-API mapping (toolbar actions, settings panels)
- Event system and callbacks
- Real-time collaboration (WebSocket)
- Styling and theming
- Security (JWT, CSP, XSS protection)
- Browser compatibility
- Accessibility features
- Localization
- Performance optimization
- Troubleshooting

**Key for**: Frontend developers, integrators embedding the editor

---

### 🔧 [02 - Backend Architecture](./02-backend-architecture.md)

**Complete guide to the server-side infrastructure**

Topics covered:
- Service architecture overview
- Core services (DocService, Converter, Canvas)
- **Callback mechanism** (critical for document persistence)
  - Callback URL configuration
  - Request/response format
  - Status codes and handling
  - Implementation examples
  - Security (JWT tokens)
  - Retry logic
- Document processing lifecycle
- Real-time collaboration system
  - User sessions
  - Locking mechanism
  - Change broadcasting
  - Presence tracking
  - Chat system
- Storage and database
  - Storage abstraction (FS, S3, Azure)
  - Database schema
  - Redis caching
  - RabbitMQ message queue
- Security features

**Key for**: Backend developers, DevOps engineers, system integrators

---

### 🐳 [03 - DevOps & Local Setup](./03-devops-local-setup.md)

**Complete guide to deployment and local development**

Topics covered:
- System requirements
- **Docker installation** (recommended approach)
  - Quick start
  - Persistent data volumes
  - Custom ports
  - HTTPS configuration
  - Environment variables
- **Docker Compose setup** (complete stack)
  - Multi-container configuration
  - PostgreSQL, Redis, RabbitMQ integration
- **Local development setup**
  - Prerequisites installation (Ubuntu, macOS)
  - Repository cloning
  - Database setup
  - Service configuration
- **Building from source**
  - Core libraries
  - Server components
  - Web applications
  - SDK
  - Font and theme generation
- Configuration management
- Running locally
- **Production deployment**
  - PM2 process management
  - Nginx reverse proxy
  - Systemd services
- **Monitoring and maintenance**
  - Health checks
  - Log management
  - Database maintenance
  - Performance monitoring
  - Backup strategies
  - Troubleshooting

**Key for**: DevOps engineers, system administrators, developers

---

## Quick Start Guide

### For Integrators (Embedding the Editor)

1. **Read**: [Frontend/UI Architecture](./01-frontend-ui-architecture.md) - Editor Initialization section
2. **Read**: [Backend Architecture](./02-backend-architecture.md) - Callback Mechanism section
3. **Implement**: Callback handler in your backend
4. **Test**: Using Docker setup from [DevOps Guide](./03-devops-local-setup.md)

### For Developers (Contributing/Customizing)

1. **Setup**: Follow [DevOps Guide](./03-devops-local-setup.md) - Local Development Setup
2. **Understand**: [Frontend Architecture](./01-frontend-ui-architecture.md) - Architecture section
3. **Understand**: [Backend Architecture](./02-backend-architecture.md) - Core Services section
4. **Build**: Follow Building from Source instructions

### For DevOps (Deploying to Production)

1. **Setup**: Follow [DevOps Guide](./03-devops-local-setup.md) - Docker Compose Setup
2. **Configure**: [Backend Architecture](./02-backend-architecture.md) - Security section
3. **Deploy**: Follow Production Deployment instructions
4. **Monitor**: Set up monitoring and maintenance procedures

---

## Critical Integration Points

### 1. Callback URL (Most Important!)

Your application **must** implement a callback endpoint to receive document save notifications:

```javascript
// Your backend endpoint
POST https://your-app.com/api/onlyoffice/callback

// OnlyOffice sends:
{
    "key": "document_key",
    "status": 2,  // 2 = MustSave
    "url": "https://documentserver.com/cache/files/document.docx"
}

// You must:
// 1. Download document from url
// 2. Save to your storage
// 3. Return { "error": 0 }
```

**See**: [Backend Architecture - Callback Mechanism](./02-backend-architecture.md#callback-mechanism)

### 2. Editor Configuration

Configure the editor when embedding:

```javascript
var docEditor = new DocsAPI.DocEditor("placeholder", {
    documentType: "word",
    document: {
        url: "https://your-app.com/document.docx",
        key: "unique_key_per_version",
        permissions: { edit: true }
    },
    editorConfig: {
        callbackUrl: "https://your-app.com/api/onlyoffice/callback",
        user: { id: "user_id", name: "John Doe" }
    }
});
```

**See**: [Frontend Architecture - Editor Initialization](./01-frontend-ui-architecture.md#editor-initialization)

### 3. JWT Security

Enable JWT tokens for production:

```json
{
    "services": {
        "CoAuthoring": {
            "token": {
                "enable": {
                    "browser": true,
                    "request": { "inbox": true, "outbox": true }
                }
            },
            "secret": {
                "browser": { "string": "your-secret-key" }
            }
        }
    }
}
```

**See**: [Backend Architecture - Security](./02-backend-architecture.md#security)

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                    Your Application                      │
│  - Serves editor configuration                          │
│  - Implements callback handler                          │
│  - Manages user authentication                          │
└─────────────────────────────────────────────────────────┘
                          ↓ ↑
                    HTTP / Callbacks
                          ↓ ↑
┌─────────────────────────────────────────────────────────┐
│              OnlyOffice Document Server                  │
│  ┌─────────────────────────────────────────────────┐   │
│  │  Frontend (Browser)                             │   │
│  │  - Editor UI (Toolbar, Panels, Canvas)          │   │
│  │  - JavaScript SDK (Document API)                │   │
│  │  - WebSocket Client (Collaboration)             │   │
│  └─────────────────────────────────────────────────┘   │
│                          ↓ ↑                            │
│  ┌─────────────────────────────────────────────────┐   │
│  │  Backend (Node.js)                              │   │
│  │  - Document Service (Collaboration)             │   │
│  │  - File Converter (Format conversion)           │   │
│  │  - Canvas Service (Rendering)                   │   │
│  └─────────────────────────────────────────────────┘   │
│                          ↓ ↑                            │
│  ┌─────────────────────────────────────────────────┐   │
│  │  Infrastructure                                 │   │
│  │  - PostgreSQL/MySQL (Database)                  │   │
│  │  - Redis (Cache)                                │   │
│  │  - RabbitMQ (Message Queue)                     │   │
│  │  - Storage (FS/S3/Azure)                        │   │
│  └─────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

---

## Common Use Cases

### Use Case 1: Embed Editor in Web Application

**Goal**: Allow users to edit documents in your web app

**Steps**:
1. Deploy OnlyOffice Document Server (Docker recommended)
2. Implement callback handler in your backend
3. Generate editor configuration with document URL and callback URL
4. Embed editor using JavaScript API
5. Handle save callbacks to persist documents

**Documentation**: Frontend Architecture + Backend Architecture (Callback section)

---

### Use Case 2: Real-time Collaboration

**Goal**: Multiple users editing same document simultaneously

**Steps**:
1. Ensure same `document.key` for all users
2. Configure WebSocket connection (automatic)
3. Users see each other's changes in real-time
4. Document auto-saves periodically
5. Callback sent when users finish editing

**Documentation**: Frontend Architecture (Communication Layer) + Backend Architecture (Collaboration System)

---

### Use Case 3: Document Conversion

**Goal**: Convert documents between formats (DOCX ↔ PDF, etc.)

**Steps**:
1. Use Converter Service API
2. Send conversion request with source URL and target format
3. Receive converted document URL
4. Download converted document

**Documentation**: Backend Architecture (Document Processing)

---

### Use Case 4: View-Only Mode

**Goal**: Display documents without editing

**Steps**:
1. Set `editorConfig.mode = "view"`
2. Set `document.permissions.edit = false`
3. Users can view, comment, but not edit
4. No callbacks sent (no changes to save)

**Documentation**: Frontend Architecture (Editor Initialization)

---

## Troubleshooting Quick Reference

| Issue | Likely Cause | Solution | Documentation |
|-------|--------------|----------|---------------|
| Editor not loading | Incorrect config | Check documentType, fileType, URL | Frontend - Troubleshooting |
| Save not working | Callback not implemented | Implement callback handler | Backend - Callback Mechanism |
| Collaboration issues | Different document keys | Use same key for all users | Backend - Collaboration System |
| Fonts not displaying | Fonts not generated | Run allfontsgen utility | DevOps - Building from Source |
| High memory usage | Too many open documents | Restart services, increase RAM | DevOps - Monitoring |
| Database errors | Connection issues | Check database config and logs | DevOps - Troubleshooting |

---

## Additional Resources

### Official Documentation
- [OnlyOffice API Documentation](https://api.onlyoffice.com/)
- [OnlyOffice Help Center](https://helpcenter.onlyoffice.com/)
- [OnlyOffice Forum](https://forum.onlyoffice.com/)

### GitHub Repositories
- [Document Server](https://github.com/ONLYOFFICE/DocumentServer)
- [Docker Image](https://github.com/ONLYOFFICE/Docker-DocumentServer)
- [Web Apps](https://github.com/ONLYOFFICE/web-apps)
- [Server](https://github.com/ONLYOFFICE/server)
- [SDK](https://github.com/ONLYOFFICE/sdkjs)
- [Core](https://github.com/ONLYOFFICE/core)

### Community
- [Stack Overflow](https://stackoverflow.com/questions/tagged/onlyoffice)
- [Discord](https://discord.gg/Hcgtf5n4uF)

---

## Document Versions

- **Version**: 1.0
- **Last Updated**: January 2024
- **OnlyOffice Version**: 8.0.0+
- **Maintained By**: Documentation Team

---

## Contributing

Found an error or want to improve the documentation?

1. Fork the repository
2. Make your changes
3. Submit a pull request

---

## License

This documentation is provided as-is for OnlyOffice Document Server users and developers.

OnlyOffice Document Server is licensed under GNU AGPL v3.0.

---

## Support

For technical support:
- **Community**: [OnlyOffice Forum](https://forum.onlyoffice.com/)
- **Enterprise**: [Contact Sales](mailto:sales@onlyoffice.com)
- **Issues**: [GitHub Issues](https://github.com/ONLYOFFICE/DocumentServer/issues)

---

**Happy Coding! 🚀**
