# Comment Edit and Resolve Feature Analysis

## Executive Summary

This document analyzes the current implementation of comment editing and resolving functionality in the ONLYOFFICE codebase. It identifies where these features are managed, how they are coded, and provides recommendations for separating edit from resolve and implementing proper timing for each action.

## Current Implementation Overview

### 1. Data Model (sdkjs/word/Editor/Comments.js)

**Location**: `sdkjs/word/Editor/Comments.js`

#### CCommentData Class (Lines 45-389)

The comment data structure stores:

```javascript
function CCommentData()
{
    this.m_sText      = "";      // Comment text
    this.m_sTime      = "";      // Original timestamp (when comment was added)
    this.m_sOOTime    = "";      // OnlyOffice time
    this.m_sUserId    = "";      // User ID
    this.m_sProviderId= "";      // Provider ID
    this.m_sUserName  = "";      // User name
    this.m_sInitials  = "";      // User initials
    this.m_sQuoteText = null;    // Quoted text
    this.m_bSolved    = false;   // Resolved status (boolean)
    this.m_nDurableId = null;    // Durable ID
    this.m_aReplies   = [];      // Array of replies
    this.m_sUserData  = "";      // User data
}
```

**Key Issues Identified**:
- **Line 48-49**: Only ONE timestamp field (`m_sTime` and `m_sOOTime`) exists
- **Line 54**: Resolved status is just a boolean (`m_bSolved`) with NO timestamp
- **Line 119**: `Set_Solved()` method only sets boolean, doesn't track when it was resolved
- **No separate edit timestamp**: When a comment is edited, the original `m_sTime` is NOT updated

### 2. API Layer (sdkjs/word/api.js)

**Location**: `sdkjs/word/api.js`

#### Comment Change Function (Lines 7348-7368)

```javascript
asc_docs_api.prototype.asc_changeComment = function(Id, AscCommentData)
{
    var oLogicDocument = this.WordControl.m_oLogicDocument;
    if (!oLogicDocument)
        return;

    if (false === oLogicDocument.Document_Is_SelectionLocked(changestype_None, {
            Type : AscCommon.changestype_2_Comment,
            Id   : Id
        }, false, oLogicDocument.IsEditCommentsMode()))
    {
        var CommentData = new AscCommon.CCommentData();
        CommentData.Read_FromAscCommentData(AscCommentData);

        oLogicDocument.StartAction(AscDFH.historydescription_Document_ChangeComment);
        oLogicDocument.EditComment(Id, CommentData);
        oLogicDocument.FinalizeAction();

        this.sync_ChangeCommentData(Id, CommentData);
    }
};
```

**Key Issues**:
- **Line 7360**: `asc_changeComment` is used for BOTH text editing AND resolving
- **No distinction**: The same function handles edit and resolve operations
- **No timestamp update**: When editing, the timestamp is NOT updated to reflect edit time

#### Resolve All Comments Function (Lines 7518-7548)

```javascript
asc_docs_api.prototype.asc_ResolveAllComments = function(isMine, isCurrent, arrIds)
{
    // ... lock checking code ...
    
    oLogicDocument.StartAction(AscDFH.historydescription_Document_ResolveAllComments);

    for (var nIndex = 0, nCount = arrCommentsId.length; nIndex < nCount; ++nIndex)
    {
        var oComment = oLogicDocument.Comments.Get_ById(arrCommentsId[nIndex]);
        if (oComment && AscCommon.UserInfoParser.canEditComment(oComment.GetUserName()) 
            && !oComment.IsSolved() && oComment.GetData())
        {
            var oCommentData = oComment.GetData().Copy();
            oCommentData.SetSolved(true);  // Only sets boolean flag
            oComment.SetData(oCommentData);
            this.sync_ChangeCommentData(arrCommentsId[nIndex], oCommentData);
        }
    }
    // ...
};
```

**Key Issues**:
- **Line 7538**: `SetSolved(true)` only sets a boolean flag
- **No resolve timestamp**: When resolving, NO timestamp is recorded
- **Uses same change event**: Calls `sync_ChangeCommentData` (same as edit)

### 3. UI Layer (web-apps)

**Location**: `web-apps/apps/common/main/lib/template/Comments.template`

#### Comment Template (Lines 103-111)

```html
<!-- edit buttons -->

<% if (!editText && !lock) { %>
    <div class="edit-ct">
        <% if (!scope.viewmode) { %>
            <% if (editable) { %>
                <div class="btn-edit-common img-commonctrl"></div>
            <% } %>
            <% if (removable) { %>
                <div class="btn-delete img-commonctrl"></div>
            <% } %>
        <% } %>
        <% if (editable && !scope.viewmode) { %>
            <div class="btn-resolve <% if (resolved) print('img-commonctrl comment-resolved') %>" 
                 data-toggle="tooltip"></div>
        <% } else if ((!editable || scope.viewmode) && resolved) { %>
            <div class="icon-resolve i-comment-resolved img-commonctrl" 
                 data-toggle="tooltip"></div>
        <% } %>
    </div>
<% } %>
```

**Key Issues**:
- **Lines 103-111**: Edit and Resolve buttons are in the SAME container (`edit-ct`)
- **Bundled together**: Both buttons appear/disappear together based on `editable` flag
- **No separate controls**: Cannot independently control edit vs resolve permissions

#### UI Model (web-apps/apps/common/main/lib/model/Comment.js)

**Location**: `web-apps/apps/common/main/lib/model/Comment.js` (Lines 45-100)

```javascript
Common.Models.Comment = Backbone.Model.extend({
    defaults: {
        uid                 : 0,
        guid                : '',
        userid              : 0,
        username            : 'Guest',
        date                : undefined,    // Only ONE date field
        quote               : '',
        comment             : '',
        resolved            : false,        // Boolean only, no timestamp
        time                : 0,            // Single timestamp
        editText            : false,
        // ... other fields
    }
});
```

**Key Issues**:
- **Line 67**: Only ONE `date` field for display
- **Line 70**: `resolved` is boolean only
- **Line 82**: Only ONE `time` field
- **No edit timestamp**: No field to track when comment was last edited
- **No resolve timestamp**: No field to track when comment was resolved

## Problems Summary

### Problem 1: Edit and Resolve Are Bundled
- **UI Level**: Both buttons are in same container, controlled by same `editable` flag
- **API Level**: Both operations use `asc_changeComment` function
- **Impact**: Cannot have separate permissions or UI controls for edit vs resolve

### Problem 2: No Edit Timestamp
- **Current**: Comment uses original creation time (`m_sTime`) forever
- **Issue**: When user edits comment text, timestamp doesn't update
- **Impact**: Users cannot see when a comment was last modified

### Problem 3: No Resolve Timestamp
- **Current**: Resolve is just a boolean flag (`m_bSolved`)
- **Issue**: No record of WHEN comment was resolved or WHO resolved it
- **Impact**: Cannot track resolution history or audit trail

### Problem 4: Same Timestamp for All Actions
- **Current**: `m_sTime` is set once at creation
- **Issue**: Edit, resolve, and replies all show same original timestamp
- **Impact**: Confusing for users, no audit trail

## Proposed Solution

### Phase 1: Data Model Changes

#### 1.1 Update CCommentData Structure (sdkjs/word/Editor/Comments.js)

**File**: `sdkjs/word/Editor/Comments.js`
**Lines to modify**: 45-60

```javascript
function CCommentData()
{
    this.m_sText         = "";
    this.m_sTime         = "";      // Original creation time
    this.m_sOOTime       = "";      // OnlyOffice time
    
    // NEW FIELDS TO ADD:
    this.m_sEditTime     = null;    // Last edit timestamp
    this.m_sEditUserId   = null;    // User who last edited
    this.m_sEditUserName = null;    // Name of user who last edited
    
    this.m_sResolveTime     = null; // When comment was resolved
    this.m_sResolveUserId   = null; // User who resolved
    this.m_sResolveUserName = null; // Name of user who resolved
    
    this.m_sUserId       = "";
    this.m_sProviderId   = "";
    this.m_sUserName     = "";
    this.m_sInitials     = "";
    this.m_sQuoteText    = null;
    this.m_bSolved       = false;
    this.m_nDurableId    = null;
    this.m_aReplies      = [];
    this.m_sUserData     = "";
}
```

#### 1.2 Update Copy Method (Lines 62-85)

Add copying of new fields:

```javascript
this.Copy = function()
{
    var NewData = new CCommentData();
    
    NewData.m_sText      = this.m_sText;
    NewData.m_sTime      = this.m_sTime;
    NewData.m_sOOTime    = this.m_sOOTime;
    
    // NEW: Copy edit tracking fields
    NewData.m_sEditTime     = this.m_sEditTime;
    NewData.m_sEditUserId   = this.m_sEditUserId;
    NewData.m_sEditUserName = this.m_sEditUserName;
    
    // NEW: Copy resolve tracking fields
    NewData.m_sResolveTime     = this.m_sResolveTime;
    NewData.m_sResolveUserId   = this.m_sResolveUserId;
    NewData.m_sResolveUserName = this.m_sResolveUserName;
    
    NewData.m_sUserId    = this.m_sUserId;
    // ... rest of fields
    
    return NewData;
};
```

#### 1.3 Add New Methods

**Location**: After line 130 in `sdkjs/word/Editor/Comments.js`

```javascript
// Edit tracking methods
this.Set_EditTime = function(Time)
{
    this.m_sEditTime = Time;
};

this.Get_EditTime = function()
{
    return this.m_sEditTime;
};

this.Set_EditUser = function(UserId, UserName)
{
    this.m_sEditUserId = UserId;
    this.m_sEditUserName = UserName;
};

this.Get_EditUserId = function()
{
    return this.m_sEditUserId;
};

this.Get_EditUserName = function()
{
    return this.m_sEditUserName;
};

// Resolve tracking methods
this.Set_ResolveTime = function(Time)
{
    this.m_sResolveTime = Time;
};

this.Get_ResolveTime = function()
{
    return this.m_sResolveTime;
};

this.Set_ResolveUser = function(UserId, UserName)
{
    this.m_sResolveUserId = UserId;
    this.m_sResolveUserName = UserName;
};

this.Get_ResolveUserId = function()
{
    return this.m_sResolveUserId;
};

this.Get_ResolveUserName = function()
{
    return this.m_sResolveUserName;
};
```

#### 1.4 Update Binary Serialization (Lines 169-230)

**File**: `sdkjs/word/Editor/Comments.js`
**Method**: `Write_ToBinary2` and `Read_FromBinary2`

Add serialization for new fields:

```javascript
this.Write_ToBinary2 = function(Writer)
{
    // ... existing fields ...
    
    Writer.WriteBool(this.m_bSolved);
    Writer.WriteString2(this.m_sUserData);
    
    // NEW: Write edit tracking
    if (null === this.m_sEditTime)
        Writer.WriteBool(true);
    else
    {
        Writer.WriteBool(false);
        Writer.WriteString2(this.m_sEditTime);
        Writer.WriteString2(this.m_sEditUserId);
        Writer.WriteString2(this.m_sEditUserName);
    }
    
    // NEW: Write resolve tracking
    if (null === this.m_sResolveTime)
        Writer.WriteBool(true);
    else
    {
        Writer.WriteBool(false);
        Writer.WriteString2(this.m_sResolveTime);
        Writer.WriteString2(this.m_sResolveUserId);
        Writer.WriteString2(this.m_sResolveUserName);
    }
    
    Writer.WriteLong(Count);
    // ... rest of method
};
```

### Phase 2: API Changes

#### 2.1 Create Separate Resolve Function

**File**: `sdkjs/word/api.js`
**Location**: After line 7368

```javascript
// NEW: Separate function for resolving comments
asc_docs_api.prototype.asc_resolveComment = function(Id, isResolved)
{
    var oLogicDocument = this.WordControl.m_oLogicDocument;
    if (!oLogicDocument)
        return;

    if (false === oLogicDocument.Document_Is_SelectionLocked(changestype_None, {
            Type : AscCommon.changestype_2_Comment,
            Id   : Id
        }, false, oLogicDocument.IsEditCommentsMode()))
    {
        oLogicDocument.StartAction(AscDFH.historydescription_Document_ResolveComment);
        
        var oComment = oLogicDocument.Comments.Get_ById(Id);
        if (oComment && oComment.GetData())
        {
            var oCommentData = oComment.GetData().Copy();
            oCommentData.SetSolved(isResolved);
            
            // NEW: Set resolve timestamp and user
            if (isResolved)
            {
                var currentTime = new Date().getTime().toString();
                oCommentData.Set_ResolveTime(currentTime);
                
                if (this.DocInfo)
                {
                    oCommentData.Set_ResolveUser(
                        this.DocInfo.get_UserId(),
                        this.DocInfo.get_UserName()
                    );
                }
            }
            else
            {
                // Unresolving - clear resolve data
                oCommentData.Set_ResolveTime(null);
                oCommentData.Set_ResolveUser(null, null);
            }
            
            oComment.SetData(oCommentData);
            this.sync_ChangeCommentData(Id, oCommentData);
        }
        
        oLogicDocument.Recalculate();
        oLogicDocument.UpdateInterface();
        oLogicDocument.FinalizeAction();
    }
};
```

#### 2.2 Update Edit Comment Function

**File**: `sdkjs/word/api.js`
**Lines**: 7348-7368 (modify existing function)

```javascript
asc_docs_api.prototype.asc_changeComment = function(Id, AscCommentData)
{
    var oLogicDocument = this.WordControl.m_oLogicDocument;
    if (!oLogicDocument)
        return;

    if (false === oLogicDocument.Document_Is_SelectionLocked(changestype_None, {
            Type : AscCommon.changestype_2_Comment,
            Id   : Id
        }, false, oLogicDocument.IsEditCommentsMode()))
    {
        var CommentData = new AscCommon.CCommentData();
        CommentData.Read_FromAscCommentData(AscCommentData);
        
        // NEW: Set edit timestamp and user
        var currentTime = new Date().getTime().toString();
        CommentData.Set_EditTime(currentTime);
        
        if (this.DocInfo)
        {
            CommentData.Set_EditUser(
                this.DocInfo.get_UserId(),
                this.DocInfo.get_UserName()
            );
        }

        oLogicDocument.StartAction(AscDFH.historydescription_Document_ChangeComment);
        oLogicDocument.EditComment(Id, CommentData);
        oLogicDocument.FinalizeAction();

        this.sync_ChangeCommentData(Id, CommentData);
    }
};
```

#### 2.3 Add New History Description

**File**: `sdkjs/common/HistoryCommon.js`
**Location**: Around line 4412

```javascript
window['AscDFH'].historydescription_Document_ResolveComment = 0x0XXX; // Use next available number
```

### Phase 3: UI Changes

#### 3.1 Update UI Model

**File**: `web-apps/apps/common/main/lib/model/Comment.js`
**Lines**: 45-100

```javascript
Common.Models.Comment = Backbone.Model.extend({
    defaults: {
        uid                 : 0,
        guid                : '',
        userid              : 0,
        username            : 'Guest',
        date                : undefined,        // Original creation date
        
        // NEW FIELDS:
        editTime            : null,             // Last edit timestamp
        editUserId          : null,             // User who edited
        editUserName        : null,             // Name of user who edited
        
        resolveTime         : null,             // Resolve timestamp
        resolveUserId       : null,             // User who resolved
        resolveUserName     : null,             // Name of user who resolved
        
        quote               : '',
        comment             : '',
        resolved            : false,
        time                : 0,
        // ... rest of fields
        
        // NEW: Separate permissions
        canEdit             : true,             // Can edit comment text
        canResolve          : true,             // Can resolve/unresolve
    }
});
```

#### 3.2 Update Comment Template

**File**: `web-apps/apps/common/main/lib/template/Comments.template`
**Lines**: 103-111 (modify)

```html
<!-- edit buttons - SEPARATED -->

<% if (!editText && !lock) { %>
    <div class="edit-ct">
        <% if (!scope.viewmode) { %>
            <!-- Edit button - separate permission -->
            <% if (canEdit) { %>
                <div class="btn-edit-common img-commonctrl" 
                     data-toggle="tooltip" 
                     title="Edit comment"></div>
            <% } %>
            
            <!-- Delete button -->
            <% if (removable) { %>
                <div class="btn-delete img-commonctrl" 
                     data-toggle="tooltip" 
                     title="Delete comment"></div>
            <% } %>
        <% } %>
        
        <!-- Resolve button - separate permission and container -->
        <% if (canResolve && !scope.viewmode) { %>
            <div class="btn-resolve-ct">
                <div class="btn-resolve <% if (resolved) print('img-commonctrl comment-resolved') %>" 
                     data-toggle="tooltip"
                     title="<% if (resolved) { %>Unresolve<% } else { %>Resolve<% } %>"></div>
            </div>
        <% } else if ((!canResolve || scope.viewmode) && resolved) { %>
            <div class="icon-resolve i-comment-resolved img-commonctrl" 
                 data-toggle="tooltip"
                 title="Resolved"></div>
        <% } %>
    </div>
<% } %>
```

#### 3.3 Add Timestamp Display

**File**: `web-apps/apps/common/main/lib/template/Comments.template`
**Lines**: 15-19 (modify)

```html
<div class="user-info-text">
    <div class="user-name"><%= scope.getEncodedName(parsedName) %></div>
    <% if (date!==null) { %>
        <div class="user-date">
            <%=date%>
            <% if (editTime !== null) { %>
                <span class="edit-indicator" 
                      data-toggle="tooltip" 
                      title="Edited by <%=editUserName%> on <%=scope.formatDate(editTime)%>">
                    (edited)
                </span>
            <% } %>
        </div>
    <% } %>
    <% if (resolved && resolveTime !== null) { %>
        <div class="resolve-info" 
             data-toggle="tooltip" 
             title="Resolved by <%=resolveUserName%> on <%=scope.formatDate(resolveTime)%>">
            <span class="resolve-indicator">✓ Resolved</span>
        </div>
    <% } %>
</div>
```

### Phase 4: Cell Comments (Spreadsheet)

Similar changes needed in:

**File**: `sdkjs/cell/model/CellComment.js`
**Lines**: 1131-1196 (changeComment method)

Apply same pattern:
1. Add edit/resolve timestamp fields to comment data structure
2. Separate `changeComment` (for text edits) from `resolveComment` (for resolve action)
3. Update timestamps appropriately for each action

### Phase 5: Presentation Comments

Similar changes needed in:

**File**: `sdkjs/slide/Editor/Format/Comments.js`
**Lines**: 869-920

Apply same pattern as above.

## Implementation Plan

### Step 1: Data Model (Week 1)
1. Update `CCommentData` structure in all editors (Word, Cell, Slide)
2. Add new fields for edit and resolve tracking
3. Update serialization methods
4. Add getter/setter methods

### Step 2: API Layer (Week 2)
1. Create separate `asc_resolveComment` function
2. Update `asc_changeComment` to set edit timestamp
3. Add history descriptions
4. Update all three editors (Word, Cell, Slide)

### Step 3: UI Model (Week 3)
1. Update Backbone models with new fields
2. Add separate permission flags (`canEdit`, `canResolve`)
3. Update data mapping from API to UI

### Step 4: UI Templates (Week 4)
1. Separate edit and resolve buttons in templates
2. Add timestamp displays
3. Add tooltips showing edit/resolve history
4. Update CSS for new layout

### Step 5: Testing (Week 5)
1. Unit tests for data model changes
2. Integration tests for API changes
3. UI tests for separated buttons
4. Backward compatibility tests

### Step 6: Migration (Week 6)
1. Handle old comments without edit/resolve timestamps
2. Document format version update
3. Migration scripts if needed

## Files to Modify

### Core SDK Files
1. `sdkjs/word/Editor/Comments.js` - Lines 45-389 (CCommentData)
2. `sdkjs/word/api.js` - Lines 7348-7548 (API functions)
3. `sdkjs/cell/model/CellComment.js` - Lines 1131-1196
4. `sdkjs/slide/Editor/Format/Comments.js` - Lines 869-920
5. `sdkjs/common/HistoryCommon.js` - Add new history descriptions

### Web Apps Files
6. `web-apps/apps/common/main/lib/model/Comment.js` - Lines 45-100
7. `web-apps/apps/common/main/lib/template/Comments.template` - Lines 15-19, 103-111
8. `web-apps/apps/common/main/lib/view/Comments.js` - Event handlers

### Additional Files
9. CSS files for new button layout
10. Localization files for new strings
11. Documentation files

## Backward Compatibility

### Handling Old Comments
- Comments without `m_sEditTime`: Display original `m_sTime`
- Comments without `m_sResolveTime`: Show as resolved but no timestamp
- During serialization: Check for null values and handle gracefully

### Format Version
- Increment document format version
- Add migration logic in `Read_FromBinary2` methods
- Ensure old documents can still be opened

## Testing Checklist

- [ ] Create new comment - verify creation timestamp
- [ ] Edit comment text - verify edit timestamp updates
- [ ] Resolve comment - verify resolve timestamp set
- [ ] Unresolve comment - verify resolve timestamp cleared
- [ ] Edit resolved comment - verify both timestamps maintained
- [ ] Open old document - verify backward compatibility
- [ ] Collaborative editing - verify timestamps from different users
- [ ] Permissions - verify separate edit/resolve permissions work
- [ ] UI - verify buttons are visually separated
- [ ] Tooltips - verify timestamp information displays correctly

## Conclusion

This analysis provides a complete roadmap for:
1. **Separating edit from resolve** - Different API functions, UI buttons, and permissions
2. **Adding edit timestamps** - Track when comments are modified
3. **Adding resolve timestamps** - Track when comments are resolved/unresolved
4. **Maintaining backward compatibility** - Handle old comments gracefully

The changes span multiple layers (data model, API, UI) and require careful coordination across Word, Cell, and Slide editors.
