# Comment Feature Implementation Plan

## Overview

This document provides a detailed, step-by-step implementation plan for separating comment edit from resolve functionality and adding proper timestamp tracking for both actions.

## Goals

1. **Separate Edit and Resolve**: Make edit and resolve independent operations with separate UI controls and API functions
2. **Track Edit History**: Record when a comment was last edited and by whom
3. **Track Resolve History**: Record when a comment was resolved/unresolved and by whom
4. **Maintain Compatibility**: Ensure old documents continue to work

## Phase 1: Data Model Changes

### Task 1.1: Update CCommentData in Word Editor

**File**: `sdkjs/word/Editor/Comments.js`

**Step 1**: Add new fields to constructor (after line 54)

```javascript
// Around line 45-60
function CCommentData()
{
    this.m_sText      = "";
    this.m_sTime      = "";
    this.m_sOOTime    = "";
    this.m_sUserId    = "";
    this.m_sProviderId= "";
    this.m_sUserName  = "";
    this.m_sInitials  = "";
    this.m_sQuoteText = null;
    this.m_bSolved    = false;
    this.m_nDurableId = null;
    this.m_aReplies   = [];
    this.m_sUserData  = "";
    
    // ADD THESE NEW FIELDS:
    this.m_sEditTime     = null;    // Last edit timestamp
    this.m_sEditUserId   = null;    // User ID who last edited
    this.m_sEditUserName = null;    // User name who last edited
    
    this.m_sResolveTime     = null; // Resolve timestamp
    this.m_sResolveUserId   = null; // User ID who resolved
    this.m_sResolveUserName = null; // User name who resolved
}
```

**Step 2**: Update Copy method (around line 62-85)

Add these lines in the Copy method:

```javascript
NewData.m_sEditTime     = this.m_sEditTime;
NewData.m_sEditUserId   = this.m_sEditUserId;
NewData.m_sEditUserName = this.m_sEditUserName;

NewData.m_sResolveTime     = this.m_sResolveTime;
NewData.m_sResolveUserId   = this.m_sResolveUserId;
NewData.m_sResolveUserName = this.m_sResolveUserName;
```

**Step 3**: Add getter/setter methods (after line 130)

```javascript
// Edit tracking methods
CCommentData.prototype.SetEditTime = function(sTime)
{
    this.m_sEditTime = sTime;
};

CCommentData.prototype.GetEditTime = function()
{
    return this.m_sEditTime;
};

CCommentData.prototype.SetEditUser = function(sUserId, sUserName)
{
    this.m_sEditUserId = sUserId;
    this.m_sEditUserName = sUserName;
};

CCommentData.prototype.GetEditUserId = function()
{
    return this.m_sEditUserId;
};

CCommentData.prototype.GetEditUserName = function()
{
    return this.m_sEditUserName;
};

// Resolve tracking methods
CCommentData.prototype.SetResolveTime = function(sTime)
{
    this.m_sResolveTime = sTime;
};

CCommentData.prototype.GetResolveTime = function()
{
    return this.m_sResolveTime;
};

CCommentData.prototype.SetResolveUser = function(sUserId, sUserName)
{
    this.m_sResolveUserId = sUserId;
    this.m_sResolveUserName = sUserName;
};

CCommentData.prototype.GetResolveUserId = function()
{
    return this.m_sResolveUserId;
};

CCommentData.prototype.GetResolveUserName = function()
{
    return this.m_sResolveUserName;
};
```

**Step 4**: Update Write_ToBinary2 method (around line 169-210)

Add after writing `m_sUserData`:

```javascript
// Write edit tracking
if (null === this.m_sEditTime)
    Writer.WriteBool(true);
else
{
    Writer.WriteBool(false);
    Writer.WriteString2(this.m_sEditTime);
    Writer.WriteString2(this.m_sEditUserId || "");
    Writer.WriteString2(this.m_sEditUserName || "");
}

// Write resolve tracking
if (null === this.m_sResolveTime)
    Writer.WriteBool(true);
else
{
    Writer.WriteBool(false);
    Writer.WriteString2(this.m_sResolveTime);
    Writer.WriteString2(this.m_sResolveUserId || "");
    Writer.WriteString2(this.m_sResolveUserName || "");
}
```

**Step 5**: Update Read_FromBinary2 method (around line 232-270)

Add after reading `m_sUserData`:

```javascript
// Read edit tracking
if (!Reader.GetBool())
{
    this.m_sEditTime = Reader.GetString2();
    this.m_sEditUserId = Reader.GetString2();
    this.m_sEditUserName = Reader.GetString2();
}
else
{
    this.m_sEditTime = null;
    this.m_sEditUserId = null;
    this.m_sEditUserName = null;
}

// Read resolve tracking
if (!Reader.GetBool())
{
    this.m_sResolveTime = Reader.GetString2();
    this.m_sResolveUserId = Reader.GetString2();
    this.m_sResolveUserName = Reader.GetString2();
}
else
{
    this.m_sResolveTime = null;
    this.m_sResolveUserId = null;
    this.m_sResolveUserName = null;
}
```

**Step 6**: Update ConvertToSimpleObject method (around line 345-365)

Add these fields:

```javascript
obj["EditTime"]        = this.m_sEditTime;
obj["EditUserId"]      = this.m_sEditUserId;
obj["EditUserName"]    = this.m_sEditUserName;
obj["ResolveTime"]     = this.m_sResolveTime;
obj["ResolveUserId"]   = this.m_sResolveUserId;
obj["ResolveUserName"] = this.m_sResolveUserName;
```

**Step 7**: Update ReadFromSimpleObject method (around line 367-388)

Add these reads:

```javascript
if (oData["EditTime"])
    this.m_sEditTime = oData["EditTime"];

if (oData["EditUserId"])
    this.m_sEditUserId = oData["EditUserId"];

if (oData["EditUserName"])
    this.m_sEditUserName = oData["EditUserName"];

if (oData["ResolveTime"])
    this.m_sResolveTime = oData["ResolveTime"];

if (oData["ResolveUserId"])
    this.m_sResolveUserId = oData["ResolveUserId"];

if (oData["ResolveUserName"])
    this.m_sResolveUserName = oData["ResolveUserName"];
```

### Task 1.2: Update Cell Comments

**File**: `sdkjs/cell/model/CellComment.js`

Apply similar changes to the comment data structure used in spreadsheets. Look for the comment class definition and add the same fields.

### Task 1.3: Update Slide Comments

**File**: `sdkjs/slide/Editor/Format/Comments.js`

Apply similar changes to the comment data structure used in presentations.

## Phase 2: API Changes

### Task 2.1: Add History Description

**File**: `sdkjs/common/HistoryCommon.js`

**Step 1**: Add new history type (around line 4412)

```javascript
window['AscDFH'].historydescription_Document_ResolveComment = 0x0200; // Use next available number
```

**Step 2**: Add string description (around line 397)

```javascript
case AscDFH.historydescription_Document_ResolveComment:
    sString = "Document_ResolveComment";
    break;
```

### Task 2.2: Create Separate Resolve Function in Word API

**File**: `sdkjs/word/api.js`

**Step 1**: Add new function (after line 7368)

```javascript
/**
 * Resolve or unresolve a comment
 * @param {string} Id - Comment ID
 * @param {boolean} isResolved - true to resolve, false to unresolve
 */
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
            
            if (isResolved)
            {
                // Set resolve timestamp and user
                var currentTime = new Date().getTime().toString();
                oCommentData.SetResolveTime(currentTime);
                
                if (this.DocInfo)
                {
                    oCommentData.SetResolveUser(
                        this.DocInfo.get_UserId(),
                        this.DocInfo.get_UserName()
                    );
                }
            }
            else
            {
                // Unresolving - clear resolve data
                oCommentData.SetResolveTime(null);
                oCommentData.SetResolveUser(null, null);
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

**Step 2**: Export the function (around line 15100)

```javascript
asc_docs_api.prototype['asc_resolveComment'] = asc_docs_api.prototype.asc_resolveComment;
```

### Task 2.3: Update Edit Comment Function

**File**: `sdkjs/word/api.js`

**Modify**: Lines 7348-7368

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
        
        // ADD: Set edit timestamp and user
        var currentTime = new Date().getTime().toString();
        CommentData.SetEditTime(currentTime);
        
        if (this.DocInfo)
        {
            CommentData.SetEditUser(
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

### Task 2.4: Update ResolveAllComments Function

**File**: `sdkjs/word/api.js`

**Modify**: Lines 7518-7548

Change the resolve logic to use the new timestamp tracking:

```javascript
for (var nIndex = 0, nCount = arrCommentsId.length; nIndex < nCount; ++nIndex)
{
    var oComment = oLogicDocument.Comments.Get_ById(arrCommentsId[nIndex]);
    if (oComment && AscCommon.UserInfoParser.canEditComment(oComment.GetUserName()) 
        && !oComment.IsSolved() && oComment.GetData())
    {
        var oCommentData = oComment.GetData().Copy();
        oCommentData.SetSolved(true);
        
        // ADD: Set resolve timestamp and user
        var currentTime = new Date().getTime().toString();
        oCommentData.SetResolveTime(currentTime);
        
        if (this.DocInfo)
        {
            oCommentData.SetResolveUser(
                this.DocInfo.get_UserId(),
                this.DocInfo.get_UserName()
            );
        }
        
        oComment.SetData(oCommentData);
        this.sync_ChangeCommentData(arrCommentsId[nIndex], oCommentData);
    }
}
```

### Task 2.5: Add Similar Functions for Cell and Slide

Repeat Tasks 2.2-2.4 for:
- **Cell**: `sdkjs/cell/api.js`
- **Slide**: `sdkjs/slide/api.js`

## Phase 3: UI Model Changes

### Task 3.1: Update Comment Model

**File**: `web-apps/apps/common/main/lib/model/Comment.js`

**Modify**: Lines 45-100

```javascript
Common.Models.Comment = Backbone.Model.extend({
    defaults: {
        uid                 : 0,
        guid                : '',
        userid              : 0,
        username            : 'Guest',
        parsedName          : 'Guest',
        parsedGroups        : undefined,
        usercolor           : null,
        date                : undefined,
        
        // ADD NEW FIELDS:
        editTime            : null,
        editUserId          : null,
        editUserName        : null,
        
        resolveTime         : null,
        resolveUserId       : null,
        resolveUserName     : null,
        
        quote               : '',
        comment             : '',
        resolved            : false,
        lock                : false,
        lockuserid          : '',
        unattached          : false,
        userdata            : '',
        position            : -1,

        id                  : Common.UI.getId(),
        time                : 0,
        showReply           : false,
        showReplyInPopover  : false,
        editText            : false,
        editTextInPopover   : false,
        last                : undefined,
        replys              : [],
        hideAddReply        : false,
        scope               : null,
        hide                : false,
        filtered            : false,
        hint                : false,
        fullInfoInHint      : false,
        dummy               : undefined,
        editable            : true,
        removable           : true,
        
        // ADD NEW PERMISSION FLAGS:
        canEdit             : true,
        canResolve          : true
    }
});
```

### Task 3.2: Update Data Mapping

Find where comment data is mapped from API to UI model and add mapping for new fields:

```javascript
// Map edit tracking
editTime: commentData.GetEditTime(),
editUserId: commentData.GetEditUserId(),
editUserName: commentData.GetEditUserName(),

// Map resolve tracking
resolveTime: commentData.GetResolveTime(),
resolveUserId: commentData.GetResolveUserId(),
resolveUserName: commentData.GetResolveUserName()
```

## Phase 4: UI Template Changes

### Task 4.1: Update Comment Template

**File**: `web-apps/apps/common/main/lib/template/Comments.template`

**Step 1**: Update user info section (lines 15-19)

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
        <div class="resolve-info">
            <span class="resolve-indicator" 
                  data-toggle="tooltip" 
                  title="Resolved by <%=resolveUserName%> on <%=scope.formatDate(resolveTime)%>">
                ✓ Resolved
            </span>
        </div>
    <% } %>
</div>
```

**Step 2**: Separate edit and resolve buttons (lines 103-111)

```html
<!-- edit buttons - SEPARATED -->

<% if (!editText && !lock) { %>
    <div class="edit-ct">
        <% if (!scope.viewmode) { %>
            <!-- Edit button - separate permission -->
            <% if (canEdit) { %>
                <div class="btn-edit-common img-commonctrl" 
                     data-toggle="tooltip" 
                     title="<%=textEdit%>"></div>
            <% } %>
            
            <!-- Delete button -->
            <% if (removable) { %>
                <div class="btn-delete img-commonctrl" 
                     data-toggle="tooltip" 
                     title="<%=textRemove%>"></div>
            <% } %>
        <% } %>
        
        <!-- Resolve button - separate permission -->
        <% if (canResolve && !scope.viewmode) { %>
            <div class="btn-resolve-ct">
                <div class="btn-resolve <% if (resolved) print('img-commonctrl comment-resolved') %>" 
                     data-toggle="tooltip"
                     data-action="resolve"
                     title="<% if (resolved) { %><%=textUnresolve%><% } else { %><%=textResolve%><% } %>"></div>
            </div>
        <% } else if ((!canResolve || scope.viewmode) && resolved) { %>
            <div class="icon-resolve i-comment-resolved img-commonctrl" 
                 data-toggle="tooltip"
                 title="<%=textResolved%>"></div>
        <% } %>
    </div>
<% } %>
```

### Task 4.2: Add CSS Styles

Create new CSS for separated buttons:

```css
.btn-resolve-ct {
    display: inline-block;
    margin-left: 8px;
}

.edit-indicator {
    font-style: italic;
    color: #888;
    font-size: 0.9em;
    margin-left: 4px;
}

.resolve-info {
    margin-top: 4px;
    font-size: 0.9em;
}

.resolve-indicator {
    color: #4CAF50;
    font-weight: 500;
}
```

## Phase 5: Event Handler Changes

### Task 5.1: Update Comment View Event Handlers

**File**: `web-apps/apps/common/main/lib/view/Comments.js`

Find the event handler for resolve button and update it to call the new API:

```javascript
// Old code (find and replace):
// this.api.asc_changeComment(id, commentData);

// New code for resolve action:
onResolveClick: function(e) {
    var btn = $(e.currentTarget);
    var id = btn.closest('.user-comment-item').attr('id');
    var comment = this.findComment(id);
    
    if (comment) {
        var isResolved = !comment.get('resolved');
        
        // Call new resolve API instead of changeComment
        this.api.asc_resolveComment(id, isResolved);
    }
}
```

### Task 5.2: Update Event Bindings

Make sure resolve button triggers the new handler:

```javascript
events: {
    'click .btn-edit-common': 'onEditClick',
    'click .btn-delete': 'onDeleteClick',
    'click .btn-resolve': 'onResolveClick',  // Separate handler
    // ... other events
}
```

## Phase 6: Localization

### Task 6.1: Add New Strings

Add to localization files:

```javascript
"textEdit": "Edit",
"textResolve": "Resolve",
"textUnresolve": "Unresolve",
"textResolved": "Resolved",
"textEditedBy": "Edited by {0} on {1}",
"textResolvedBy": "Resolved by {0} on {1}"
```

## Phase 7: Testing

### Task 7.1: Unit Tests

Create tests for:
- CCommentData new methods
- Timestamp setting on edit
- Timestamp setting on resolve
- Serialization/deserialization

### Task 7.2: Integration Tests

Test scenarios:
1. Create comment → verify creation timestamp
2. Edit comment → verify edit timestamp updates
3. Resolve comment → verify resolve timestamp set
4. Unresolve comment → verify resolve timestamp cleared
5. Edit resolved comment → verify both timestamps maintained

### Task 7.3: UI Tests

Test:
- Edit button works independently
- Resolve button works independently
- Timestamps display correctly
- Tooltips show correct information
- Permissions work correctly

### Task 7.4: Backward Compatibility Tests

Test:
- Open old document with comments
- Verify comments display correctly
- Verify edit/resolve still works
- Verify no data loss

## Phase 8: Documentation

### Task 8.1: API Documentation

Document new functions:
- `asc_resolveComment(id, isResolved)`
- New fields in comment data structure

### Task 8.2: User Documentation

Update user guides:
- Explain separate edit/resolve buttons
- Explain timestamp indicators
- Explain permission model

## Rollout Plan

### Stage 1: Internal Testing (Week 1-2)
- Deploy to development environment
- Internal QA testing
- Fix critical bugs

### Stage 2: Beta Testing (Week 3-4)
- Deploy to beta users
- Collect feedback
- Fix reported issues

### Stage 3: Production Release (Week 5)
- Deploy to production
- Monitor for issues
- Provide user support

## Rollback Plan

If critical issues are found:

1. **Immediate**: Disable new features via feature flag
2. **Short-term**: Revert to previous version
3. **Long-term**: Fix issues and redeploy

## Success Metrics

- [ ] Edit and resolve are separate operations
- [ ] Edit timestamp updates correctly
- [ ] Resolve timestamp records correctly
- [ ] Old documents work without issues
- [ ] No performance degradation
- [ ] User feedback is positive

## Risk Mitigation

### Risk 1: Data Migration Issues
**Mitigation**: Extensive testing with old documents, graceful handling of missing fields

### Risk 2: Performance Impact
**Mitigation**: Profile code, optimize if needed, consider lazy loading

### Risk 3: User Confusion
**Mitigation**: Clear UI indicators, tooltips, user documentation

### Risk 4: Backward Compatibility
**Mitigation**: Version checking, migration scripts, fallback logic

## Conclusion

This implementation plan provides a structured approach to:
1. Separating edit from resolve functionality
2. Adding proper timestamp tracking
3. Maintaining backward compatibility
4. Ensuring quality through testing

Follow this plan step-by-step for successful implementation.
