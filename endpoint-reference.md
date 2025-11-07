# Claude.ai API Endpoint Reference

## Table of Contents
1. [Current Endpoints](#current-endpoints)
2. [Authentication](#authentication)
3. [Common Patterns](#common-patterns)
4. [File Upload Mechanism](#file-upload-mechanism)
5. [Proposed Projects Endpoints](#proposed-projects-endpoints)
6. [Proposed Code Endpoints](#proposed-code-endpoints)

---

## Current Endpoints

### Base URL
```
https://claude.ai/api
```

### 1. Get Organization ID

**Endpoint:** `GET /api/organizations`

**Purpose:** Retrieve the organization UUID for the authenticated user

**Headers:**
```http
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:109.0) Gecko/20100101 Firefox/115.0
Accept-Language: en-US,en;q=0.5
Referer: https://claude.ai/chats
Content-Type: application/json
Sec-Fetch-Dest: empty
Sec-Fetch-Mode: cors
Sec-Fetch-Site: same-origin
Connection: keep-alive
Cookie: {cookie_value}
```

**Response:**
```json
[
  {
    "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "name": "Organization Name",
    "created_at": "2024-01-01T00:00:00.000000Z",
    "updated_at": "2024-01-01T00:00:00.000000Z",
    "capabilities": []
  }
]
```

**Implementation Reference:** `claude_api.py:15-35`

---

### 2. List All Conversations

**Endpoint:** `GET /api/organizations/{organization_id}/chat_conversations`

**Purpose:** Retrieve all chat conversations for the organization

**URL Parameters:**
- `organization_id` (string): Organization UUID

**Headers:** Same as Get Organization ID

**Response:**
```json
[
  {
    "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "name": "Conversation Title",
    "summary": "",
    "model": "claude-2",
    "created_at": "2024-01-01T00:00:00.000000Z",
    "updated_at": "2024-01-01T00:00:00.000000Z"
  }
]
```

**Status Codes:**
- `200 OK`: Success
- `4xx`: Error (see response text)

**Implementation Reference:** `claude_api.py:51-74`

---

### 3. Create New Chat

**Endpoint:** `POST /api/organizations/{organization_id}/chat_conversations`

**Purpose:** Create a new chat conversation

**URL Parameters:**
- `organization_id` (string): Organization UUID

**Request Body:**
```json
{
  "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": ""
}
```

**Headers:**
```http
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:109.0) Gecko/20100101 Firefox/115.0
Accept-Language: en-US,en;q=0.5
Referer: https://claude.ai/chats
Content-Type: application/json
Origin: https://claude.ai
DNT: 1
Connection: keep-alive
Cookie: {cookie_value}
Sec-Fetch-Dest: empty
Sec-Fetch-Mode: cors
Sec-Fetch-Site: same-origin
TE: trailers
```

**Response:**
```json
{
  "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "",
  "summary": "",
  "model": "claude-2",
  "created_at": "2024-01-01T00:00:00.000000Z",
  "updated_at": "2024-01-01T00:00:00.000000Z"
}
```

**Implementation Reference:** `claude_api.py:196-220`

---

### 4. Send Message

**Endpoint:** `POST /api/append_message`

**Purpose:** Send a message to Claude and receive a streaming response

**Request Body:**
```json
{
  "completion": {
    "prompt": "Your message here",
    "timezone": "Asia/Kolkata",
    "model": "claude-2"
  },
  "organization_uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "conversation_uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "text": "Your message here",
  "attachments": []
}
```

**With Attachments:**
```json
{
  "completion": {
    "prompt": "Summarize this document",
    "timezone": "Asia/Kolkata",
    "model": "claude-2"
  },
  "organization_uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "conversation_uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "text": "Summarize this document",
  "attachments": [
    {
      "file_name": "document.pdf",
      "file_type": "application/pdf",
      "file_size": 12345,
      "extracted_content": "..."
    }
  ]
}
```

**Headers:**
```http
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:109.0) Gecko/20100101 Firefox/115.0
Accept: text/event-stream, text/event-stream
Accept-Language: en-US,en;q=0.5
Referer: https://claude.ai/chats
Content-Type: application/json
Origin: https://claude.ai
DNT: 1
Connection: keep-alive
Cookie: {cookie_value}
Sec-Fetch-Dest: empty
Sec-Fetch-Mode: cors
Sec-Fetch-Site: same-origin
TE: trailers
```

**Response Format (Server-Sent Events):**
```
data: {"completion":" Hello","stop_reason":null,"model":"claude-2"}

data: {"completion":"!","stop_reason":null,"model":"claude-2"}

data: {"completion":" How","stop_reason":null,"model":"claude-2"}

data: {"completion":" can","stop_reason":null,"model":"claude-2"}

data: {"completion":" I","stop_reason":"stop_sequence","model":"claude-2"}
```

**Timeout:** 500 seconds (configurable)

**Implementation Reference:** `claude_api.py:77-136`

---

### 5. Get Conversation History

**Endpoint:** `GET /api/organizations/{organization_id}/chat_conversations/{conversation_id}`

**Purpose:** Retrieve the complete history of a conversation

**URL Parameters:**
- `organization_id` (string): Organization UUID
- `conversation_id` (string): Conversation UUID

**Headers:** Same as Get Organization ID

**Response:**
```json
{
  "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "Conversation Title",
  "summary": "",
  "model": "claude-2",
  "created_at": "2024-01-01T00:00:00.000000Z",
  "updated_at": "2024-01-01T00:00:00.000000Z",
  "chat_messages": [
    {
      "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
      "text": "User message",
      "sender": "human",
      "index": 0,
      "created_at": "2024-01-01T00:00:00.000000Z",
      "updated_at": "2024-01-01T00:00:00.000000Z",
      "attachments": []
    },
    {
      "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
      "text": "Claude response",
      "sender": "assistant",
      "index": 1,
      "created_at": "2024-01-01T00:00:00.000000Z",
      "updated_at": "2024-01-01T00:00:00.000000Z",
      "attachments": []
    }
  ]
}
```

**Implementation Reference:** `claude_api.py:168-188`

---

### 6. Delete Conversation

**Endpoint:** `DELETE /api/organizations/{organization_id}/chat_conversations/{conversation_id}`

**Purpose:** Delete a specific conversation

**URL Parameters:**
- `organization_id` (string): Organization UUID
- `conversation_id` (string): Conversation UUID

**Request Body:**
```json
"conversation_uuid"
```

**Headers:**
```http
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:109.0) Gecko/20100101 Firefox/115.0
Accept-Language: en-US,en;q=0.5
Content-Type: application/json
Content-Length: 38
Referer: https://claude.ai/chats
Origin: https://claude.ai
Sec-Fetch-Dest: empty
Sec-Fetch-Mode: cors
Sec-Fetch-Site: same-origin
Connection: keep-alive
Cookie: {cookie_value}
TE: trailers
```

**Response:**
- `204 No Content`: Success
- Other status codes indicate failure

**Implementation Reference:** `claude_api.py:139-165`

---

### 7. Rename Conversation

**Endpoint:** `POST /api/rename_chat`

**Purpose:** Rename a chat conversation

**Request Body:**
```json
{
  "organization_uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "conversation_uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "title": "New Title"
}
```

**Headers:** Same as Send Message

**Response:**
- `200 OK`: Success
- Other status codes indicate failure

**Implementation Reference:** `claude_api.py:278-306`

---

### 8. Upload/Convert Document

**Endpoint:** `POST /api/convert_document`

**Purpose:** Upload and convert a document for attachment to messages

**Content-Type:** `multipart/form-data`

**Form Data:**
- `file`: File upload (with filename and content-type)
- `orgUuid`: Organization UUID (text field)

**Supported File Types:**
- `.pdf` → `application/pdf`
- `.txt` → `text/plain`
- `.csv` → `text/csv`
- Other → `application/octet-stream`

**Headers:**
```http
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:109.0) Gecko/20100101 Firefox/115.0
Accept-Language: en-US,en;q=0.5
Referer: https://claude.ai/chats
Origin: https://claude.ai
Sec-Fetch-Dest: empty
Sec-Fetch-Mode: cors
Sec-Fetch-Site: same-origin
Connection: keep-alive
Cookie: {cookie_value}
TE: trailers
```

**Response (Success):**
```json
{
  "file_name": "document.pdf",
  "file_type": "application/pdf",
  "file_size": 12345,
  "extracted_content": "Extracted text content from the document..."
}
```

**Response (Failure):**
- `status_code != 200`: Returns `False`

**Special Case - Text Files:**
For `.txt` files, the upload is handled locally without API call:
```json
{
  "file_name": "document.txt",
  "file_type": "text/plain",
  "file_size": 1024,
  "extracted_content": "File contents read directly"
}
```

**Implementation Reference:** `claude_api.py:232-273`

---

## Authentication

### Cookie-Based Authentication

All endpoints require authentication via cookies obtained from the browser session.

**Cookie Format:**
The cookie should include all claude.ai session cookies. Recommended approach is to copy the entire `Cookie` header from browser DevTools.

**Required Cookie Components:**
Based on the README, the cookie typically includes:
- Session identifier
- Authentication tokens
- User preferences

**How to Obtain:**

1. **Network Tab Method (Recommended):**
   - Open DevTools (F12)
   - Go to Network tab
   - Visit claude.ai and perform any action
   - Find any request to claude.ai
   - Copy the entire `Cookie` header value

2. **Storage Tab Method:**
   - Open DevTools (F12)
   - Go to Application/Storage tab
   - Find claude.ai cookies
   - Manually construct cookie string from all values

**Security Note:** Cookies should be stored securely (e.g., environment variables) and never committed to version control.

---

## Common Patterns

### 1. Standard Headers

All requests share these common headers:

```python
headers = {
    'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:109.0) Gecko/20100101 Firefox/115.0',
    'Accept-Language': 'en-US,en;q=0.5',
    'Referer': 'https://claude.ai/chats',
    'Content-Type': 'application/json',
    'Sec-Fetch-Dest': 'empty',
    'Sec-Fetch-Mode': 'cors',
    'Sec-Fetch-Site': 'same-origin',
    'Connection': 'keep-alive',
    'Cookie': f'{cookie_value}'
}
```

**Additional Headers for POST Requests:**
```python
'Origin': 'https://claude.ai',
'DNT': '1',
'TE': 'trailers'
```

### 2. Organization UUID Pattern

The `organization_id` is required for most endpoints and follows this pattern:
1. Obtained once during client initialization
2. Cached for subsequent requests
3. Used in URL path construction: `/api/organizations/{organization_id}/...`

### 3. Conversation UUID Management

**UUID Generation:**
```python
import uuid

def generate_uuid():
    random_uuid = uuid.uuid4()
    random_uuid_str = str(random_uuid)
    # Format: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
    return random_uuid_str
```

**UUID Lifecycle:**
- Generated client-side for new conversations
- Sent in POST request to create conversation
- Returned from server for confirmation
- Used for subsequent message operations

### 4. Error Response Handling

**Current Implementation:**
```python
if response.status_code == 200:
    return data
else:
    print(f"Error: {response.status_code} - {response.text}")
    return None
```

**Status Code Patterns:**
- `200 OK`: Successful GET/POST
- `204 No Content`: Successful DELETE
- `4xx`: Client errors (authentication, validation)
- `5xx`: Server errors

**No Retry Logic:** The current implementation does not include automatic retry logic for failed requests.

### 5. Rate Limit Detection

**Current State:** No explicit rate limit handling is implemented.

**Potential Rate Limit Indicators:**
- HTTP 429 (Too Many Requests)
- HTTP 503 (Service Unavailable)
- Error messages in response text

**Recommended Pattern:**
```python
import time

def handle_rate_limit(response):
    if response.status_code == 429:
        retry_after = response.headers.get('Retry-After', 60)
        time.sleep(int(retry_after))
        return True
    return False
```

### 6. Browser Impersonation

The implementation uses `curl_cffi` with Chrome browser impersonation:

```python
from curl_cffi import requests

response = requests.get(url, headers=headers, impersonate="chrome110")
```

**Purpose:** Bypass bot detection and appear as a legitimate browser request.

### 7. Streaming Response Handling

**Pattern for SSE (Server-Sent Events):**

```python
response = requests.post(url, headers=headers, data=payload, timeout=500)
decoded_data = response.content.decode("utf-8")
decoded_data = re.sub('\n+', '\n', decoded_data).strip()
data_strings = decoded_data.split('\n')

completions = []
for data_string in data_strings:
    json_str = data_string[6:].strip()  # Remove "data: " prefix
    data = json.loads(json_str)
    if 'completion' in data:
        completions.append(data['completion'])

answer = ''.join(completions)
```

**Key Points:**
- Accept header includes `text/event-stream`
- Response is line-based with `data: ` prefix
- Each line contains a JSON object with incremental completion
- Final response is concatenated from all completion chunks

---

## File Upload Mechanism

### Overview

The file upload system uses two different approaches depending on file type:

1. **Text Files (.txt):** Processed locally
2. **Other Files:** Uploaded via API for server-side conversion

### Text File Handling

**Process:**
```python
if file_path.endswith('.txt'):
    file_name = os.path.basename(file_path)
    file_size = os.path.getsize(file_path)
    file_type = "text/plain"

    with open(file_path, 'r', encoding='utf-8') as file:
        file_content = file.read()

    return {
        "file_name": file_name,
        "file_type": file_type,
        "file_size": file_size,
        "extracted_content": file_content
    }
```

**Implementation Reference:** `claude_api.py:233-245`

### Document Conversion (PDF, CSV, etc.)

**Endpoint:** `POST /api/convert_document`

**Request Structure:**
```python
url = 'https://claude.ai/api/convert_document'

file_name = os.path.basename(file_path)
content_type = get_content_type(file_path)

files = {
    'file': (file_name, open(file_path, 'rb'), content_type),
    'orgUuid': (None, organization_id)
}

response = requests.post(url, headers=headers, files=files)
```

**Content-Type Mapping:**
```python
def get_content_type(file_path):
    extension = os.path.splitext(file_path)[-1].lower()

    content_types = {
        '.pdf': 'application/pdf',
        '.txt': 'text/plain',
        '.csv': 'text/csv'
    }

    return content_types.get(extension, 'application/octet-stream')
```

**Implementation Reference:** `claude_api.py:37-48`, `claude_api.py:246-273`

### Multipart/Form-Data Structure

**HTTP Request Example:**
```http
POST /api/convert_document HTTP/1.1
Host: claude.ai
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW
Cookie: {cookie_value}

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="file"; filename="document.pdf"
Content-Type: application/pdf

{binary file content}
------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="orgUuid"

xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
------WebKitFormBoundary7MA4YWxkTrZu0gW--
```

### Attachment Linking to Messages

**Process Flow:**

1. **Upload File First:**
```python
attachment_response = upload_attachment(file_path)
```

2. **Get Attachment Metadata:**
```json
{
  "file_name": "document.pdf",
  "file_type": "application/pdf",
  "file_size": 12345,
  "extracted_content": "..."
}
```

3. **Include in Message Request:**
```python
payload = {
    "completion": {...},
    "organization_uuid": org_id,
    "conversation_uuid": conv_id,
    "text": prompt,
    "attachments": [attachment_response]  # Array of attachment objects
}
```

**Implementation Reference:** `claude_api.py:80-91`

### File Size Limits

**Current Implementation:** No explicit file size limits are enforced in the code.

**Likely Server-Side Limits:**
- Based on Claude's web interface, typical limits are around 10-100MB per file
- Multiple files can be attached to a single message

**Error Handling:**
```python
if attachment_response:
    attachments = [attachment_response]
else:
    return {"Error: Invalid file format. Please try again."}
```

### Multiple File Support

**Current Implementation:**
```python
# Single file
attachment_response = self.upload_attachment(file_path)
attachments = [attachment_response]

# The attachments field is an array, suggesting multi-file support
payload = {
    "attachments": attachments  # Array can contain multiple items
}
```

**Enhancement for Multiple Files:**
```python
def send_message_with_files(self, prompt, conversation_id, file_paths=None):
    attachments = []

    if file_paths:
        for file_path in file_paths:
            attachment = self.upload_attachment(file_path)
            if attachment:
                attachments.append(attachment)

    payload = {
        "attachments": attachments
    }
```

---

## Proposed Projects Endpoints

Based on the Claude Projects feature research and existing API patterns, here are the proposed endpoints for Projects functionality.

### Projects Feature Overview

Claude Projects provide:
- **Knowledge Base:** Up to 200K tokens (~500 pages) of custom context
- **Custom Instructions:** Project-specific guidelines and behavior
- **Isolated Workspaces:** Separate chat histories per project
- **File Management:** Upload and manage project documents
- **Availability:** Pro and Team plans only

### 1. List All Projects

**Endpoint:** `GET /api/organizations/{organization_id}/projects`

**Purpose:** Retrieve all projects for the organization

**Request Headers:** Standard headers (see Common Patterns)

**Response:**
```json
[
  {
    "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "name": "My Project",
    "description": "Project description",
    "created_at": "2024-01-01T00:00:00.000000Z",
    "updated_at": "2024-01-01T00:00:00.000000Z",
    "custom_instructions": "Act as a Python expert...",
    "knowledge_base_size": 45000,
    "knowledge_base_limit": 200000,
    "conversation_count": 12,
    "document_count": 5
  }
]
```

**Status Codes:**
- `200 OK`: Success
- `401 Unauthorized`: Invalid authentication
- `403 Forbidden`: Feature not available on plan

---

### 2. Create New Project

**Endpoint:** `POST /api/organizations/{organization_id}/projects`

**Purpose:** Create a new project workspace

**Request Body:**
```json
{
  "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "My New Project",
  "description": "Optional project description",
  "custom_instructions": "You are an expert in...\n\nAlways respond with..."
}
```

**Response:**
```json
{
  "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "My New Project",
  "description": "Optional project description",
  "created_at": "2024-01-01T00:00:00.000000Z",
  "updated_at": "2024-01-01T00:00:00.000000Z",
  "custom_instructions": "You are an expert in...",
  "knowledge_base_size": 0,
  "knowledge_base_limit": 200000,
  "conversation_count": 0,
  "document_count": 0
}
```

**Status Codes:**
- `201 Created`: Success
- `400 Bad Request`: Invalid input
- `403 Forbidden`: Plan limit reached

---

### 3. Get Project Details

**Endpoint:** `GET /api/organizations/{organization_id}/projects/{project_id}`

**Purpose:** Retrieve details and metadata for a specific project

**Response:**
```json
{
  "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "My Project",
  "description": "Project description",
  "created_at": "2024-01-01T00:00:00.000000Z",
  "updated_at": "2024-01-01T00:00:00.000000Z",
  "custom_instructions": "Act as a Python expert...",
  "knowledge_base_size": 45000,
  "knowledge_base_limit": 200000,
  "conversation_count": 12,
  "document_count": 5,
  "documents": [
    {
      "uuid": "doc-uuid-1",
      "file_name": "requirements.txt",
      "file_type": "text/plain",
      "file_size": 2048,
      "token_count": 512,
      "uploaded_at": "2024-01-01T00:00:00.000000Z"
    }
  ],
  "conversations": [
    {
      "uuid": "conv-uuid-1",
      "name": "Initial Setup",
      "created_at": "2024-01-01T00:00:00.000000Z",
      "updated_at": "2024-01-01T00:00:00.000000Z",
      "message_count": 8
    }
  ]
}
```

---

### 4. Update Project

**Endpoint:** `PATCH /api/organizations/{organization_id}/projects/{project_id}`

**Purpose:** Update project name, description, or custom instructions

**Request Body:**
```json
{
  "name": "Updated Project Name",
  "description": "Updated description",
  "custom_instructions": "New custom instructions..."
}
```

**Response:** Updated project object (same as Get Project Details)

**Status Codes:**
- `200 OK`: Success
- `400 Bad Request`: Invalid input
- `404 Not Found`: Project doesn't exist

---

### 5. Delete Project

**Endpoint:** `DELETE /api/organizations/{organization_id}/projects/{project_id}`

**Purpose:** Delete a project and all associated data

**Response:**
- `204 No Content`: Success
- `404 Not Found`: Project doesn't exist

**Note:** This action deletes:
- All project conversations
- All knowledge base documents
- Custom instructions
- Project metadata

---

### 6. Upload Project Document

**Endpoint:** `POST /api/organizations/{organization_id}/projects/{project_id}/docs`

**Purpose:** Upload a document to the project's knowledge base

**Content-Type:** `multipart/form-data`

**Form Data:**
- `file`: Document file
- `orgUuid`: Organization UUID
- `projectUuid`: Project UUID

**Supported File Types:**
- PDF, DOCX, CSV, TXT, HTML, ODT, RTF, EPUB

**Response:**
```json
{
  "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "file_name": "documentation.pdf",
  "file_type": "application/pdf",
  "file_size": 245678,
  "token_count": 12500,
  "extracted_content": "Full text extraction...",
  "uploaded_at": "2024-01-01T00:00:00.000000Z",
  "status": "processed"
}
```

**Status Codes:**
- `201 Created`: Successfully uploaded
- `400 Bad Request`: Invalid file type or size
- `413 Payload Too Large`: Token limit exceeded

**Token Limit Error Response:**
```json
{
  "error": "knowledge_base_limit_exceeded",
  "message": "Adding this document would exceed the 200K token limit",
  "current_usage": 195000,
  "document_tokens": 12500,
  "limit": 200000
}
```

---

### 7. List Project Documents

**Endpoint:** `GET /api/organizations/{organization_id}/projects/{project_id}/docs`

**Purpose:** List all documents in the project's knowledge base

**Response:**
```json
{
  "documents": [
    {
      "uuid": "doc-uuid-1",
      "file_name": "requirements.txt",
      "file_type": "text/plain",
      "file_size": 2048,
      "token_count": 512,
      "uploaded_at": "2024-01-01T00:00:00.000000Z",
      "status": "processed"
    },
    {
      "uuid": "doc-uuid-2",
      "file_name": "design.pdf",
      "file_type": "application/pdf",
      "file_size": 125000,
      "token_count": 8500,
      "uploaded_at": "2024-01-01T00:00:00.000000Z",
      "status": "processed"
    }
  ],
  "total_documents": 2,
  "total_tokens": 9012,
  "token_limit": 200000
}
```

---

### 8. Delete Project Document

**Endpoint:** `DELETE /api/organizations/{organization_id}/projects/{project_id}/docs/{document_id}`

**Purpose:** Remove a document from the project's knowledge base

**Response:**
- `204 No Content`: Success
- `404 Not Found`: Document doesn't exist

---

### 9. Create Project Conversation

**Endpoint:** `POST /api/organizations/{organization_id}/projects/{project_id}/conversations`

**Purpose:** Create a new conversation within the project context

**Request Body:**
```json
{
  "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "New Feature Discussion"
}
```

**Response:**
```json
{
  "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "New Feature Discussion",
  "project_uuid": "project-uuid",
  "created_at": "2024-01-01T00:00:00.000000Z",
  "updated_at": "2024-01-01T00:00:00.000000Z",
  "message_count": 0,
  "model": "claude-2"
}
```

**Note:** This conversation will have access to:
- All project knowledge base documents
- Custom instructions from project settings
- Project-specific context

---

### 10. Send Message in Project Context

**Endpoint:** `POST /api/projects/append_message`

**Purpose:** Send a message within a project conversation (includes knowledge base context)

**Request Body:**
```json
{
  "completion": {
    "prompt": "Based on the requirements document, what should we implement first?",
    "timezone": "UTC",
    "model": "claude-2"
  },
  "organization_uuid": "org-uuid",
  "project_uuid": "project-uuid",
  "conversation_uuid": "conv-uuid",
  "text": "Based on the requirements document, what should we implement first?",
  "attachments": [],
  "use_knowledge_base": true
}
```

**Additional Parameters:**
- `use_knowledge_base` (boolean): Whether to include project knowledge in context
- `project_uuid` (string): Required for project-scoped conversations

**Response:** Same SSE format as regular messages (see Current Endpoints #4)

**Special Behavior:**
- Claude will reference knowledge base documents automatically
- Custom instructions are applied to all responses
- Context window includes project knowledge (up to 200K tokens)

---

## Proposed Code Endpoints

Based on research into Claude Code features and the GitHub integration patterns, here are proposed endpoints for the `/code` workspace functionality.

### Claude Code Feature Overview

Claude Code provides:
- **Workspace Management:** Connect GitHub/GitLab repositories
- **Codebase Mapping:** AI-powered code understanding and navigation
- **Autonomous Development:** Multi-step task execution with tool use
- **Git Integration:** Read issues, write code, create PRs
- **Local Terminal Access:** Run tests, build, and deploy

### Authentication Flow

Claude Code requires both claude.ai authentication and external service authorization.

### 1. Initialize Code Workspace

**Endpoint:** `POST /api/organizations/{organization_id}/code/workspaces`

**Purpose:** Create a new Code workspace session

**Request Body:**
```json
{
  "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "My Project Workspace",
  "source_type": "github",
  "workspace_config": {
    "model": "claude-sonnet-4.5",
    "tools_enabled": ["bash", "edit", "read", "web_search"],
    "max_iterations": 100
  }
}
```

**Response:**
```json
{
  "uuid": "workspace-uuid",
  "name": "My Project Workspace",
  "source_type": "github",
  "status": "pending_auth",
  "created_at": "2024-01-01T00:00:00.000000Z",
  "auth_url": "https://github.com/login/oauth/authorize?client_id=...",
  "workspace_config": {
    "model": "claude-sonnet-4.5",
    "tools_enabled": ["bash", "edit", "read", "web_search"],
    "max_iterations": 100
  }
}
```

**Status Values:**
- `pending_auth`: Waiting for OAuth completion
- `connecting`: Fetching repository
- `active`: Ready for use
- `error`: Setup failed

---

### 2. GitHub OAuth Callback

**Endpoint:** `POST /api/code/auth/github/callback`

**Purpose:** Complete GitHub OAuth flow and link repository

**Request Body:**
```json
{
  "workspace_uuid": "workspace-uuid",
  "code": "github_oauth_code",
  "state": "csrf_state_token"
}
```

**Response:**
```json
{
  "workspace_uuid": "workspace-uuid",
  "status": "connecting",
  "github_user": "username",
  "repositories_available": [
    {
      "full_name": "username/repo-name",
      "private": false,
      "default_branch": "main"
    }
  ]
}
```

---

### 3. Connect Repository to Workspace

**Endpoint:** `POST /api/organizations/{organization_id}/code/workspaces/{workspace_id}/connect`

**Purpose:** Link a specific repository to the workspace

**Request Body:**
```json
{
  "repository": "username/repo-name",
  "branch": "main",
  "access_token": "github_token_from_oauth"
}
```

**Response:**
```json
{
  "workspace_uuid": "workspace-uuid",
  "status": "indexing",
  "repository": {
    "full_name": "username/repo-name",
    "branch": "main",
    "last_commit": "abc123def",
    "file_count": 342,
    "indexing_progress": 0
  }
}
```

---

### 4. Get Workspace Status

**Endpoint:** `GET /api/organizations/{organization_id}/code/workspaces/{workspace_id}`

**Purpose:** Check workspace connection and indexing status

**Response:**
```json
{
  "uuid": "workspace-uuid",
  "name": "My Project Workspace",
  "status": "active",
  "repository": {
    "full_name": "username/repo-name",
    "branch": "main",
    "last_commit": "abc123def",
    "file_count": 342,
    "indexing_progress": 100
  },
  "codebase_map": {
    "indexed_files": 342,
    "total_tokens": 125000,
    "languages": ["Python", "JavaScript", "TypeScript"],
    "entry_points": ["src/main.py", "app.js"],
    "dependencies": {
      "Python": ["requests", "flask", "pytest"],
      "JavaScript": ["react", "axios"]
    }
  },
  "created_at": "2024-01-01T00:00:00.000000Z",
  "updated_at": "2024-01-01T00:00:00.000000Z"
}
```

---

### 5. Create Code Session

**Endpoint:** `POST /api/organizations/{organization_id}/code/workspaces/{workspace_id}/sessions`

**Purpose:** Start a new coding session with task execution

**Request Body:**
```json
{
  "uuid": "session-uuid",
  "name": "Fix authentication bug",
  "task_description": "Fix the JWT token expiration issue in auth.py",
  "context_files": [
    "src/auth.py",
    "tests/test_auth.py"
  ]
}
```

**Response:**
```json
{
  "uuid": "session-uuid",
  "workspace_uuid": "workspace-uuid",
  "name": "Fix authentication bug",
  "status": "active",
  "created_at": "2024-01-01T00:00:00.000000Z",
  "task_description": "Fix the JWT token expiration issue in auth.py",
  "context_files": ["src/auth.py", "tests/test_auth.py"],
  "agent_state": {
    "current_step": 1,
    "total_steps_estimated": 5,
    "tools_used": []
  }
}
```

---

### 6. Send Task to Code Session

**Endpoint:** `POST /api/code/sessions/{session_id}/tasks`

**Purpose:** Send a task for Claude Code to execute (streaming response)

**Request Body:**
```json
{
  "task": "Implement user authentication",
  "session_uuid": "session-uuid",
  "workspace_uuid": "workspace-uuid",
  "organization_uuid": "org-uuid",
  "stream": true,
  "allow_tools": [
    "bash",
    "read",
    "edit",
    "glob",
    "grep",
    "write"
  ]
}
```

**Headers:**
```http
Accept: text/event-stream
Content-Type: application/json
Cookie: {cookie_value}
```

**Response (Server-Sent Events):**

The response streams progress updates, tool calls, and results:

```
data: {"type":"plan","content":"I'll implement user authentication in the following steps:\n1. Read current auth.py\n2. Update authentication logic\n3. Run tests","step":1}

data: {"type":"tool_call","tool":"read","params":{"file_path":"src/auth.py"},"step":2}

data: {"type":"tool_result","tool":"read","result":"... file contents ...","step":2}

data: {"type":"thinking","content":"I need to update the token expiration logic...","step":3}

data: {"type":"tool_call","tool":"edit","params":{"file_path":"src/auth.py","old_string":"...","new_string":"..."},"step":4}

data: {"type":"tool_result","tool":"edit","result":"Successfully edited src/auth.py","step":4}

data: {"type":"tool_call","tool":"bash","params":{"command":"pytest tests/test_auth.py"},"step":5}

data: {"type":"tool_result","tool":"bash","result":"All tests passed","step":5}

data: {"type":"completion","content":"I've successfully fixed the JWT token expiration issue. The changes are in src/auth.py and all tests pass.","stop_reason":"completed","step":6}
```

**Event Types:**
- `plan`: Initial task planning
- `thinking`: Agent reasoning
- `tool_call`: Tool invocation
- `tool_result`: Tool output
- `completion`: Final response
- `error`: Error occurred

---

### 7. Get Session History

**Endpoint:** `GET /api/code/sessions/{session_id}/history`

**Purpose:** Retrieve complete history of a coding session

**Response:**
```json
{
  "session_uuid": "session-uuid",
  "workspace_uuid": "workspace-uuid",
  "tasks": [
    {
      "uuid": "task-1",
      "task": "Fix authentication bug",
      "status": "completed",
      "created_at": "2024-01-01T00:00:00.000000Z",
      "completed_at": "2024-01-01T00:05:00.000000Z",
      "steps": [
        {
          "step_number": 1,
          "type": "tool_call",
          "tool": "read",
          "params": {"file_path": "src/auth.py"},
          "result": "...",
          "timestamp": "2024-01-01T00:01:00.000000Z"
        },
        {
          "step_number": 2,
          "type": "tool_call",
          "tool": "edit",
          "params": {...},
          "result": "Successfully edited",
          "timestamp": "2024-01-01T00:02:00.000000Z"
        }
      ],
      "files_modified": [
        {
          "path": "src/auth.py",
          "changes": 15,
          "additions": 10,
          "deletions": 5
        }
      ],
      "tests_run": [
        {
          "command": "pytest tests/test_auth.py",
          "status": "passed",
          "output": "All tests passed"
        }
      ]
    }
  ]
}
```

---

### 8. Get Codebase Map

**Endpoint:** `GET /api/code/workspaces/{workspace_id}/map`

**Purpose:** Retrieve AI-generated codebase structure and understanding

**Query Parameters:**
- `depth` (integer): How deep to analyze (1-5)
- `focus` (string): Specific directory or pattern

**Response:**
```json
{
  "workspace_uuid": "workspace-uuid",
  "repository": "username/repo-name",
  "map": {
    "structure": {
      "src/": {
        "description": "Main application source code",
        "files": [
          {
            "path": "src/main.py",
            "description": "Application entry point",
            "exports": ["main", "app"],
            "imports": ["flask", "auth"],
            "token_count": 500
          },
          {
            "path": "src/auth.py",
            "description": "Authentication and JWT handling",
            "exports": ["login", "verify_token"],
            "imports": ["jwt", "datetime"],
            "token_count": 750
          }
        ]
      },
      "tests/": {
        "description": "Test suite",
        "files": [...]
      }
    },
    "dependencies": {
      "Python": {
        "flask": "2.0.1",
        "pytest": "7.0.0",
        "jwt": "2.3.0"
      }
    },
    "architecture": {
      "pattern": "MVC",
      "entry_point": "src/main.py",
      "data_flow": "main.py -> routes.py -> models.py -> database",
      "key_modules": [
        {
          "name": "Authentication",
          "files": ["src/auth.py", "src/middleware.py"],
          "description": "Handles user login and JWT tokens"
        }
      ]
    }
  },
  "generated_at": "2024-01-01T00:00:00.000000Z"
}
```

---

### 9. Create Pull Request from Session

**Endpoint:** `POST /api/code/sessions/{session_id}/pull-request`

**Purpose:** Create a GitHub PR with changes from the session

**Request Body:**
```json
{
  "title": "Fix JWT token expiration issue",
  "body": "## Summary\n- Fixed token expiration logic\n- Updated tests\n\n## Test Plan\n- [x] All tests pass\n- [x] Manual testing complete",
  "branch_name": "fix/jwt-expiration",
  "base_branch": "main",
  "commit_message": "Fix JWT token expiration issue in auth.py"
}
```

**Response:**
```json
{
  "pull_request": {
    "number": 42,
    "url": "https://github.com/username/repo/pull/42",
    "title": "Fix JWT token expiration issue",
    "state": "open",
    "created_at": "2024-01-01T00:00:00.000000Z"
  },
  "commits": [
    {
      "sha": "abc123def456",
      "message": "Fix JWT token expiration issue in auth.py"
    }
  ],
  "files_changed": [
    {
      "filename": "src/auth.py",
      "additions": 10,
      "deletions": 5,
      "changes": 15
    }
  ]
}
```

---

### 10. Execute Terminal Command

**Endpoint:** `POST /api/code/workspaces/{workspace_id}/execute`

**Purpose:** Run a command in the workspace terminal

**Request Body:**
```json
{
  "command": "npm test",
  "working_directory": "/workspace",
  "timeout": 30000,
  "stream": true
}
```

**Headers:**
```http
Accept: text/event-stream
Content-Type: application/json
```

**Response (Streaming):**
```
data: {"type":"stdout","content":"Running tests...","timestamp":"2024-01-01T00:00:00.000000Z"}

data: {"type":"stdout","content":"Test 1: PASS","timestamp":"2024-01-01T00:00:01.000000Z"}

data: {"type":"stdout","content":"Test 2: PASS","timestamp":"2024-01-01T00:00:02.000000Z"}

data: {"type":"exit","code":0,"timestamp":"2024-01-01T00:00:05.000000Z"}
```

---

### 11. List GitHub Issues

**Endpoint:** `GET /api/code/workspaces/{workspace_id}/issues`

**Purpose:** Fetch issues from connected repository

**Query Parameters:**
- `state` (string): `open`, `closed`, or `all`
- `labels` (string): Comma-separated labels
- `limit` (integer): Max results (default: 30)

**Response:**
```json
{
  "issues": [
    {
      "number": 123,
      "title": "Add user authentication",
      "body": "We need to implement user authentication...",
      "state": "open",
      "labels": ["enhancement", "priority-high"],
      "created_at": "2024-01-01T00:00:00.000000Z",
      "updated_at": "2024-01-01T00:00:00.000000Z",
      "author": "username",
      "url": "https://github.com/username/repo/issues/123"
    }
  ],
  "total_count": 45,
  "page": 1
}
```

---

### 12. Close Code Workspace

**Endpoint:** `DELETE /api/organizations/{organization_id}/code/workspaces/{workspace_id}`

**Purpose:** Disconnect and cleanup workspace session

**Response:**
- `204 No Content`: Success

**Note:** This does not delete the repository, only disconnects the Claude Code session.

---

## Pattern Analysis: Projects vs Code

### Shared Patterns

Both Projects and Code endpoints would share:

1. **Organization Scoping:**
```
/api/organizations/{organization_id}/projects/...
/api/organizations/{organization_id}/code/...
```

2. **UUID-based Resources:**
- Client-generated UUIDs for new resources
- Server returns same UUID for confirmation

3. **Standard Headers:**
- Same authentication and browser headers
- Same CORS and security headers

4. **Streaming Responses:**
- SSE format for real-time updates
- Same `data: {...}` JSON structure

### Unique Patterns

**Projects:**
- Focus on knowledge management and context
- Document upload and token counting
- Custom instructions per project
- RAG (Retrieval-Augmented Generation) backend

**Code:**
- Focus on workspace and repository integration
- OAuth flows for external services
- Tool execution and streaming
- Agentic, multi-step task completion
- Real-time terminal access

---

## Implementation Recommendations

### For Projects Support

```python
class Client:
    def create_project(self, name, description="", custom_instructions=""):
        url = f"https://claude.ai/api/organizations/{self.organization_id}/projects"
        project_uuid = self.generate_uuid()

        payload = json.dumps({
            "uuid": project_uuid,
            "name": name,
            "description": description,
            "custom_instructions": custom_instructions
        })

        response = requests.post(url, headers=self.get_headers(), data=payload)
        return response.json()

    def upload_project_document(self, project_id, file_path):
        url = f"https://claude.ai/api/organizations/{self.organization_id}/projects/{project_id}/docs"

        files = {
            'file': (os.path.basename(file_path), open(file_path, 'rb')),
            'orgUuid': (None, self.organization_id),
            'projectUuid': (None, project_id)
        }

        response = requests.post(url, headers=self.get_headers(), files=files)
        return response.json()

    def send_project_message(self, project_id, conversation_id, prompt):
        url = "https://claude.ai/api/projects/append_message"

        payload = json.dumps({
            "completion": {"prompt": prompt, "model": "claude-2"},
            "organization_uuid": self.organization_id,
            "project_uuid": project_id,
            "conversation_uuid": conversation_id,
            "text": prompt,
            "use_knowledge_base": True,
            "attachments": []
        })

        response = requests.post(url, headers=self.get_headers(), data=payload)
        return self.parse_streaming_response(response)
```

### For Code Support

```python
class CodeClient:
    def create_workspace(self, name, source_type="github"):
        url = f"https://claude.ai/api/organizations/{self.organization_id}/code/workspaces"
        workspace_uuid = self.generate_uuid()

        payload = json.dumps({
            "uuid": workspace_uuid,
            "name": name,
            "source_type": source_type,
            "workspace_config": {
                "model": "claude-sonnet-4.5",
                "tools_enabled": ["bash", "edit", "read", "grep", "glob"],
                "max_iterations": 100
            }
        })

        response = requests.post(url, headers=self.get_headers(), data=payload)
        return response.json()

    def execute_task(self, session_id, task, stream=True):
        url = f"https://claude.ai/api/code/sessions/{session_id}/tasks"

        payload = json.dumps({
            "task": task,
            "session_uuid": session_id,
            "stream": stream,
            "allow_tools": ["bash", "read", "edit", "glob", "grep", "write"]
        })

        headers = self.get_headers()
        headers['Accept'] = 'text/event-stream'

        response = requests.post(url, headers=headers, data=payload, stream=True)

        for line in response.iter_lines():
            if line:
                data = json.loads(line.decode('utf-8')[6:])  # Remove 'data: '
                yield data

    def create_pull_request(self, session_id, title, body, branch_name):
        url = f"https://claude.ai/api/code/sessions/{session_id}/pull-request"

        payload = json.dumps({
            "title": title,
            "body": body,
            "branch_name": branch_name,
            "base_branch": "main"
        })

        response = requests.post(url, headers=self.get_headers(), data=payload)
        return response.json()
```

---

## Security Considerations

### Current Implementation

1. **Cookie Exposure:** Cookies are passed in plaintext
2. **No Token Refresh:** Sessions expire, requiring manual cookie update
3. **No Rate Limiting:** Could trigger API rate limits
4. **Browser Impersonation:** Uses curl_cffi to avoid detection

### Recommendations

1. **Secure Storage:**
```python
import keyring

# Store cookie securely
keyring.set_password("claude-api", "session", cookie_value)

# Retrieve cookie
cookie = keyring.get_password("claude-api", "session")
```

2. **Rate Limit Handling:**
```python
def with_retry(func):
    def wrapper(*args, **kwargs):
        max_retries = 3
        for attempt in range(max_retries):
            try:
                response = func(*args, **kwargs)
                if response.status_code == 429:
                    time.sleep(2 ** attempt)
                    continue
                return response
            except Exception as e:
                if attempt == max_retries - 1:
                    raise
                time.sleep(2 ** attempt)
        return None
    return wrapper
```

3. **Session Validation:**
```python
def validate_session(self):
    try:
        org_id = self.get_organization_id()
        return org_id is not None
    except:
        return False
```

---

## Future Extensions

### Potential Endpoints

1. **Team Management:**
   - `GET /api/organizations/{org_id}/members`
   - `POST /api/organizations/{org_id}/members/invite`

2. **Usage Analytics:**
   - `GET /api/organizations/{org_id}/usage`
   - `GET /api/organizations/{org_id}/billing`

3. **Model Selection:**
   - `GET /api/models/available`
   - Support for Claude 3.5 Sonnet, Opus, Haiku

4. **Artifacts:**
   - `GET /api/conversations/{conv_id}/artifacts`
   - Support for code, documents, diagrams generated

5. **Shared Conversations:**
   - `POST /api/conversations/{conv_id}/share`
   - `GET /api/shared/{share_id}`

---

## Conclusion

This reference documents the current claude.ai unofficial API structure and proposes extensions for Projects and Code functionality based on:

1. **Analysis of existing patterns** in the repository
2. **Research into Claude's official features** (Projects, Code)
3. **Consistent API design principles** (REST, UUID-based, streaming)

**Key Takeaways:**

- **Authentication:** Cookie-based, requires browser session
- **UUID Management:** Client-generated, server-confirmed
- **Streaming:** SSE format for real-time responses
- **File Handling:** Multipart uploads with server-side conversion
- **Organization Scoping:** All resources under org UUID

**Next Steps for Extension:**

1. Implement Projects endpoints for knowledge base management
2. Implement Code endpoints for GitHub integration
3. Add robust error handling and retry logic
4. Implement secure credential storage
5. Add comprehensive logging and debugging

**References:**
- Current implementation: `claude-api/claude_api.py`
- Usage example: `usecases/console_chat.py`
- Claude Projects: https://support.claude.com/en/articles/9517075-what-are-projects
- Claude Code: https://www.anthropic.com/claude-code
