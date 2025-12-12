# Design Document

## Overview

The Spec-Driven AI App Builder is a full-stack platform that enables users to build mobile applications through a specification-first workflow. The system consists of a Next.js frontend with shadcn/ui and Framer Motion, a Python FastAPI backend, Supabase for data persistence, and Agno as the AI framework for multi-agent orchestration. The platform generates and maintains three blueprint files (design.md, requirements.md, tasks.md) as the single source of truth, then uses specialized AI agents to generate, test, and deploy React Native/Expo applications in browser-based sandboxes.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Frontend Layer"
        UI[Next.js Dashboard]
        Editor[Monaco Code Editor]
        SpecEditor[Spec File Editor]
        Preview[Preview Panel]
        Chat[AI Chat Interface]
    end
    
    subgraph "Backend Layer"
        API[FastAPI Server]
        Auth[Authentication Service]
        SpecService[Spec Management Service]
        AgentOrch[Agent Orchestrator]
        SandboxMgr[Sandbox Manager]
        DeployService[Deployment Service]
    end
    
    subgraph "AI Layer"
        Agno[Agno Framework]
        DesignAgent[Design Agent]
        BackendAgent[Backend Agent]
        TestAgent[Testing Agent]
        Memory[Project Memory Store]
    end
    
    subgraph "Data Layer"
        Supabase[(Supabase)]
        ObjectStore[Object Storage]
        VectorDB[Vector Database]
    end
    
    subgraph "Execution Layer"
        E2B[E2B Sandbox]
        Expo[Expo CLI]
    end
    
    UI --> API
    Editor --> API
    SpecEditor --> API
    Chat --> API
    
    API --> Auth
    API --> SpecService
    API --> AgentOrch
    API --> SandboxMgr
    API --> DeployService
    
    AgentOrch --> Agno
    Agno --> DesignAgent
    Agno --> BackendAgent
    Agno --> TestAgent
    Agno --> Memory
    
    SpecService --> Supabase
    Auth --> Supabase
    Memory --> VectorDB
    AgentOrch --> ObjectStore
    
    SandboxMgr --> E2B
    E2B --> Expo
    
    Preview -.-> E2B
```

### Technology Stack

**Frontend:**
- Next.js 14+ (App Router)
- shadcn/ui component library
- Framer Motion for animations
- Monaco Editor for code editing
- TanStack Query for state management
- Tailwind CSS for styling

**Backend:**
- Python FastAPI
- Pydantic for data validation
- SQLAlchemy for ORM
- Celery for background tasks
- Redis for caching and task queue

**AI Framework:**
- Agno for multi-agent orchestration
- OpenAI GPT-4 or Anthropic Claude for agent intelligence
- LangChain for prompt management
- Vector database for semantic search

**Data Storage:**
- Supabase (Postgres) for relational data
- Supabase Storage for object storage
- Redis for session and cache
- Vector database (pgvector) for embeddings

**Execution Environment:**
- E2B for browser-based sandboxes
- Docker for containerization
- Expo CLI for React Native builds

**Payment:**
- Polar for subscription management

## Components and Interfaces

### Frontend Components

#### 1. Dashboard Component
```typescript
interface DashboardProps {
  projects: Project[];
  user: User;
}

interface Project {
  id: string;
  name: string;
  description: string;
  createdAt: Date;
  updatedAt: Date;
  status: 'draft' | 'building' | 'ready' | 'deployed';
  tier: 'free' | 'pro' | 'premium';
}
```

#### 2. Spec Editor Component
```typescript
interface SpecEditorProps {
  projectId: string;
  fileType: 'design' | 'requirements' | 'tasks';
  content: string;
  versions: SpecVersion[];
  onSave: (content: string) => Promise<void>;
  onRollback: (versionId: string) => Promise<void>;
}

interface SpecVersion {
  id: string;
  timestamp: Date;
  author: string;
  changesSummary: string;
  content: string;
}
```

#### 3. Code Editor Component
```typescript
interface CodeEditorProps {
  projectId: string;
  files: FileTree;
  activeFile: string;
  onFileChange: (path: string, content: string) => void;
  onSave: () => Promise<void>;
}

interface FileTree {
  [path: string]: {
    type: 'file' | 'directory';
    content?: string;
    children?: FileTree;
  };
}
```

#### 4. Agent Review Component
```typescript
interface AgentReviewProps {
  changes: CodeChange[];
  onApprove: () => Promise<void>;
  onReject: () => Promise<void>;
  onRequestChanges: (feedback: string) => Promise<void>;
}

interface CodeChange {
  file: string;
  type: 'create' | 'modify' | 'delete';
  diff: string;
  agent: 'design' | 'backend' | 'testing';
  reasoning: string;
}
```

#### 5. Preview Component
```typescript
interface PreviewProps {
  projectId: string;
  sandboxUrl: string;
  qrCode: string;
  status: 'loading' | 'ready' | 'error';
}
```

#### 6. AI Chat Component
```typescript
interface AIChatProps {
  projectId: string;
  messages: Message[];
  onSendMessage: (content: string) => Promise<void>;
  context: ProjectContext;
}

interface Message {
  id: string;
  role: 'user' | 'assistant';
  content: string;
  timestamp: Date;
  attachments?: Attachment[];
}

interface ProjectContext {
  specs: SpecFiles;
  memory: ProjectMemory;
  currentCode: FileTree;
}
```

### Backend Services

#### 1. Spec Management Service
```python
class SpecManagementService:
    async def create_spec_files(
        self, 
        project_id: str, 
        user_prompt: str
    ) -> SpecFiles:
        """Generate initial blueprint files from user prompt"""
        pass
    
    async def update_spec_file(
        self,
        project_id: str,
        file_type: SpecFileType,
        content: str,
        user_id: str
    ) -> SpecVersion:
        """Update a spec file and create new version"""
        pass
    
    async def get_version_history(
        self,
        project_id: str,
        file_type: SpecFileType
    ) -> List[SpecVersion]:
        """Retrieve version history for a spec file"""
        pass
    
    async def rollback_version(
        self,
        project_id: str,
        file_type: SpecFileType,
        version_id: str
    ) -> SpecVersion:
        """Rollback to a previous version"""
        pass
    
    async def generate_diff(
        self,
        version_a: str,
        version_b: str
    ) -> DiffResult:
        """Generate diff between two versions"""
        pass
```

#### 2. Agent Orchestration Service
```python
class AgentOrchestrationService:
    def __init__(self, agno_client: AgnoClient):
        self.agno = agno_client
        self.design_agent = DesignAgent()
        self.backend_agent = BackendAgent()
        self.testing_agent = TestingAgent()
    
    async def route_task(
        self,
        task: Task,
        context: ProjectContext
    ) -> AgentResponse:
        """Route task to appropriate agent"""
        pass
    
    async def coordinate_agents(
        self,
        tasks: List[Task],
        context: ProjectContext
    ) -> List[AgentResponse]:
        """Coordinate multiple agents working on related tasks"""
        pass
    
    async def resolve_conflicts(
        self,
        responses: List[AgentResponse]
    ) -> ConflictResolution:
        """Detect and resolve conflicts between agent outputs"""
        pass
```

#### 3. Sandbox Management Service
```python
class SandboxManagementService:
    async def create_sandbox(
        self,
        project_id: str,
        template: str = "expo-blank"
    ) -> Sandbox:
        """Initialize E2B sandbox with Expo project"""
        pass
    
    async def apply_code_changes(
        self,
        sandbox_id: str,
        changes: List[CodeChange]
    ) -> BuildResult:
        """Apply code changes and trigger rebuild"""
        pass
    
    async def get_preview_url(
        self,
        sandbox_id: str
    ) -> PreviewInfo:
        """Get preview URL and QR code"""
        pass
    
    async def cache_sandbox_state(
        self,
        sandbox_id: str
    ) -> CacheResult:
        """Cache sandbox state for restoration"""
        pass
    
    async def restore_sandbox(
        self,
        project_id: str,
        cache_id: str
    ) -> Sandbox:
        """Restore sandbox from cached state"""
        pass
```

#### 4. Project Memory Service
```python
class ProjectMemoryService:
    async def store_conversation(
        self,
        project_id: str,
        message: Message
    ) -> None:
        """Store conversation message"""
        pass
    
    async def store_decision(
        self,
        project_id: str,
        decision: CodingDecision
    ) -> None:
        """Record coding decision with rationale"""
        pass
    
    async def store_pattern(
        self,
        project_id: str,
        pattern: CodePattern
    ) -> None:
        """Store learned code pattern"""
        pass
    
    async def retrieve_context(
        self,
        project_id: str,
        query: str,
        limit: int = 10
    ) -> List[MemoryItem]:
        """Retrieve relevant context using semantic search"""
        pass
    
    async def get_full_memory(
        self,
        project_id: str
    ) -> ProjectMemory:
        """Load complete project memory"""
        pass
```

#### 5. Deployment Service
```python
class DeploymentService:
    async def build_for_platform(
        self,
        project_id: str,
        platform: Literal["ios", "android", "both"]
    ) -> BuildJob:
        """Trigger platform-specific build"""
        pass
    
    async def get_build_status(
        self,
        build_id: str
    ) -> BuildStatus:
        """Check build job status"""
        pass
    
    async def generate_store_assets(
        self,
        project_id: str
    ) -> StoreAssets:
        """Generate app store screenshots and metadata"""
        pass
    
    async def get_deployment_guide(
        self,
        platform: Literal["ios", "android"]
    ) -> DeploymentGuide:
        """Provide step-by-step deployment guidance"""
        pass
```

### AI Agent Interfaces

#### Design Agent
```python
class DesignAgent:
    async def generate_ui_components(
        self,
        spec: DesignSpec,
        context: ProjectContext
    ) -> List[ComponentCode]:
        """Generate React Native UI components"""
        pass
    
    async def create_style_system(
        self,
        design_tokens: DesignTokens
    ) -> StyleSystem:
        """Create consistent style system"""
        pass
    
    async def suggest_layout(
        self,
        screen_spec: ScreenSpec
    ) -> LayoutSuggestion:
        """Suggest responsive layout structure"""
        pass
    
    async def ensure_consistency(
        self,
        existing_code: FileTree,
        new_components: List[ComponentCode]
    ) -> ConsistencyReport:
        """Check and ensure UI consistency"""
        pass
```

#### Backend Agent
```python
class BackendAgent:
    async def generate_api_endpoints(
        self,
        api_spec: APISpec,
        context: ProjectContext
    ) -> List[EndpointCode]:
        """Generate API endpoint implementations"""
        pass
    
    async def create_database_schema(
        self,
        data_models: List[DataModel]
    ) -> SchemaCode:
        """Generate database schema and migrations"""
        pass
    
    async def implement_auth_flow(
        self,
        auth_spec: AuthSpec
    ) -> AuthCode:
        """Implement authentication and authorization"""
        pass
    
    async def generate_cloud_functions(
        self,
        function_specs: List[FunctionSpec]
    ) -> List[FunctionCode]:
        """Generate serverless cloud functions"""
        pass
```

#### Testing Agent
```python
class TestingAgent:
    async def generate_unit_tests(
        self,
        code: str,
        spec: TestSpec
    ) -> List[TestCode]:
        """Generate unit tests for code"""
        pass
    
    async def generate_integration_tests(
        self,
        api_endpoints: List[EndpointCode],
        spec: TestSpec
    ) -> List[TestCode]:
        """Generate integration tests"""
        pass
    
    async def create_user_flow_tests(
        self,
        user_stories: List[UserStory]
    ) -> List[E2ETest]:
        """Generate end-to-end user flow tests"""
        pass
    
    async def analyze_coverage(
        self,
        project_code: FileTree,
        test_results: TestResults
    ) -> CoverageReport:
        """Analyze test coverage"""
        pass
```

## Data Models

### Core Data Models

```python
from datetime import datetime
from enum import Enum
from typing import Optional, List, Dict
from pydantic import BaseModel

class UserTier(str, Enum):
    FREE = "free"
    PRO = "pro"
    PREMIUM = "premium"

class User(BaseModel):
    id: str
    email: str
    name: str
    tier: UserTier
    credits_remaining: int
    created_at: datetime
    updated_at: datetime

class ProjectStatus(str, Enum):
    DRAFT = "draft"
    BUILDING = "building"
    READY = "ready"
    DEPLOYED = "deployed"
    ERROR = "error"

class Project(BaseModel):
    id: str
    user_id: str
    name: str
    description: str
    status: ProjectStatus
    tier: UserTier
    sandbox_id: Optional[str]
    created_at: datetime
    updated_at: datetime

class SpecFileType(str, Enum):
    DESIGN = "design"
    REQUIREMENTS = "requirements"
    TASKS = "tasks"

class SpecFile(BaseModel):
    id: str
    project_id: str
    file_type: SpecFileType
    content: str
    version: int
    created_at: datetime
    created_by: str

class SpecVersion(BaseModel):
    id: str
    spec_file_id: str
    version: int
    content: str
    changes_summary: str
    created_at: datetime
    created_by: str

class AgentType(str, Enum):
    DESIGN = "design"
    BACKEND = "backend"
    TESTING = "testing"

class TaskStatus(str, Enum):
    PENDING = "pending"
    IN_PROGRESS = "in_progress"
    COMPLETED = "completed"
    FAILED = "failed"

class Task(BaseModel):
    id: str
    project_id: str
    agent_type: AgentType
    description: str
    status: TaskStatus
    input_context: Dict
    output: Optional[Dict]
    created_at: datetime
    completed_at: Optional[datetime]

class CodeChangeType(str, Enum):
    CREATE = "create"
    MODIFY = "modify"
    DELETE = "delete"

class CodeChange(BaseModel):
    id: str
    task_id: str
    file_path: str
    change_type: CodeChangeType
    diff: str
    agent_type: AgentType
    reasoning: str
    approved: Optional[bool]
    created_at: datetime

class Sandbox(BaseModel):
    id: str
    project_id: str
    e2b_sandbox_id: str
    status: str
    preview_url: Optional[str]
    qr_code: Optional[str]
    cache_id: Optional[str]
    created_at: datetime
    last_active: datetime

class MemoryItemType(str, Enum):
    CONVERSATION = "conversation"
    DECISION = "decision"
    PATTERN = "pattern"
    PREFERENCE = "preference"

class MemoryItem(BaseModel):
    id: str
    project_id: str
    item_type: MemoryItemType
    content: str
    embedding: Optional[List[float]]
    metadata: Dict
    created_at: datetime

class MarketplaceComponent(BaseModel):
    id: str
    name: str
    description: str
    category: str
    tags: List[str]
    preview_url: Optional[str]
    spec_template: Dict
    code_template: Dict
    dependencies: List[str]
    downloads: int
    rating: float
    created_at: datetime

class BuildJob(BaseModel):
    id: str
    project_id: str
    platform: str
    status: str
    build_url: Optional[str]
    error_message: Optional[str]
    created_at: datetime
    completed_at: Optional[datetime]
```

### Database Schema

```sql
-- Users table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    tier VARCHAR(20) NOT NULL DEFAULT 'free',
    credits_remaining INTEGER NOT NULL DEFAULT 100,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Projects table
CREATE TABLE projects (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    status VARCHAR(20) NOT NULL DEFAULT 'draft',
    tier VARCHAR(20) NOT NULL,
    sandbox_id VARCHAR(255),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Spec files table
CREATE TABLE spec_files (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
    file_type VARCHAR(20) NOT NULL,
    content TEXT NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    created_at TIMESTAMP DEFAULT NOW(),
    created_by UUID REFERENCES users(id),
    UNIQUE(project_id, file_type, version)
);

-- Spec versions table (for history)
CREATE TABLE spec_versions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    spec_file_id UUID REFERENCES spec_files(id) ON DELETE CASCADE,
    version INTEGER NOT NULL,
    content TEXT NOT NULL,
    changes_summary TEXT,
    created_at TIMESTAMP DEFAULT NOW(),
    created_by UUID REFERENCES users(id)
);

-- Tasks table
CREATE TABLE tasks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
    agent_type VARCHAR(20) NOT NULL,
    description TEXT NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'pending',
    input_context JSONB,
    output JSONB,
    created_at TIMESTAMP DEFAULT NOW(),
    completed_at TIMESTAMP
);

-- Code changes table
CREATE TABLE code_changes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    task_id UUID REFERENCES tasks(id) ON DELETE CASCADE,
    file_path VARCHAR(500) NOT NULL,
    change_type VARCHAR(20) NOT NULL,
    diff TEXT NOT NULL,
    agent_type VARCHAR(20) NOT NULL,
    reasoning TEXT,
    approved BOOLEAN,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Sandboxes table
CREATE TABLE sandboxes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
    e2b_sandbox_id VARCHAR(255) NOT NULL,
    status VARCHAR(50) NOT NULL,
    preview_url VARCHAR(500),
    qr_code TEXT,
    cache_id VARCHAR(255),
    created_at TIMESTAMP DEFAULT NOW(),
    last_active TIMESTAMP DEFAULT NOW()
);

-- Memory items table (with pgvector for embeddings)
CREATE TABLE memory_items (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
    item_type VARCHAR(20) NOT NULL,
    content TEXT NOT NULL,
    embedding vector(1536),
    metadata JSONB,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Create index for vector similarity search
CREATE INDEX ON memory_items USING ivfflat (embedding vector_cosine_ops);

-- Marketplace components table
CREATE TABLE marketplace_components (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    description TEXT,
    category VARCHAR(100) NOT NULL,
    tags TEXT[],
    preview_url VARCHAR(500),
    spec_template JSONB NOT NULL,
    code_template JSONB NOT NULL,
    dependencies TEXT[],
    downloads INTEGER DEFAULT 0,
    rating DECIMAL(3,2) DEFAULT 0.0,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Build jobs table
CREATE TABLE build_jobs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
    platform VARCHAR(20) NOT NULL,
    status VARCHAR(50) NOT NULL,
    build_url VARCHAR(500),
    error_message TEXT,
    created_at TIMESTAMP DEFAULT NOW(),
    completed_at TIMESTAMP
);
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property Reflection

After analyzing all acceptance criteria, several properties can be consolidated to eliminate redundancy:

- Properties about file generation (1.1, 1.2, 1.3) are specific examples that validate the initial setup
- Properties about version control (2.1-2.4) form a cohesive versioning system
- Properties about memory storage (3.1-3.4) can be unified into a general memory persistence property
- Properties about agent behavior (4.1-4.3) validate agent outputs
- Properties about review workflow (5.1-5.5) form a complete approval cycle
- Properties about sandbox operations (6.1-6.5) validate execution environment
- Properties about AI interactions (7.1-7.5) validate the chat interface
- Properties about preview and deployment (8.1-8.5) validate the delivery pipeline
- Properties about marketplace (9.2-9.5) validate component integration
- Properties about tier management (10.1-10.5) validate subscription logic
- Properties about security (11.1-11.5) validate data protection
- Properties about intelligent rebuild (12.1-12.5) validate change propagation

### Core Properties

**Property 1: Blueprint file versioning consistency**
*For any* blueprint file modification, saving the changes should create a new version entry with incremented version number, and the version history should contain all previous versions in chronological order.
**Validates: Requirements 2.1, 2.2**

**Property 2: Version rollback round-trip**
*For any* blueprint file with multiple versions, rolling back to a previous version and then checking the current content should return exactly the content from that previous version.
**Validates: Requirements 2.4**

**Property 3: Memory persistence round-trip**
*For any* user preference or coding decision stored in project memory, closing the session and reopening the project should retrieve the exact same preference or decision.
**Validates: Requirements 3.3, 3.5**

**Property 4: Memory completeness**
*For any* project with stored conversations, decisions, patterns, and preferences, loading the full project memory should return all items of all types without omission.
**Validates: Requirements 3.1, 3.2, 3.4, 3.5**

**Property 5: Agent task routing correctness**
*For any* task with a specific type (UI/UX, backend, testing), the Agent Coordinator should route it to the corresponding agent (Design Agent, Backend Agent, Testing Agent respectively).
**Validates: Requirements 4.4**

**Property 6: Code review gate enforcement**
*For any* agent-generated code change, the change should enter a "pending review" state and should not be applied to the project codebase until explicitly approved by the user.
**Validates: Requirements 5.1, 5.3**

**Property 7: Rejection preserves state invariant**
*For any* project state and any proposed code change, rejecting the change should result in the project state remaining identical to the state before the change was proposed.
**Validates: Requirements 5.4**

**Property 8: Sandbox initialization completeness**
*For any* newly created project, initializing a sandbox should result in an E2B environment containing a valid Expo project with React Native configured and a successful initial build.
**Validates: Requirements 6.1**

**Property 9: Sandbox state round-trip**
*For any* sandbox that is cached due to timeout, restoring the sandbox from cache should recreate the exact file structure, dependencies, and running state that existed at cache time.
**Validates: Requirements 6.5**

**Property 10: Blueprint update triggers code regeneration**
*For any* modification to blueprint files (design.md, requirements.md, or tasks.md), the Platform should analyze the changes, identify affected code components, and generate updated code only for those components.
**Validates: Requirements 12.1, 12.2**

**Property 11: Regeneration preserves customizations**
*For any* code regeneration triggered by blueprint changes, all user-made customizations in non-affected code sections should remain unchanged after regeneration completes.
**Validates: Requirements 12.3**

**Property 12: Marketplace component integration completeness**
*For any* marketplace component selected for integration, the Platform should update all three blueprint files to include the component specifications, and the regenerated application should contain the component's code and dependencies.
**Validates: Requirements 9.4, 9.5**

**Property 13: Search result relevance**
*For any* marketplace search query with keywords, categories, or tags, all returned results should match at least one of the search criteria.
**Validates: Requirements 9.2**

**Property 14: Tier limit enforcement**
*For any* user action that would exceed their current tier limits (project count, credits), the Platform should prevent the action, notify the user, and provide upgrade options.
**Validates: Requirements 10.5**

**Property 15: Tier upgrade unlocks features**
*For any* user upgrading from Free to Pro or Pro to Premium, the Platform should immediately update their limits and unlock the corresponding features (unlimited projects for Pro, all features for Premium).
**Validates: Requirements 10.2, 10.3**

**Property 16: Access control enforcement**
*For any* project access attempt, the Platform should verify that the requesting user is authenticated and authorized to access that specific project before returning any project data.
**Validates: Requirements 11.4**

**Property 17: Data encryption at rest**
*For any* application bundle or sensitive data stored in object storage, the data should be encrypted using industry-standard encryption before being written to storage.
**Validates: Requirements 11.2**

**Property 18: Conflict detection before auto-apply**
*For any* set of agent outputs that modify the same file or component, the Agent Coordinator should detect the conflict and require user resolution before applying any of the conflicting changes.
**Validates: Requirements 4.5**

**Property 19: Chat feature request updates blueprints**
*For any* user feature request submitted via chat, the Platform should update at least one blueprint file (design.md, requirements.md, or tasks.md) to reflect the requested feature before generating code.
**Validates: Requirements 7.1**

**Property 20: Preview URL generation**
*For any* running sandbox with a built application, requesting a preview should generate both a valid Expo Web URL and a QR code that encodes the same URL.
**Validates: Requirements 6.4, 8.1**

## Error Handling

### Error Categories

**1. User Input Errors**
- Invalid project names or descriptions
- Malformed blueprint file content
- Invalid search queries
- Unauthorized access attempts

**Handling Strategy:**
- Validate all user inputs at the API boundary
- Return clear, actionable error messages
- Suggest corrections when possible
- Log validation failures for monitoring

**2. Agent Execution Errors**
- Agent fails to generate valid code
- Agent produces conflicting outputs
- Agent exceeds token limits
- Agent timeout

**Handling Strategy:**
- Implement retry logic with exponential backoff
- Fall back to simpler prompts if complex ones fail
- Request user intervention for unresolvable conflicts
- Cache partial results to avoid complete failure

**3. Sandbox Errors**
- E2B sandbox creation failure
- Build failures in Expo
- Sandbox timeout
- Network connectivity issues

**Handling Strategy:**
- Retry sandbox creation up to 3 times
- Parse build errors and provide actionable feedback
- Implement graceful degradation (cache state before timeout)
- Provide manual intervention options

**4. Data Persistence Errors**
- Database connection failures
- Transaction rollback
- Storage quota exceeded
- Concurrent modification conflicts

**Handling Strategy:**
- Use database transactions for atomic operations
- Implement optimistic locking for concurrent edits
- Provide clear quota warnings before limits
- Retry failed operations with exponential backoff

**5. External Service Errors**
- Polar payment processing failures
- E2B service unavailability
- AI model API failures
- Object storage failures

**Handling Strategy:**
- Implement circuit breaker pattern
- Provide fallback options when possible
- Queue operations for retry when services recover
- Notify users of service degradation

### Error Response Format

```python
class ErrorResponse(BaseModel):
    error_code: str
    message: str
    details: Optional[Dict]
    suggested_action: Optional[str]
    retry_after: Optional[int]  # seconds
    support_reference: str  # for user support tickets
```

### Logging and Monitoring

- Log all errors with full context (user_id, project_id, operation)
- Track error rates by category and service
- Alert on error rate spikes
- Maintain error dashboards for operations team

## Testing Strategy

### Unit Testing

**Framework:** pytest for Python backend, Jest for Next.js frontend

**Coverage Requirements:**
- Minimum 80% code coverage for core services
- 100% coverage for critical paths (auth, payment, data persistence)

**Key Areas:**
- Spec file parsing and validation
- Version control operations
- Agent task routing logic
- Access control and authorization
- Data model validation
- API endpoint request/response handling

**Example Unit Tests:**
```python
def test_spec_version_increment():
    """Test that saving a spec file increments version number"""
    spec_service = SpecManagementService()
    project_id = "test-project"
    
    # Create initial version
    v1 = await spec_service.create_spec_file(project_id, "design", "content v1")
    assert v1.version == 1
    
    # Update should increment
    v2 = await spec_service.update_spec_file(project_id, "design", "content v2")
    assert v2.version == 2

def test_agent_routing():
    """Test that tasks are routed to correct agents"""
    coordinator = AgentOrchestrationService()
    
    ui_task = Task(agent_type=AgentType.DESIGN, description="Create login screen")
    result = await coordinator.route_task(ui_task, context)
    assert isinstance(result.agent, DesignAgent)
    
    api_task = Task(agent_type=AgentType.BACKEND, description="Create auth API")
    result = await coordinator.route_task(api_task, context)
    assert isinstance(result.agent, BackendAgent)
```

### Property-Based Testing

**Framework:** Hypothesis for Python

**Configuration:** Minimum 100 iterations per property test

**Property Test Implementation:**

Each property-based test MUST include a comment tag referencing the design document property:

```python
from hypothesis import given, strategies as st

# Feature: spec-driven-app-builder, Property 1: Blueprint file versioning consistency
@given(
    file_type=st.sampled_from(["design", "requirements", "tasks"]),
    modifications=st.lists(st.text(min_size=1), min_size=2, max_size=10)
)
@settings(max_examples=100)
async def test_version_consistency(file_type, modifications):
    """
    Property: For any blueprint file modification, saving should create
    a new version with incremented number and maintain chronological history.
    """
    spec_service = SpecManagementService()
    project_id = create_test_project()
    
    versions = []
    for i, content in enumerate(modifications):
        version = await spec_service.update_spec_file(
            project_id, file_type, content, user_id="test"
        )
        versions.append(version)
        assert version.version == i + 1
    
    # Verify history is complete and chronological
    history = await spec_service.get_version_history(project_id, file_type)
    assert len(history) == len(modifications)
    assert all(history[i].version < history[i+1].version 
               for i in range(len(history)-1))

# Feature: spec-driven-app-builder, Property 2: Version rollback round-trip
@given(
    modifications=st.lists(st.text(min_size=1), min_size=3, max_size=10),
    rollback_index=st.integers(min_value=0)
)
@settings(max_examples=100)
async def test_rollback_roundtrip(modifications, rollback_index):
    """
    Property: Rolling back to any previous version should restore
    exactly that version's content.
    """
    rollback_index = rollback_index % len(modifications)
    
    spec_service = SpecManagementService()
    project_id = create_test_project()
    
    # Create versions
    versions = []
    for content in modifications:
        v = await spec_service.update_spec_file(
            project_id, "design", content, "test"
        )
        versions.append(v)
    
    # Rollback to specific version
    target_version = versions[rollback_index]
    await spec_service.rollback_version(
        project_id, "design", target_version.id
    )
    
    # Verify content matches
    current = await spec_service.get_current_spec(project_id, "design")
    assert current.content == target_version.content

# Feature: spec-driven-app-builder, Property 3: Memory persistence round-trip
@given(
    preferences=st.dictionaries(
        keys=st.text(min_size=1, max_size=50),
        values=st.text(min_size=1, max_size=200),
        min_size=1,
        max_size=20
    )
)
@settings(max_examples=100)
async def test_memory_persistence_roundtrip(preferences):
    """
    Property: Any stored preference should be retrievable after
    session close and reopen.
    """
    memory_service = ProjectMemoryService()
    project_id = create_test_project()
    
    # Store preferences
    for key, value in preferences.items():
        await memory_service.store_preference(
            project_id,
            key,
            value
        )
    
    # Simulate session close/reopen by clearing cache
    clear_session_cache()
    
    # Retrieve and verify
    loaded_memory = await memory_service.get_full_memory(project_id)
    loaded_prefs = {
        item.metadata['key']: item.content 
        for item in loaded_memory.items 
        if item.item_type == MemoryItemType.PREFERENCE
    }
    
    assert loaded_prefs == preferences

# Feature: spec-driven-app-builder, Property 6: Code review gate enforcement
@given(
    code_changes=st.lists(
        st.builds(
            CodeChange,
            file_path=st.text(min_size=1),
            change_type=st.sampled_from(["create", "modify", "delete"]),
            diff=st.text(min_size=1)
        ),
        min_size=1,
        max_size=10
    )
)
@settings(max_examples=100)
async def test_review_gate_enforcement(code_changes):
    """
    Property: All agent-generated code changes must enter pending review
    state and not be applied until explicitly approved.
    """
    project_service = ProjectService()
    project_id = create_test_project()
    
    # Submit code changes
    for change in code_changes:
        await project_service.submit_code_change(project_id, change)
    
    # Verify all changes are in pending state
    pending = await project_service.get_pending_changes(project_id)
    assert len(pending) == len(code_changes)
    assert all(c.approved is None for c in pending)
    
    # Verify code is not applied to project
    project_files = await project_service.get_project_files(project_id)
    for change in code_changes:
        if change.change_type == "create":
            assert change.file_path not in project_files

# Feature: spec-driven-app-builder, Property 7: Rejection preserves state invariant
@given(
    initial_files=st.dictionaries(
        keys=st.text(min_size=1, max_size=100),
        values=st.text(min_size=1, max_size=1000),
        min_size=1,
        max_size=20
    ),
    proposed_changes=st.lists(
        st.builds(CodeChange, file_path=st.text(min_size=1)),
        min_size=1,
        max_size=10
    )
)
@settings(max_examples=100)
async def test_rejection_preserves_state(initial_files, proposed_changes):
    """
    Property: Rejecting any proposed change should leave project
    state completely unchanged.
    """
    project_service = ProjectService()
    project_id = create_test_project()
    
    # Set up initial state
    for path, content in initial_files.items():
        await project_service.create_file(project_id, path, content)
    
    # Capture initial state
    initial_state = await project_service.get_project_state(project_id)
    
    # Submit and reject changes
    for change in proposed_changes:
        change_id = await project_service.submit_code_change(project_id, change)
        await project_service.reject_change(project_id, change_id)
    
    # Verify state unchanged
    final_state = await project_service.get_project_state(project_id)
    assert final_state == initial_state
```

### Integration Testing

**Framework:** pytest with async support, Playwright for E2E

**Key Integration Tests:**
- Complete spec-to-code workflow
- Multi-agent coordination
- Sandbox creation and code deployment
- Payment processing with Polar
- Marketplace component integration
- User authentication and authorization flow

**Example Integration Test:**
```python
async def test_complete_project_workflow():
    """Test full workflow from project creation to preview"""
    # Create user and project
    user = await create_test_user(tier="pro")
    project = await create_project(user.id, "Test App")
    
    # Generate blueprint files
    specs = await generate_specs(project.id, "A todo list app")
    assert specs.design is not None
    assert specs.requirements is not None
    assert specs.tasks is not None
    
    # Initialize sandbox
    sandbox = await create_sandbox(project.id)
    assert sandbox.status == "ready"
    
    # Generate code via agents
    tasks = parse_tasks(specs.tasks)
    for task in tasks:
        response = await execute_agent_task(task, project.id)
        await approve_changes(project.id, response.changes)
    
    # Verify preview available
    preview = await get_preview(sandbox.id)
    assert preview.url is not None
    assert preview.qr_code is not None
```

### Performance Testing

**Tools:** Locust for load testing, pytest-benchmark for benchmarks

**Key Metrics:**
- API response times (p50, p95, p99)
- Agent code generation time
- Sandbox initialization time
- Database query performance
- Concurrent user capacity

**Performance Targets:**
- API endpoints: < 200ms p95
- Spec file generation: < 5 seconds
- Agent code generation: < 30 seconds
- Sandbox initialization: < 60 seconds
- Support 1000 concurrent users

### Security Testing

**Tools:** OWASP ZAP, Bandit for Python, npm audit for Node.js

**Key Areas:**
- SQL injection prevention
- XSS prevention
- CSRF protection
- Authentication bypass attempts
- Authorization boundary testing
- Dependency vulnerability scanning
- Secrets management validation

## Deployment Architecture

### Infrastructure

**Cloud Provider:** AWS or Google Cloud Platform

**Services:**
- **Compute:** ECS/Fargate for containerized services
- **Database:** Supabase (managed Postgres with pgvector)
- **Storage:** S3/GCS for object storage
- **Cache:** Redis (ElastiCache/Cloud Memorystore)
- **Queue:** SQS/Cloud Tasks for background jobs
- **CDN:** CloudFront/Cloud CDN for static assets
- **Monitoring:** DataDog or New Relic

### Deployment Pipeline

```mermaid
graph LR
    A[Git Push] --> B[CI Build]
    B --> C[Run Tests]
    C --> D{Tests Pass?}
    D -->|No| E[Notify Team]
    D -->|Yes| F[Build Docker Images]
    F --> G[Push to Registry]
    G --> H[Deploy to Staging]
    H --> I[Run E2E Tests]
    I --> J{Tests Pass?}
    J -->|No| E
    J -->|Yes| K[Deploy to Production]
    K --> L[Health Checks]
    L --> M{Healthy?}
    M -->|No| N[Rollback]
    M -->|Yes| O[Complete]
```

### Scaling Strategy

**Horizontal Scaling:**
- API servers: Auto-scale based on CPU/memory
- Agent workers: Scale based on queue depth
- Sandbox managers: Scale based on active sandboxes

**Vertical Scaling:**
- Database: Scale up for increased query load
- Redis: Scale up for larger cache requirements

**Cost Optimization:**
- Use spot instances for non-critical workloads
- Implement sandbox timeout and cleanup
- Cache frequently accessed data
- Optimize database queries and indexes

## Security Considerations

### Authentication & Authorization

- JWT-based authentication with refresh tokens
- Role-based access control (RBAC)
- Project-level permissions
- API key management for external integrations

### Data Protection

- Encryption at rest for all sensitive data
- TLS 1.3 for all data in transit
- Secrets management via AWS Secrets Manager/GCP Secret Manager
- Regular security audits and penetration testing

### Compliance

- GDPR compliance for EU users
- SOC 2 Type II certification (future)
- Regular data backup and disaster recovery testing
- Data retention and deletion policies

## Future Enhancements

### Phase 2 Features (Post-MVP)

1. **Performance Agent**
   - Load analysis
   - Render optimization
   - Asset handling
   - Bundle size optimization

2. **Security Agent**
   - Vulnerability scanning
   - Dependency risk checks
   - Security best practices enforcement

3. **Collaboration Features**
   - Team workspaces
   - Real-time collaborative editing
   - Code review workflows
   - Comments and discussions

4. **Advanced Marketplace**
   - Community-contributed components
   - Component ratings and reviews
   - Version management for components
   - Private component libraries

5. **Analytics Dashboard**
   - Project metrics
   - Agent performance analytics
   - Cost tracking
   - Usage insights

6. **Multi-Platform Support**
   - Web app generation (React)
   - Desktop app generation (Electron)
   - Backend service generation (Node.js, Python)

### Technical Debt Management

- Regular dependency updates
- Code refactoring sprints
- Performance optimization cycles
- Documentation updates
- Test coverage improvements
