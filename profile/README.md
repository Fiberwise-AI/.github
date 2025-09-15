# Fiberwise AI Platform

**A comprehensive ecosystem for building, deploying, and managing AI-powered applications with agent activations, dynamic data models, and real-time capabilities.**

![Fiberwise Platform](https://img.shields.io/badge/Platform-Fiberwise-blue?style=for-the-badge&logo=ai)

## 🌟 Overview

Fiberwise is a complete AI platform that enables developers to create sophisticated AI applications with minimal complexity. The ecosystem consists of multiple interconnected projects that work together to provide a seamless development and deployment experience for AI agents, data processing pipelines, and interactive applications.

## 🏗️ Architecture Overview

```mermaid
graph TB
    subgraph "Development Tools"
        CLI[Fiberwise CLI]
        SDK_PY[Python SDK]
        SDK_JS[Node.js SDK]
    end
    
    subgraph "Core Platform"
        CORE[Fiberwise Core Web]
        COMMON[Fiberwise Common]
    end
    
    subgraph "Applications"
        APPS[Fiber Apps]
        CHAT[Chat Apps]
        PIPELINE[Pipeline Apps]
        EMAIL[Email Apps]
    end
    
    CLI --> CORE
    SDK_PY --> CORE
    SDK_JS --> CORE
    CORE --> COMMON
    APPS --> CORE
    CHAT --> CORE
    PIPELINE --> CORE
    EMAIL --> CORE
```

---

## 📦 Core Projects

### 🌐 Fiberwise Core Web
**Production-ready web interface and API for the Fiberwise platform**

The central hub that provides a complete management interface for AI agents, applications, and workflows. Built with FastAPI and modern web components.

**Key Features:**
- **Agent Management** - Visual editor for creating and deploying AI agents
- **Application Hub** - Install and manage Fiberwise applications
- **Pipeline Workflows** - Build complex multi-agent automation
- **Real-time Debugging** - WebSocket-powered execution monitoring
- **Multi-layered Authentication** - Cookie sessions, API keys, OAuth integration
- **Worker System** - Scalable background processing
- **Enterprise Ready** - Docker support, health monitoring, migrations

**Quick Start:**
```bash
cd fiberwise-core-web
pip install -r requirements.txt
uvicorn main:app --port 8000
```

**Access:** `http://localhost:8000`

---

### 🛠️ Fiberwise CLI
**Command-line tool for agent activation and platform management**

Comprehensive CLI that provides dependency injection, account management, and seamless integration with the platform.

**Key Features:**
- **Agent Activation System** - Register, version, and execute agents
- **Dependency Injection** - Automatic service injection (LLM, OAuth, Storage)
- **Instance Routing** - Route commands to local, default, or remote instances
- **Account Management** - Centralized configuration management
- **Multi-Database Support** - SQLite, DuckDB, MySQL, PostgreSQL
- **Web Interface** - Built-in web server for agent monitoring

**Quick Start:**
```bash
cd fiberwise
pip install -e .
fiber initialize  # Creates config, database, default admin user
fiber start       # Launch web interface
```

**Example Usage:**
```bash

# Run agent with dependency injection
fiber activate --input-data '{"query": "test"}' ./my_agent.py

```

---

### 🐍 Fiberwise SDK (Python)
**Comprehensive Python SDK for building AI agents and applications**

The Python SDK provides all the tools needed to build sophisticated AI agents with access to data, LLM providers, OAuth services, and storage.

**Key Features:**
- **Agent Development** - Base classes and utilities for AI agents
- **Data Management** - Dynamic data models and query interfaces
- **LLM Integration** - Multi-provider LLM support (OpenAI, Anthropic, etc.)
- **OAuth Services** - Authentication and credential management
- **Storage Providers** - Local, S3, Azure, Google Cloud storage
- **Real-time Communication** - WebSocket-based real-time updates

**Installation:**
```bash
pip install fiberwise-sdk
```

**Example Agent:**
```python
from fiberwise_sdk import FiberAgent

class MyAgent(FiberAgent):
    def run_agent(self, input_data, fiber=None, llm_service=None, storage=None):
        if llm_service:
            response = llm_service.generate(input_data.get('prompt'))
            return {"ai_response": response}
        return {"error": "LLM service not available"}
```

---

### 🟨 Fiberwise SDK (Node.js)
**JavaScript/Node.js SDK for web applications and serverless functions**

Modern JavaScript SDK with ES6 modules, TypeScript support, and comprehensive platform integration.

**Key Features:**
- **Dynamic Data Management** - CRUD operations for data models
- **Serverless Functions** - Execute platform functions
- **Agent Integration** - Run agents with streaming support
- **Real-time Communication** - WebSocket connections and messaging
- **OAuth Management** - Credential and authentication services
- **App Bridge Integration** - Seamless platform embedding

**Installation:**
```bash
npm install fiberwise@0.1.3
```

**Example Usage:**
```javascript
import FiberWise from 'fiberwise';

const fiber = new FiberWise({
  baseUrl: 'https://api.example.com/api/v1',
  apiKey: 'your-api-key',
  appId: 'your-app-id'
});

// Use dynamic data
const users = await fiber.data.listItems('users');

// Run agents with streaming
const controller = await fiber.agents.activateStreaming(
  'chat-agent',
  { message: 'Hello' },
  {},
  {},
  { onMessage: (chunk) => console.log(chunk) }
);
```

---

### 📚 Fiberwise Common
**Shared Pydantic models and utilities for the Fiberwise ecosystem**

Common utilities, data models, and shared functionality used across all Fiberwise projects.

**Key Features:**
- **Pydantic Models** - Shared data structures and validation
- **Database Utilities** - Common database operations and migrations
- **Service Registry** - Centralized service management
- **Configuration Management** - Shared configuration patterns

**Installation:**
```bash
pip install fiberwise-common
```

---

## 🚀 Fiber Apps - Featured Applications

### 💬 Activation Chat
**AI-powered chat application with multi-agent support**

![Chat Demo](../images/activation_chat_demo.png)

A sophisticated chat application that demonstrates the power of Fiberwise's agent activation system as a backend storage mechanism.

**Features:**
- **Session Management** - Create and manage chat sessions
- **Multi-Agent Support** - Select and interact with different agents
- **Auto-Agent Triggering** - Automatic agent activation for new chats
- **Edit and Retry** - Edit previous messages and retry interactions
- **Message Management** - Delete messages with confirmation
- **Real-time Updates** - WebSocket integration for live updates
- **Markdown Support** - Rich text formatting for responses

**Demo Video:**
```markdown
![Activation Chat Demo](../images/web/activation_chat_demo.mp4)
```

**Technical Highlights:**
- Uses agent activations instead of traditional database tables
- JSONB context field for rich metadata storage
- Edit chain tracking with metadata linking
- Real-time WebSocket updates for activation status

---

### 💬 Multi-Agent Chat
**Advanced chat with multiple AI agents and collaborative workflows**

![Multi Agent Chat](..\images\screenshots\multi_agent_chat_screenshot.png)

An enhanced version of the chat app that showcases complex multi-agent interactions and collaborative AI workflows.

**Features:**
- **Multiple Agent Types** - Chat agents, summarizers, specialists
- **Agent Orchestration** - Chain different agents in conversations
- **Autonomous Operation** - Agents can run without user input
- **Advanced UI** - Agent selector, trigger buttons, status indicators
- **Collaborative Analysis** - Multiple agents analyze the same content

**Demo Video:**
![Multi Agent Chat Demo](../images/web/multi_agent_chat.mp4)

![Multi Agent Chat Demo](../images/web/multi_agent_chat_data.mp4)
**Use Cases:**
- Research assistance with specialized agents
- Content analysis with multiple perspectives
- Complex problem-solving workflows

---

### 💾 Data Save Test App
**Professional data saving functionality testing with real-time updates**
![Data Test App](..\images\screenshots\data_test_app_screenshot.png)
A comprehensive application for testing FiberWise data saving capabilities with modern UI, real-time updates, and comprehensive error handling.

**Features:**
- **Data Model Testing** - Test saving data to custom models with validation
- **LLM Integration** - Optional AI-powered analysis of test messages
- **Real-time Updates** - WebSocket integration for live status updates
- **Provider Management** - Select and configure LLM providers
- **Agent Selection** - Choose between different agents for processing
- **Category Organization** - Organize tests by category with color coding
- **Comprehensive Error Handling** - Detailed error messages and debugging
- **Auto-refresh** - Automatic data reloading with toggle control
- **Professional UI** - Modern, responsive design with notifications

**Demo Video:**
```markdown
![Data Save Test Demo](../images/web/data_save_test_demo.mp4)
```

**Technical Highlights:**
- **Custom Data Models** - Uses `test_analyses` model with structured fields
- **Agent Integration** - Works with DataTestAgent for processing
- **Provider Context** - Passes provider information to agents
- **Real-time Notifications** - Live updates via WebSocket connections
- **Error Recovery** - Graceful handling of connection failures
- **Metadata Tracking** - Comprehensive logging and audit trails

**Use Cases:**
- Data persistence testing and validation
- LLM provider integration testing
- Agent functionality verification
- Real-time update system testing
- Error handling and recovery testing


---

### 📧 Email Agent App
**Full-featured AI-powered email client with multi-provider support**

A comprehensive email management application that integrates Gmail, Outlook, and Yahoo Mail with advanced AI analysis capabilities.

**Features:**
- **Multi-Provider OAuth** - Connect Gmail, Outlook, Yahoo Mail
- **Universal Inbox** - Manage all accounts in one interface
- **AI-Powered Analysis** - Summaries, sentiment, action items
- **Smart Replies** - AI-generated response suggestions
- **Advanced Search** - Intelligent email filtering and search
- **Real-time Notifications** - Instant updates for new mail
- **Custom Templates** - Save and reuse AI prompt templates

**Technical Architecture:**
- OAuth integration for secure email access
- Agent activations for AI email analysis
- Dynamic data models for email storage
- Real-time sync with email providers

**Use Cases:**
- Executive email management
- Customer service automation
- Email analytics and insights

---

### 🔧 Pipeline Test App
**Simple demonstration of multi-step pipeline execution**

![Pipeline Test](..\images\screenshots\pipeline_test_app_screenshot.png)

A straightforward app that demonstrates Fiberwise's pipeline system with a basic two-step workflow.

**Features:**
- **Step-by-Step Processing** - Visual pipeline execution
- **Data Persistence** - Results saved to database
- **Execution History** - Track pipeline runs over time
- **Simple UI** - Easy-to-understand interface

**Demo Video:**
```markdown
![Pipeline Test Demo](../images/web/pipeline_test_app.mp4)
```

**Pipeline Steps:**
1. **Double Number** - Takes input and multiplies by 2
2. **Save Result** - Stores result in database with session tracking

**Learning Value:**
- Understanding pipeline structure
- Data flow between steps
- Result persistence patterns

---

### 📖 Wiki Test App
**Mixed isolation demonstration with public content and user tracking**

![Wiki Test](..\images\screenshots\wiki_test_app_screenshot.png)

A wiki application that demonstrates "mixed isolation" - public content that all users can see and edit, with full user attribution for all changes.

**Features:**
- **Public Content** - All users see the same wiki pages
- **Collaborative Editing** - Anyone can edit any page
- **Edit History** - Full audit trail with user attribution
- **User Tracking** - Every change records who made it
- **Accountability** - Clear ownership of changes
- **Transparency** - Edit history visible to all users

**Demo Video:**
```markdown
![Wiki Test Demo](../images/web/wiki_test_app.mp4)
```

**Mixed Isolation Model:**
- **Wiki Pages**: `user_isolation: disabled` (public/shared)
- **Edit History**: User-tracked for accountability
- **Collaboration**: Transparent multi-user editing

**Use Cases:**
- Team documentation
- Knowledge bases
- Collaborative writing projects

---

---

## 🚀 Getting Started

### 1. Initialize Your Environment
```bash
# Install the CLI
cd fiberwise
pip install -e .

# Initialize Fiberwise (creates database, config, admin user)
fiber initialize

# Start the web interface
fiber start
```

### 2. Explore the Core Web Platform
```bash
# Start the core web platform
cd fiberwise-core-web
pip install -r requirements.txt
uvicorn main:app --port 5757
```

Visit `http://localhost:5757` to access the full platform interface.

### 3. Install and Try Sample Apps
```bash
# Install a sample app
cd fiber-apps/activation-chat
fiber app install

# Or deploy to your instance
fiber app deploy . --to-instance "fiber dev"
```

### 4. Build Your First Agent
```python
# Create my_agent.py
def run_agent(input_data, fiber=None, llm_service=None):
    if llm_service:
        response = llm_service.generate(input_data.get('prompt', 'Hello'))
        return {"response": response}
    return {"error": "No LLM service available"}

# Run it
fiber activate --input-data '{"prompt": "Tell me about AI"}' ./my_agent.py
```

### 5. Configure Providers for Dependency Injection
```bash
# Add your API configuration
fiber account add-config --name "prod" --api-key "your-key" --base-url "https://api.fiberwise.ai" --set-default

# Import providers for automatic injection
fiber account import-providers --default

# Verify setup
fiber account list-providers
```

---

## 🔗 Project Links

| Project | Location | Purpose |
|---------|----------|---------|
| **Fiberwise Core Web** | `./fiberwise-core-web/` | Web platform and API |
| **Fiberwise CLI** | `./fiberwise/` | Command-line tools |
| **Python SDK** | `./fiber-sdk-python/` | Python development kit |
| **Node.js SDK** | `./fiber-sdk-nodejs/` | JavaScript development kit |
| **Fiberwise Common** | `./fiberwise-common/` | Shared utilities |
| **Sample Apps** | `./fiber-apps/` | Example applications |

---

## 📚 Documentation

### Getting Started
- [Platform Installation Guide](./fiberwise-core-web/README.md)
- [CLI Usage Guide](./fiberwise/README.md)
- [SDK Documentation](./fiber-sdk-python/README.md)

### Development
- [Building Agents](./fiberwise/AGENT_DEPENDENCY_INJECTION.md)
- [Creating Apps](./fiber-apps/activation-chat/DEVELOPER.md)
- [API Reference](./fiberwise-core-web/docs/api-reference.md)

### Examples
- [Chat App Tutorial](./fiber-apps/activation-chat/README.md)
- [Pipeline Development](./fiber-apps/pipeline-test-app/README.md)
- [Multi-Agent Workflows](./fiber-apps/activation-chat-multi-agent/README.md)

---

## 🛠️ Development Setup

### Full Development Environment
```bash
# Clone the repository
git clone <your-repo-url>
cd Fiberwise

# Set up CLI and core platform
cd fiberwise
pip install -e .
cd ../fiberwise-core-web
pip install -r requirements.txt

# Set up SDKs
cd ../fiber-sdk-python
pip install -e .
cd ../fiber-sdk-nodejs
npm install

# Initialize and start
fiber initialize
fiber start
```
