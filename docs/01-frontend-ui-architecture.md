# OnlyOffice Document Editor - Frontend/UI Architecture

## Table of Contents
1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Editor Initialization](#editor-initialization)
4. [UI Components](#ui-components)
5. [API Integration](#api-integration)
6. [Communication Layer](#communication-layer)
7. [Event System](#event-system)
8. [Styling and Theming](#styling-and-theming)

---

## Overview

The OnlyOffice Document Editor frontend is a sophisticated web-based word processor built using a modular MVC (Model-View-Controller) architecture. The editor is implemented primarily in JavaScript using RequireJS for module management and Backbone.js for application structure.

### Key Technologies
- **JavaScript Framework**: Backbone.js with Underscore.js
- **Module Loader**: RequireJS (AMD pattern)
- **UI Library**: Custom components built on jQuery
- **Real-time Communication**: Socket.IO / SockJS
- **Rendering Engine**: Custom canvas-based rendering (sdkjs)

### Directory Structure
```
web-apps/
├── apps/
│   ├── api/documents/api.js          # Public API for embedding
│   ├── documenteditor/               # Document Editor application
│   │   ├── main/
│   │   │   ├── app.js               # Application entry point
│   │   │   ├── index.html           # HTML template
│   │   │   ├── app/
│   │   │   │   ├── controller/      # MVC Controllers
│   │   │   │   ├── view/            # MVC Views
│   │   │   │   └── collection/      # Data collections
│   │   │   └── resources/           # CSS, images, locales
│   │   └── embed/                   # Embedded mode
│   └── common/                       # Shared components
│       ├── Gateway.js               # Frontend-backend bridge
│       ├── Analytics.js             # Analytics tracking
│       └── main/lib/                # Common UI components
└── sdkjs/                           # JavaScript SDK
    └── word/                        # Word processor core
        ├── api.js                   # Core API
        ├── Editor/                  # Document model
        └── Drawing/                 # Rendering engine
```

---

## Architecture

### MVC Pattern

The Document Editor follows a strict MVC architecture:

**Models**: Represent document data, user information, and application state
**Views**: Handle UI rendering and user interactions
**Controllers**: Coordinate between models and views, handle business logic

### Application Layers

```
┌─────────────────────────────────────────────────────────┐
│                    User Interface Layer                  │
│  (Toolbar, Menus, Panels, Dialogs, Status Bar)          │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│                   Controller Layer                       │
│  (Main, Toolbar, DocumentHolder, RightMenu, etc.)       │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│                    API/SDK Layer                         │
│  (sdkjs/word/api.js - Document manipulation API)        │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│                 Communication Layer                      │
│  (Gateway.js, Socket.IO - Server communication)         │
└─────────────────────────────────────────────────────────┘
```

---

## Editor Initialization

### 1. Embedding the Editor

The editor is embedded in a webpage using the `DocsAPI.DocEditor` constructor:

**File**: `web-apps/apps/api/documents/api.js`

```javascript
// Basic initialization
var docEditor = new DocsAPI.DocEditor("placeholder_id", {
    documentType: "word",  // Document type
    document: {
        title: "Document Title",
        url: "https://example.com/document.docx",
        fileType: "docx",
        key: "unique_document_key",
        permissions: {
            edit: true,
            download: true,
            print: true,
            review: true,
            comment: true
        }
    },
    editorConfig: {
        mode: "edit",  // or "view"
        lang: "en",
        callbackUrl: "https://example.com/callback",
        user: {
            id: "user_id",
            name: "John Doe"
        },
        customization: {
            // UI customization options
        }
    },
    events: {
        onDocumentReady: function() {
            console.log("Document is loaded");
        },
        onDocumentStateChange: function(event) {
            console.log("Document modified:", event.data);
        }
    }
});
```

### 2. Configuration Object Structure

The configuration object passed to `DocsAPI.DocEditor` contains:

#### Document Configuration
- `title`: Document display name
- `url`: URL to download the document
- `fileType`: File extension (docx, doc, rtf, txt, etc.)
- `key`: Unique identifier for document version
- `vkey`: Version key for tracking
- `permissions`: Access control settings
- `info`: Document metadata (owner, folder, upload date)

#### Editor Configuration
- `mode`: "edit" or "view"
- `lang`: Interface language code
- `callbackUrl`: **Server endpoint for receiving document save callbacks**
- `user`: Current user information
- `customization`: UI customization options
- `coEditing`: Collaboration settings
- `plugins`: Plugin configuration

#### Events Configuration
All event handlers for editor lifecycle and user actions

### 3. Application Bootstrap

**File**: `web-apps/apps/documenteditor/main/app.js`

The application initialization follows this sequence:

```javascript
require.config({
    baseUrl: '../../',
    paths: {
        jquery: '../vendor/jquery/jquery',
        backbone: '../vendor/backbone/backbone',
        sdk: '../../sdkjs/word/sdk-all-min',
        api: 'api/documents/api',
        // ... other dependencies
    }
});

require(['sdk', 'backbone', 'core', 'gateway'], function(Sdk, Backbone, Core) {
    // Start Backbone history
    Backbone.history.start();
    
    // Create application instance
    var app = new Backbone.Application({
        nameSpace: 'DE',  // Document Editor namespace
        autoCreate: false,
        controllers: [
            'Main',
            'Toolbar',
            'DocumentHolder',
            'RightMenu',
            'LeftMenu',
            'Statusbar',
            // ... other controllers
        ]
    });
    
    // Apply localization and start
    Common.Locale.apply(function() {
        app.start();
    });
});
```

---

## UI Components

### Main Controller

**File**: `web-apps/apps/documenteditor/main/app/controller/Main.js`

The Main controller is the central orchestrator:

```javascript
define([
    'core',
    'documenteditor/main/app/view/Viewport',
    'documenteditor/main/app/view/Toolbar',
    // ... other dependencies
], function() {
    DE.Controllers.Main = Backbone.Controller.extend({
        initialize: function() {
            this.addListeners({
                'Toolbar': {
                    'save': this.onSave,
                    'print': this.onPrint
                },
                'DocumentHolder': {
                    'contextmenu': this.onContextMenu
                }
            });
        },
        
        onLaunch: function() {
            // Initialize API
            this.api = new Asc.asc_docs_api({
                'id-view': 'editor_sdk'
            });
            
            // Load document
            this.loadDocument();
        }
    });
});
```

### Toolbar Component

**File**: `web-apps/apps/documenteditor/main/app/controller/Toolbar.js`

Manages the main toolbar with formatting controls:

**Key Features**:
- Font selection and formatting (bold, italic, underline)
- Paragraph alignment and spacing
- Lists (bulleted, numbered)
- Insert objects (tables, images, shapes, charts)
- Styles and themes
- Page layout controls
- Review and collaboration tools

**View File**: `web-apps/apps/documenteditor/main/app/view/Toolbar.js`

```javascript
// Toolbar buttons trigger API calls
onBold: function() {
    this.api.put_TextPrBold(!this.api.get_TextPrBold());
},

onItalic: function() {
    this.api.put_TextPrItalic(!this.api.get_TextPrItalic());
},

onFontSize: function(size) {
    this.api.put_TextPrFontSize(size);
}
```

### Document Holder

**File**: `web-apps/apps/documenteditor/main/app/controller/DocumentHolder.js`

Manages the main document editing area:

- Context menu handling
- Drag and drop operations
- Selection management
- Inline editing controls
- Hyperlink editing
- Comment interactions

### Right Menu Panel

**File**: `web-apps/apps/documenteditor/main/app/controller/RightMenu.js`

Context-sensitive property panels:

- **Paragraph Settings**: Indentation, spacing, alignment
- **Table Settings**: Borders, cell properties, table styles
- **Image Settings**: Size, position, wrapping, effects
- **Shape Settings**: Fill, border, effects, text
- **Header/Footer Settings**: Different first page, odd/even pages
- **Chart Settings**: Chart type, data, styling

### Left Menu Panel

**File**: `web-apps/apps/documenteditor/main/app/controller/LeftMenu.js`

Navigation and utility panels:

- **File Menu**: Save, download, print, document info
- **Search**: Find and replace
- **Comments**: Comment thread view
- **Navigation**: Document outline and headings
- **Plugins**: Plugin marketplace and management

### Status Bar

**File**: `web-apps/apps/documenteditor/main/app/controller/Statusbar.js`

Bottom status bar showing:

- Page count and current page
- Word count
- Language settings
- Zoom controls
- View mode toggles
- Collaboration status

---

## API Integration

### JavaScript SDK (sdkjs)

**File**: `sdkjs/word/api.js`

The core API provides programmatic access to document manipulation:

```javascript
// API initialization
var api = new Asc.asc_docs_api({
    'id-view': 'editor_sdk',  // Container element ID
    'translate': translateManager
});

// Document operations
api.asc_nativeOpenFile(fileData, options);
api.asc_Save();
api.asc_DownloadAs(format);

// Text formatting
api.put_TextPrBold(true);
api.put_TextPrItalic(true);
api.put_TextPrFontSize(14);
api.put_TextPrFontName("Arial");

// Paragraph formatting
api.put_PrAlign(align_Left);
api.put_LineSpacing(1.5);

// Content insertion
api.AddTextArt(style);
api.AddShape(shapeType);
api.AddImage(imageUrl);

// Collaboration
api.asc_coAuthoringGetUsers();
api.asc_AddComment(comment);
api.asc_showRevision(revisionId);
```

### Document Model

**File**: `sdkjs/word/Editor/Document.js`

The document model represents the document structure:

- **Sections**: Page layout containers
- **Paragraphs**: Text blocks with formatting
- **Runs**: Continuous text with same formatting
- **Tables**: Tabular data structures
- **Drawing Objects**: Images, shapes, charts
- **Headers/Footers**: Page headers and footers
- **Footnotes/Endnotes**: Reference notes

### API Methods by Category

#### Document Lifecycle
- `asc_nativeOpenFile()`: Load document from binary data
- `asc_Save()`: Trigger document save
- `asc_DownloadAs()`: Export to different format
- `asc_Print()`: Print document

#### Text Operations
- `put_TextPrBold()`, `put_TextPrItalic()`, `put_TextPrUnderline()`
- `put_TextPrFontName()`, `put_TextPrFontSize()`
- `put_TextPrColor()`, `put_TextPrHighlight()`
- `AddText()`, `Remove()`, `Cut()`, `Copy()`, `Paste()`

#### Paragraph Operations
- `put_PrAlign()`: Set alignment
- `put_LineSpacing()`: Set line spacing
- `put_PrIndent()`: Set indentation
- `put_ListType()`: Apply list formatting

#### Object Operations
- `AddImage()`: Insert image
- `AddShape()`: Insert shape
- `AddTable()`: Insert table
- `AddChart()`: Insert chart
- `AddHyperlink()`: Insert hyperlink

#### Collaboration
- `asc_coAuthoringGetUsers()`: Get active users
- `asc_AddComment()`: Add comment
- `asc_showRevision()`: Show tracked change
- `asc_SetTrackRevisions()`: Enable/disable track changes

---

## Communication Layer

### Gateway.js

**File**: `web-apps/apps/common/Gateway.js`

The Gateway acts as a message bus between the editor iframe and parent window:

```javascript
Common.Gateway = new(function() {
    var commandMap = {
        'init': function(data) {
            // Initialize editor with config
        },
        'openDocument': function(data) {
            // Open document
        },
        'showMessage': function(data) {
            // Display message to user
        },
        'applyEditRights': function(data) {
            // Apply permission changes
        },
        'processRightsChange': function(data) {
            // Handle rights modification
        },
        'downloadAs': function(data) {
            // Trigger download
        },
        'processMouse': function(data) {
            // Handle mouse events
        }
    };
    
    // Post message to parent window
    this.sendMessage = function(command, data) {
        window.parent.postMessage({
            command: command,
            data: data
        }, '*');
    };
});
```

### Real-time Collaboration

**Socket.IO/SockJS Connection**:

The editor establishes a WebSocket connection for real-time collaboration:

```javascript
// Connection established in sdkjs/word/api.js
this.CoAuthoringApi = new AscCommon.CDocsCoApi();
this.CoAuthoringApi.onAuthParticipantsChanged = function(users) {
    // Update user list
};
this.CoAuthoringApi.onParticipantsChanged = function(participants) {
    // Update active participants
};
this.CoAuthoringApi.onLocksAcquired = function(locks) {
    // Handle document locks
};
```

**Message Types**:
- `authChanges`: Document changes from other users
- `saveChanges`: Save document changes
- `getLock`: Request lock on document element
- `releaseLock`: Release lock
- `getMessages`: Retrieve chat messages
- `sendMessage`: Send chat message
- `cursor`: Update cursor position

---

## Event System

### Editor Events

The editor exposes numerous events through the configuration:

#### Lifecycle Events

**onAppReady**
```javascript
events: {
    onAppReady: function() {
        console.log("Editor application loaded");
    }
}
```

**onDocumentReady**
```javascript
events: {
    onDocumentReady: function() {
        console.log("Document loaded and ready for editing");
        // Can now call API methods
    }
}
```

#### Document State Events

**onDocumentStateChange**
```javascript
events: {
    onDocumentStateChange: function(event) {
        // event.data = true if document has unsaved changes
        if (event.data) {
            console.log("Document has unsaved changes");
        }
    }
}
```

**onMetaChange**
```javascript
events: {
    onMetaChange: function(event) {
        // Document title or other metadata changed
        console.log("New title:", event.data.title);
    }
}
```

#### User Action Events

**onRequestEditRights**
```javascript
events: {
    onRequestEditRights: function() {
        // User clicked "Edit Document" in view mode
        // Application should check permissions and call:
        docEditor.refreshHistory({
            currentVersion: version,
            history: historyData
        });
    }
}
```

**onRequestSaveAs**
```javascript
events: {
    onRequestSaveAs: function(event) {
        // User wants to save a copy
        // event.data contains file info
        console.log("Save as:", event.data.title, event.data.url);
    }
}
```

**onDownloadAs**
```javascript
events: {
    onDownloadAs: function(event) {
        // Download link ready after calling downloadAs()
        console.log("Download URL:", event.data.url);
        window.open(event.data.url);
    }
}
```

#### Collaboration Events

**onRequestUsers**
```javascript
events: {
    onRequestUsers: function() {
        // Editor needs user list for @mentions
        // Call setUsers() method with user array
        docEditor.setUsers({
            users: [
                {id: "1", name: "John Doe"},
                {id: "2", name: "Jane Smith"}
            ]
        });
    }
}
```

**onRequestSendNotify**
```javascript
events: {
    onRequestSendNotify: function(event) {
        // User mentioned someone in comment
        // event.data contains: {emails: [], message: ""}
        // Send notification to mentioned users
    }
}
```

**onCollaborativeChanges**
```javascript
events: {
    onCollaborativeChanges: function() {
        // Other users made changes to document
        console.log("Collaborative changes received");
    }
}
```

#### Error and Warning Events

**onError**
```javascript
events: {
    onError: function(event) {
        // event.data.errorCode - error code
        // event.data.errorDescription - error message
        console.error("Editor error:", event.data);
    }
}
```

**onWarning**
```javascript
events: {
    onWarning: function(event) {
        // Non-critical warning
        console.warn("Editor warning:", event.data);
    }
}
```

### API Methods Called from Events

After receiving events, the integrator can call these methods:

```javascript
// Refresh version history
docEditor.refreshHistory(historyData);

// Set history data for specific version
docEditor.setHistoryData(versionData);

// Set users for mentions
docEditor.setUsers(usersData);

// Set action link (bookmark/comment link)
docEditor.setActionLink(url);

// Insert image from storage
docEditor.insertImage(imageData);

// Set document for comparison
docEditor.setRevisedFile(fileData);

// Set spreadsheet for mail merge
docEditor.setRequestedSpreadsheet(spreadsheetData);
```

---

## Styling and Theming

### CSS Architecture

**File**: `web-apps/apps/documenteditor/main/resources/less/`

The editor uses LESS for CSS preprocessing:

```
less/
├── app.less              # Main stylesheet
├── toolbar.less          # Toolbar styles
├── layout.less           # Layout and grid
├── rightmenu.less        # Right panel styles
├── leftmenu.less         # Left panel styles
├── statusbar.less        # Status bar styles
├── dialogs.less          # Dialog windows
└── themes/               # Theme variations
    ├── theme-dark.less
    └── theme-light.less
```

### Theme Customization

Themes can be customized via configuration:

```javascript
editorConfig: {
    customization: {
        uiTheme: 'theme-dark',  // or 'theme-light', 'default-dark', 'default-light'
        
        // Custom logo
        logo: {
            image: 'https://example.com/logo.png',
            imageDark: 'https://example.com/logo-dark.png',
            url: 'https://example.com',
            visible: true
        },
        
        // Custom colors
        customer: {
            name: 'Company Name',
            logo: 'https://example.com/customer-logo.png'
        },
        
        // UI element visibility
        layout: {
            toolbar: {
                file: true,
                home: true,
                insert: true
            },
            header: {
                users: true,
                save: true
            },
            leftMenu: true,
            rightMenu: true,
            statusBar: true
        }
    }
}
```

### Responsive Design

The editor adapts to different screen sizes:

- **Desktop**: Full toolbar with all features
- **Tablet**: Compact toolbar, collapsible panels
- **Mobile**: Mobile-optimized interface with touch controls

Mobile view can be forced:

```javascript
editorConfig: {
    customization: {
        mobile: {
            forceView: true,  // Force reader mode on mobile
            standardView: false  // Use mobile view instead of standard
        }
    }
}
```

---

## Summary

The OnlyOffice Document Editor frontend is a comprehensive web-based word processor with:

1. **Modular MVC Architecture**: Clean separation of concerns using Backbone.js
2. **Rich API**: Extensive JavaScript API for document manipulation
3. **Real-time Collaboration**: WebSocket-based co-editing with Socket.IO
4. **Event-Driven Integration**: Comprehensive event system for integration
5. **Customizable UI**: Flexible theming and layout customization
6. **Cross-Platform**: Works on desktop, tablet, and mobile devices

The editor communicates with the backend through:
- **callbackUrl**: For document save notifications
- **WebSocket**: For real-time collaboration
- **REST APIs**: For file operations and conversions

This architecture enables seamless integration into any web application while maintaining a rich, desktop-like editing experience.


---

## Component-to-API Mapping

### Toolbar Actions → API Calls

| UI Component | User Action | API Method Called | Description |
|--------------|-------------|-------------------|-------------|
| **Font Dropdown** | Select font | `api.put_TextPrFontName(fontName)` | Changes font family |
| **Font Size** | Change size | `api.put_TextPrFontSize(size)` | Changes font size |
| **Bold Button** | Click bold | `api.put_TextPrBold(true/false)` | Toggles bold formatting |
| **Italic Button** | Click italic | `api.put_TextPrItalic(true/false)` | Toggles italic formatting |
| **Underline Button** | Click underline | `api.put_TextPrUnderline(true/false)` | Toggles underline |
| **Font Color** | Select color | `api.put_TextPrColor(color)` | Changes text color |
| **Highlight** | Select highlight | `api.put_TextPrHighlight(color)` | Highlights text |
| **Align Left** | Click align | `api.put_PrAlign(AscCommon.align_Left)` | Left aligns paragraph |
| **Align Center** | Click align | `api.put_PrAlign(AscCommon.align_Center)` | Center aligns paragraph |
| **Align Right** | Click align | `api.put_PrAlign(AscCommon.align_Right)` | Right aligns paragraph |
| **Justify** | Click align | `api.put_PrAlign(AscCommon.align_Justify)` | Justifies paragraph |
| **Bullets** | Click bullets | `api.put_ListType(0, type)` | Applies bullet list |
| **Numbering** | Click numbering | `api.put_ListType(1, type)` | Applies numbered list |
| **Increase Indent** | Click indent | `api.IncreaseIndent()` | Increases paragraph indent |
| **Decrease Indent** | Click indent | `api.DecreaseIndent()` | Decreases paragraph indent |
| **Line Spacing** | Select spacing | `api.put_LineSpacing(value)` | Changes line spacing |
| **Insert Table** | Click insert | `api.put_Table(cols, rows)` | Inserts table |
| **Insert Image** | Click insert | `api.AddImage(imageData)` | Inserts image |
| **Insert Shape** | Select shape | `api.AddShape(shapeType)` | Inserts shape |
| **Insert Chart** | Select chart | `api.AddChart(chartType)` | Inserts chart |
| **Insert Hyperlink** | Click insert | `api.add_Hyperlink(linkData)` | Inserts hyperlink |
| **Insert Header** | Click insert | `api.GoToHeader(pageNum)` | Opens header editing |
| **Insert Footer** | Click insert | `api.GoToFooter(pageNum)` | Opens footer editing |
| **Page Break** | Click insert | `api.put_AddPageBreak()` | Inserts page break |
| **Save Button** | Click save | `api.asc_Save()` | Triggers document save |
| **Print Button** | Click print | `api.asc_Print()` | Opens print dialog |
| **Undo** | Click undo | `api.Undo()` | Undoes last action |
| **Redo** | Click redo | `api.Redo()` | Redoes last undone action |
| **Copy** | Click copy | `api.Copy()` | Copies selection |
| **Cut** | Click cut | `api.Cut()` | Cuts selection |
| **Paste** | Click paste | `api.Paste()` | Pastes from clipboard |
| **Find & Replace** | Open dialog | `api.asc_findText(text, options)` | Searches document |
| **Zoom In** | Click zoom | `api.zoomIn()` | Increases zoom level |
| **Zoom Out** | Click zoom | `api.zoomOut()` | Decreases zoom level |
| **Track Changes** | Toggle tracking | `api.asc_SetTrackRevisions(true/false)` | Enables/disables tracking |
| **Add Comment** | Click comment | `api.asc_AddComment(commentData)` | Adds comment |
| **Accept Change** | Click accept | `api.asc_AcceptReviewChanges(changeId)` | Accepts tracked change |
| **Reject Change** | Click reject | `api.asc_RejectReviewChanges(changeId)` | Rejects tracked change |

### Right Panel Settings → API Calls

| Panel | Setting | API Method | Description |
|-------|---------|------------|-------------|
| **Paragraph** | Indentation | `api.put_PrIndent(left, right, firstLine)` | Sets paragraph indents |
| **Paragraph** | Spacing | `api.put_PrSpacing(before, after)` | Sets paragraph spacing |
| **Paragraph** | Background | `api.put_ParagraphShade(color)` | Sets paragraph background |
| **Table** | Border style | `api.change_TableBorder(borderData)` | Changes table borders |
| **Table** | Cell background | `api.put_CellsBackground(color)` | Sets cell background |
| **Table** | Merge cells | `api.MergeCells()` | Merges selected cells |
| **Table** | Split cells | `api.SplitCell(rows, cols)` | Splits cell |
| **Image** | Size | `api.ImgApply(imageProps)` | Applies image properties |
| **Image** | Position | `api.ImgApply(imageProps)` | Sets image position |
| **Image** | Wrapping | `api.ImgApply(imageProps)` | Sets text wrapping |
| **Image** | Crop | `api.StartCrop()` | Starts crop mode |
| **Shape** | Fill color | `api.ShapeApply(shapeProps)` | Sets shape fill |
| **Shape** | Border | `api.ShapeApply(shapeProps)` | Sets shape border |
| **Shape** | Effects | `api.ShapeApply(shapeProps)` | Applies shape effects |
| **Header/Footer** | Different first | `api.put_HeadersAndFooters(settings)` | Sets header/footer options |

---

## Advanced Integration Patterns

### 1. Custom Plugins

Plugins extend editor functionality:

```javascript
editorConfig: {
    plugins: {
        autostart: ['plugin-guid'],
        pluginsData: [
            "https://example.com/plugin/config.json"
        ]
    }
}
```

Plugin structure:
```json
{
    "name": "Custom Plugin",
    "guid": "asc.{GUID}",
    "baseUrl": "https://example.com/plugin",
    "variations": [
        {
            "description": "Plugin description",
            "url": "index.html",
            "icons": ["icon.png"],
            "isViewer": false,
            "EditorsSupport": ["word"]
        }
    ]
}
```

### 2. Document Builder API

For programmatic document generation:

```javascript
// Create document programmatically
var oDocument = Api.GetDocument();
var oParagraph = Api.CreateParagraph();
oParagraph.AddText("Hello World");
oDocument.Push(oParagraph);
```

### 3. Macros Support

Enable/disable macros:

```javascript
editorConfig: {
    customization: {
        macros: true,  // Allow macros
        macrosMode: 'warn'  // 'enable', 'disable', or 'warn'
    }
}
```

### 4. Form Filling

For PDF forms and DOCX forms:

```javascript
document: {
    permissions: {
        fillForms: true,  // Allow form filling in view mode
        edit: false  // Disable full editing
    }
}
```

### 5. Mail Merge

Configure mail merge data source:

```javascript
events: {
    onRequestSelectSpreadsheet: function() {
        // User wants to select data source
        // Call setRequestedSpreadsheet() with spreadsheet data
        docEditor.setRequestedSpreadsheet({
            fileType: "xlsx",
            url: "https://example.com/data.xlsx",
            token: "jwt_token"
        });
    }
}
```

---

## Performance Optimization

### 1. Lazy Loading

The editor uses lazy loading for:
- Fonts (loaded on demand)
- Images (progressive loading)
- Plugins (loaded when activated)

### 2. Caching Strategy

```javascript
// Browser caching headers
Cache-Control: public, max-age=31536000
ETag: "version-hash"
```

### 3. WebSocket Optimization

- Binary protocol for change transmission
- Change batching for multiple edits
- Compression for large documents

### 4. Rendering Optimization

- Canvas-based rendering for performance
- Viewport-based rendering (only visible content)
- Hardware acceleration when available

---

## Security Considerations

### 1. JWT Token Authentication

```javascript
document: {
    token: "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

The token should contain:
- Document key
- User information
- Permissions
- Expiration time

### 2. Content Security Policy

Recommended CSP headers:
```
Content-Security-Policy: 
    default-src 'self';
    script-src 'self' 'unsafe-inline' 'unsafe-eval';
    style-src 'self' 'unsafe-inline';
    img-src 'self' data: https:;
    font-src 'self' data:;
    connect-src 'self' wss: https:;
```

### 3. XSS Protection

The editor sanitizes:
- User input
- Pasted content
- External links
- Embedded objects

### 4. CORS Configuration

For cross-origin embedding:
```javascript
// Server must send appropriate CORS headers
Access-Control-Allow-Origin: https://your-domain.com
Access-Control-Allow-Credentials: true
```

---

## Troubleshooting Common Issues

### Issue 1: Editor Not Loading

**Symptoms**: Blank screen or loading spinner

**Possible Causes**:
1. Incorrect `documentType` or `fileType`
2. Document URL not accessible
3. CORS issues
4. Missing JWT token when required

**Solution**:
```javascript
events: {
    onError: function(event) {
        console.error("Error code:", event.data.errorCode);
        console.error("Description:", event.data.errorDescription);
    }
}
```

### Issue 2: Save Not Working

**Symptoms**: Changes not persisted

**Possible Causes**:
1. `callbackUrl` not configured
2. Callback endpoint not responding
3. Network issues

**Solution**:
- Verify `callbackUrl` is accessible from document server
- Check callback endpoint logs
- Implement `onDocumentStateChange` to track save status

### Issue 3: Collaboration Issues

**Symptoms**: Changes from other users not appearing

**Possible Causes**:
1. WebSocket connection failed
2. Firewall blocking WebSocket
3. Different document keys for same document

**Solution**:
- Check browser console for WebSocket errors
- Ensure same `document.key` for all users
- Verify WebSocket ports are open (default: 8000)

### Issue 4: Fonts Not Displaying

**Symptoms**: Text appears in default font

**Possible Causes**:
1. Font files not accessible
2. Font cache not generated
3. Custom fonts not installed

**Solution**:
- Run `allfontsgen` utility on server
- Check font directory permissions
- Verify font URLs are accessible

---

## Browser Compatibility

### Supported Browsers

| Browser | Minimum Version | Notes |
|---------|----------------|-------|
| Chrome | 49+ | Full support |
| Firefox | 44+ | Full support |
| Safari | 10+ | Full support |
| Edge | 12+ | Full support |
| IE | 11 | Limited support, deprecated |

### Mobile Browsers

| Browser | Platform | Support Level |
|---------|----------|---------------|
| Chrome Mobile | Android | Full support |
| Safari Mobile | iOS | Full support |
| Samsung Internet | Android | Full support |

### Feature Detection

```javascript
// Check for required features
if (!window.WebSocket) {
    console.error("WebSocket not supported");
}

if (!window.Worker) {
    console.error("Web Workers not supported");
}

if (!document.createElement('canvas').getContext) {
    console.error("Canvas not supported");
}
```

---

## Accessibility Features

### Keyboard Navigation

The editor supports full keyboard navigation:

| Action | Shortcut |
|--------|----------|
| Bold | Ctrl+B |
| Italic | Ctrl+I |
| Underline | Ctrl+U |
| Save | Ctrl+S |
| Print | Ctrl+P |
| Undo | Ctrl+Z |
| Redo | Ctrl+Y |
| Find | Ctrl+F |
| Replace | Ctrl+H |
| Select All | Ctrl+A |

### Screen Reader Support

The editor provides ARIA labels and roles:

```html
<div role="application" aria-label="Document Editor">
    <div role="toolbar" aria-label="Formatting Toolbar">
        <button aria-label="Bold" aria-pressed="false">B</button>
    </div>
    <div role="textbox" aria-multiline="true" aria-label="Document Content">
        <!-- Document content -->
    </div>
</div>
```

### High Contrast Mode

Enable high contrast:

```javascript
editorConfig: {
    customization: {
        uiTheme: 'theme-contrast-dark'
    }
}
```

---

## Localization

### Supported Languages

The editor supports 46 languages including:
- English (en-US, en-GB)
- Spanish (es-ES)
- French (fr-FR)
- German (de-DE)
- Chinese (zh-CN)
- Japanese (ja-JP)
- Russian (ru-RU)
- And many more...

### Setting Language

```javascript
editorConfig: {
    lang: 'es-ES',  // Spanish
    region: 'es-ES'  // Regional settings (date, number format)
}
```

### Custom Translations

Override specific translations:

```javascript
// Load custom locale file
Common.Locale.apply(function() {
    // Custom translations loaded
    app.start();
});
```

---

## Conclusion

The OnlyOffice Document Editor frontend provides a comprehensive, feature-rich word processing experience in the browser. Its modular architecture, extensive API, and flexible integration options make it suitable for a wide range of applications, from simple document viewing to complex collaborative editing workflows.

Key takeaways:
1. **Easy Integration**: Simple JavaScript API for embedding
2. **Rich Functionality**: Desktop-class editing features
3. **Real-time Collaboration**: Built-in co-editing support
4. **Customizable**: Extensive theming and UI customization
5. **Secure**: JWT-based authentication and authorization
6. **Accessible**: Keyboard navigation and screen reader support
7. **Cross-platform**: Works on desktop and mobile devices

For backend integration and callback handling, see the Backend Architecture documentation.
