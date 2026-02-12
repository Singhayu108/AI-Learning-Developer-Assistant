# Design Document: AI-Powered Learning & Developer Assistant

## Document Information

**Project Name**: Devlearn AI Assistant  
**Version**: 1.0  
**Last Updated**: February 12, 2026  
**Status**: Design Phase  
**Authors**: Devora

---

## Table of Contents

1. [High-Level Architecture](#1-high-level-architecture)
2. [System Components](#2-system-components)
3. [Data Flow](#3-data-flow)
4. [Tech Stack](#4-tech-stack)
5. [AI Model Integration](#5-ai-model-integration)
6. [Backend Design](#6-backend-design)
7. [Frontend Design](#7-frontend-design)
8. [Database Design](#8-database-design)
9. [API Design](#9-api-design)
10. [Security Considerations](#10-security-considerations)
11. [Scalability Plan](#11-scalability-plan)
12. [Deployment Plan](#12-deployment-plan)

---

## 1. High-Level Architecture

### 1.1 Architecture Overview

The system follows a microservices-inspired architecture with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────────────┐
│                         Client Layer                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │  Web App     │  │  Desktop App │  │ IDE Extension│          │
│  │  (React)     │  │  (Electron)  │  │  (VS Code)   │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ HTTPS/WSS
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      API Gateway Layer                           │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  API Gateway (Kong/AWS API Gateway)                        │ │
│  │  - Authentication  - Rate Limiting  - Load Balancing       │ │
│  └────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Application Layer                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   Concept    │  │     Code     │  │   Debug      │          │
│  │   Explainer  │  │  Summarizer  │  │  Assistant   │          │
│  │   Service    │  │   Service    │  │   Service    │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
│  ┌──────────────┐  ┌──────────────┐                            │
│  │     Docs     │  │  Knowledge   │                            │
│  │    Helper    │  │  Management  │                            │
│  │   Service    │  │   Service    │                            │
│  └──────────────┘  └──────────────┘                            │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      AI/ML Layer                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   LLM API    │  │   Vector DB  │  │  Code Parser │          │
│  │ (GPT-4/Claude│  │  (Pinecone)  │  │ (Tree-sitter)│          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Data Layer                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │  PostgreSQL  │  │   MongoDB    │  │    Redis     │          │
│  │  (Relational)│  │  (Documents) │  │   (Cache)    │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 Architecture Principles

- **Modularity**: Each service handles a specific domain with clear boundaries
- **Scalability**: Horizontal scaling of individual services based on load
- **Resilience**: Graceful degradation and fallback mechanisms
- **Security**: Defense in depth with multiple security layers
- **Performance**: Caching strategies and async processing where applicable

### 1.3 Communication Patterns

- **Synchronous**: REST APIs for request-response operations
- **Asynchronous**: WebSockets for real-time features (chat, live updates)
- **Event-Driven**: Message queue for background processing (documentation parsing, batch analysis)

---

## 2. System Components

### 2.1 Frontend Components

#### 2.1.1 Web Application
- **Technology**: React 18+ with TypeScript
- **State Management**: Redux Toolkit or Zustand
- **UI Framework**: Material-UI or Tailwind CSS
- **Key Features**:
  - Responsive design (mobile-first)
  - Real-time chat interface
  - Code editor integration (Monaco Editor)
  - Knowledge graph visualization
  - Search and filtering

#### 2.1.2 Desktop Application
- **Technology**: Electron with React
- **Additional Features**:
  - System tray integration
  - Offline mode support
  - Local file system access
  - Native notifications

#### 2.1.3 IDE Extensions
- **VS Code Extension**: TypeScript-based
- **IntelliJ Plugin**: Kotlin/Java-based
- **Features**:
  - Inline code explanations
  - Context menu integration
  - Sidebar panel
  - Quick actions

### 2.2 Backend Services

#### 2.2.1 API Gateway
- **Purpose**: Single entry point for all client requests
- **Responsibilities**:
  - Request routing
  - Authentication/Authorization
  - Rate limiting
  - Request/response transformation
  - API versioning
  - Logging and monitoring

#### 2.2.2 Concept Explainer Service
- **Language**: Node.js/TypeScript or Python
- **Responsibilities**:
  - Process concept explanation requests
  - Manage conversation context
  - Generate multi-level explanations
  - Provide code examples
  - Handle follow-up questions

#### 2.2.3 Code Summarizer Service
- **Language**: Python (for better ML library support)
- **Responsibilities**:
  - Parse code using AST
  - Extract code structure
  - Generate summaries
  - Identify patterns and smells
  - Calculate complexity metrics

#### 2.2.4 Debug Assistant Service
- **Language**: Python
- **Responsibilities**:
  - Parse error messages and stack traces
  - Analyze code context
  - Generate debugging suggestions
  - Rank solutions by confidence
  - Learn from feedback

#### 2.2.5 Documentation Helper Service
- **Language**: Python
- **Responsibilities**:
  - Fetch and parse documentation
  - Extract key information
  - Generate summaries
  - Index content for search
  - Track version changes

#### 2.2.6 Knowledge Management Service
- **Language**: Node.js/TypeScript
- **Responsibilities**:
  - Store and retrieve knowledge entries
  - Manage tags and categories
  - Build knowledge graph
  - Handle search queries
  - Generate learning paths

#### 2.2.7 User Service
- **Language**: Node.js/TypeScript
- **Responsibilities**:
  - User authentication and authorization
  - Profile management
  - Preferences and settings
  - Usage tracking
  - Subscription management

#### 2.2.8 Analytics Service
- **Language**: Python
- **Responsibilities**:
  - Collect usage metrics
  - Generate insights
  - Track learning progress
  - Performance monitoring
  - A/B testing support

### 2.3 AI/ML Components

#### 2.3.1 LLM Integration Layer
- **Purpose**: Abstract LLM provider interactions
- **Supported Models**:
  - OpenAI GPT-4/GPT-4 Turbo
  - Anthropic Claude 3
  - Fallback to GPT-3.5 for cost optimization
- **Features**:
  - Prompt templating
  - Response caching
  - Token management
  - Error handling and retry logic

#### 2.3.2 Vector Database
- **Technology**: Pinecone or Weaviate
- **Purpose**: Semantic search and similarity matching
- **Use Cases**:
  - Find similar code patterns
  - Semantic documentation search
  - Related concept discovery
  - Duplicate detection

#### 2.3.3 Code Analysis Engine
- **Technology**: Tree-sitter for parsing
- **Supported Languages**: Python, JavaScript, TypeScript, Java, C++, Go, Rust
- **Capabilities**:
  - AST generation
  - Symbol extraction
  - Dependency analysis
  - Complexity calculation

### 2.4 Data Storage Components

#### 2.4.1 PostgreSQL
- **Purpose**: Primary relational database
- **Stores**:
  - User accounts and profiles
  - Knowledge entries metadata
  - Relationships and tags
  - Analytics data
  - Audit logs

#### 2.4.2 MongoDB
- **Purpose**: Document storage for flexible schemas
- **Stores**:
  - Conversation histories
  - Code snippets and analyses
  - Documentation caches
  - Generated explanations

#### 2.4.3 Redis
- **Purpose**: Caching and session management
- **Use Cases**:
  - API response caching
  - Session storage
  - Rate limiting counters
  - Real-time data
  - Job queue (with Bull)

### 2.5 Infrastructure Components

#### 2.5.1 Message Queue
- **Technology**: RabbitMQ or AWS SQS
- **Purpose**: Async task processing
- **Use Cases**:
  - Documentation parsing jobs
  - Batch code analysis
  - Email notifications
  - Report generation

#### 2.5.2 Object Storage
- **Technology**: AWS S3 or MinIO
- **Purpose**: Store large files
- **Contents**:
  - Uploaded documentation files
  - Generated diagrams
  - Export files
  - Backup archives

#### 2.5.3 CDN
- **Technology**: CloudFlare or AWS CloudFront
- **Purpose**: Static asset delivery
- **Benefits**:
  - Reduced latency
  - Lower bandwidth costs
  - DDoS protection

---

## 3. Data Flow

### 3.1 Concept Explanation Flow

```
User Request → API Gateway → Concept Explainer Service
                                      ↓
                              Check Redis Cache
                                      ↓
                              Cache Miss? → LLM API (GPT-4)
                                      ↓
                              Generate Explanation
                                      ↓
                              Store in Cache + MongoDB
                                      ↓
                              Return to User
```

**Steps**:
1. User submits concept query via frontend
2. API Gateway authenticates and routes request
3. Concept Explainer checks Redis cache for similar queries
4. On cache miss, constructs prompt and calls LLM API
5. Processes and formats LLM response
6. Stores result in MongoDB and caches in Redis
7. Returns formatted explanation to user
8. Frontend renders with syntax highlighting and examples

### 3.2 Code Summarization Flow

```
User Uploads Code → API Gateway → Code Summarizer Service
                                          ↓
                                  Parse with Tree-sitter
                                          ↓
                                  Extract Structure (AST)
                                          ↓
                                  Generate Context Prompt
                                          ↓
                                  LLM API → Generate Summary
                                          ↓
                                  Enrich with Metrics
                                          ↓
                                  Store in MongoDB
                                          ↓
                                  Return Summary + Insights
```

**Steps**:
1. User pastes code or uploads file
2. API Gateway validates file size and type
3. Code Summarizer receives code and language hint
4. Tree-sitter parses code into AST
5. Service extracts functions, classes, imports, complexity
6. Constructs detailed prompt with code structure
7. LLM generates human-readable summary
8. Service adds metrics (LOC, cyclomatic complexity)
9. Stores analysis in MongoDB for history
10. Returns comprehensive summary to user

### 3.3 Debugging Assistance Flow

```
Error + Code → API Gateway → Debug Assistant Service
                                      ↓
                              Parse Error Message
                                      ↓
                              Analyze Stack Trace
                                      ↓
                              Extract Code Context
                                      ↓
                              Search Vector DB (Similar Errors)
                                      ↓
                              LLM API → Generate Solutions
                                      ↓
                              Rank by Confidence
                                      ↓
                              Return Prioritized Solutions
```

### 3.4 Knowledge Storage Flow

```
User Saves Knowledge → API Gateway → Knowledge Management Service
                                              ↓
                                      Generate Embeddings (Vector)
                                              ↓
                                      Store in Vector DB
                                              ↓
                                      Store Metadata in PostgreSQL
                                              ↓
                                      Update Knowledge Graph
                                              ↓
                                      Index for Search
                                              ↓
                                      Confirm to User
```

### 3.5 Real-Time Chat Flow

```
User Message → WebSocket → API Gateway → Concept Explainer
                                              ↓
                                      Maintain Context (Redis)
                                              ↓
                                      Stream LLM Response
                                              ↓
                                      WebSocket → User (Real-time)
```

---

## 4. Tech Stack

### 4.1 Frontend Stack

| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| Framework | React | 18.2+ | UI library |
| Language | TypeScript | 5.0+ | Type safety |
| State Management | Redux Toolkit | 2.0+ | Global state |
| Routing | React Router | 6.0+ | Navigation |
| UI Components | Material-UI | 5.0+ | Component library |
| Styling | Tailwind CSS | 3.0+ | Utility-first CSS |
| Code Editor | Monaco Editor | 0.45+ | In-browser code editing |
| Charts | Recharts | 2.0+ | Data visualization |
| HTTP Client | Axios | 1.6+ | API requests |
| WebSocket | Socket.io-client | 4.0+ | Real-time communication |
| Form Handling | React Hook Form | 7.0+ | Form validation |
| Testing | Jest + RTL | Latest | Unit/integration tests |
| E2E Testing | Playwright | Latest | End-to-end tests |

### 4.2 Backend Stack

| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| Runtime | Node.js | 20 LTS | JavaScript runtime |
| Framework | Express.js | 4.18+ | Web framework |
| Language | TypeScript | 5.0+ | Type safety |
| Python Runtime | Python | 3.11+ | ML services |
| Python Framework | FastAPI | 0.109+ | High-performance API |
| API Gateway | Kong | 3.0+ | Gateway management |
| Authentication | Passport.js | 0.7+ | Auth strategies |
| JWT | jsonwebtoken | 9.0+ | Token generation |
| Validation | Zod | 3.0+ | Schema validation |
| ORM (Node) | Prisma | 5.0+ | Database ORM |
| ORM (Python) | SQLAlchemy | 2.0+ | Database ORM |
| WebSocket | Socket.io | 4.0+ | Real-time server |
| Job Queue | Bull | 4.0+ | Background jobs |
| Testing | Jest + Supertest | Latest | API testing |

### 4.3 AI/ML Stack

| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| LLM Provider | OpenAI API | GPT-4 | Primary AI model |
| Alternative LLM | Anthropic Claude | 3.0 | Fallback/comparison |
| Orchestration | LangChain | 0.1+ | AI workflow management |
| Vector DB | Pinecone | Latest | Semantic search |
| Code Parser | Tree-sitter | Latest | AST generation |
| Embeddings | OpenAI Ada-002 | Latest | Text embeddings |
| Prompt Management | Custom | - | Template system |

### 4.4 Database Stack

| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| Relational DB | PostgreSQL | 16+ | Primary database |
| Document DB | MongoDB | 7.0+ | Flexible storage |
| Cache | Redis | 7.2+ | Caching layer |
| Search Engine | Elasticsearch | 8.0+ | Full-text search (optional) |
| Vector Storage | Pinecone | Cloud | Embeddings |

### 4.5 DevOps Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Containerization | Docker | 24+ | Container runtime |
| Orchestration | Kubernetes | 1.28+ | Container orchestration |
| CI/CD | GitHub Actions | - | Automation pipeline |
| Monitoring | Prometheus + Grafana | Latest | Metrics and dashboards |
| Logging | ELK Stack | Latest | Centralized logging |
| Error Tracking | Sentry | Latest | Error monitoring |
| Cloud Provider | AWS/GCP | - | Infrastructure |
| IaC | Terraform | 1.6+ | Infrastructure as code |
| Load Balancer | Nginx | Latest | Reverse proxy |
| CDN | CloudFlare | - | Content delivery |

---

## 5. AI Model Integration

### 5.1 LLM Integration Architecture

```typescript
// AI Service Abstraction Layer
interface AIProvider {
  generateCompletion(prompt: string, options: CompletionOptions): Promise<string>;
  generateEmbedding(text: string): Promise<number[]>;
  streamCompletion(prompt: string, callback: StreamCallback): Promise<void>;
}

class OpenAIProvider implements AIProvider {
  // OpenAI-specific implementation
}

class ClaudeProvider implements AIProvider {
  // Anthropic Claude implementation
}

class AIService {
  private providers: Map<string, AIProvider>;
  private fallbackChain: string[];
  
  async generateWithFallback(prompt: string): Promise<string> {
    for (const providerName of this.fallbackChain) {
      try {
        return await this.providers.get(providerName).generateCompletion(prompt);
      } catch (error) {
        // Log and try next provider
      }
    }
    throw new Error('All AI providers failed');
  }
}
```

### 5.2 Prompt Engineering Strategy

#### 5.2.1 Prompt Templates

**Concept Explanation Template**:
```
System: You are an expert technical educator. Explain concepts clearly at the {level} level.

User Context:
- Expertise Level: {user_level}
- Previous Topics: {context_topics}
- Preferred Style: {learning_style}

Task: Explain "{concept}" with:
1. Simple definition
2. Real-world analogy
3. Code example in {language}
4. Common pitfalls
5. Related concepts

Keep response under 500 words.
```

**Code Summary Template**:
```
System: You are a code review expert. Analyze and summarize code concisely.

Code Context:
- Language: {language}
- File: {filename}
- Lines: {line_count}

Code:
{code_content}

Provide:
1. Purpose (1 sentence)
2. Key functionality (bullet points)
3. Design patterns used
4. Potential improvements
5. Complexity assessment
```

**Debug Assistant Template**:
```
System: You are a debugging expert. Analyze errors and provide actionable solutions.

Error Context:
- Language: {language}
- Error Type: {error_type}
- Stack Trace: {stack_trace}

Code Context:
{relevant_code}

Provide:
1. Root cause analysis
2. 3 ranked solutions (with confidence %)
3. Prevention strategies
4. Related documentation links
```

### 5.3 Token Management

**Strategy**:
- Track token usage per user/request
- Implement token budgets per tier
- Use GPT-3.5 for simple queries, GPT-4 for complex
- Truncate long code snippets intelligently
- Cache responses to reduce API calls

**Token Limits**:
- Free tier: 10,000 tokens/day
- Pro tier: 100,000 tokens/day
- Enterprise: Unlimited

### 5.4 Response Caching Strategy

```typescript
interface CacheStrategy {
  key: string;
  ttl: number; // Time to live in seconds
  invalidateOn?: string[]; // Events that invalidate cache
}

const cacheStrategies = {
  conceptExplanation: {
    key: (concept, level) => `concept:${concept}:${level}`,
    ttl: 86400, // 24 hours
  },
  codeSummary: {
    key: (codeHash) => `summary:${codeHash}`,
    ttl: 3600, // 1 hour
  },
  documentation: {
    key: (url, version) => `docs:${url}:${version}`,
    ttl: 604800, // 7 days
  }
};
```

### 5.5 Vector Database Integration

**Embedding Generation**:
```python
from openai import OpenAI
import pinecone

class VectorService:
    def __init__(self):
        self.openai = OpenAI()
        self.pinecone = pinecone.Index("devlearn-index")
    
    async def store_knowledge(self, content: str, metadata: dict):
        # Generate embedding
        embedding = await self.openai.embeddings.create(
            model="text-embedding-ada-002",
            input=content
        )
        
        # Store in Pinecone
        self.pinecone.upsert(vectors=[{
            "id": metadata["id"],
            "values": embedding.data[0].embedding,
            "metadata": metadata
        }])
    
    async def semantic_search(self, query: str, top_k: int = 5):
        # Generate query embedding
        query_embedding = await self.openai.embeddings.create(
            model="text-embedding-ada-002",
            input=query
        )
        
        # Search similar vectors
        results = self.pinecone.query(
            vector=query_embedding.data[0].embedding,
            top_k=top_k,
            include_metadata=True
        )
        
        return results.matches
```

---

## 6. Backend Design

### 6.1 Service Architecture

Each microservice follows this structure:

```
service-name/
├── src/
│   ├── controllers/     # Request handlers
│   ├── services/        # Business logic
│   ├── models/          # Data models
│   ├── repositories/    # Data access layer
│   ├── middleware/      # Custom middleware
│   ├── utils/           # Helper functions
│   ├── config/          # Configuration
│   ├── types/           # TypeScript types
│   └── index.ts         # Entry point
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── Dockerfile
├── package.json
└── tsconfig.json
```

### 6.2 API Service Structure

**Example: Concept Explainer Service**

```typescript
// controllers/conceptController.ts
export class ConceptController {
  constructor(
    private conceptService: ConceptService,
    private cacheService: CacheService
  ) {}

  async explainConcept(req: Request, res: Response) {
    const { concept, level, language } = req.body;
    const userId = req.user.id;
    
    try {
      // Check cache
      const cached = await this.cacheService.get(
        `concept:${concept}:${level}`
      );
      
      if (cached) {
        return res.json({ source: 'cache', data: cached });
      }
      
      // Generate explanation
      const explanation = await this.conceptService.explain({
        concept,
        level,
        language,
        userId
      });
      
      // Cache result
      await this.cacheService.set(
        `concept:${concept}:${level}`,
        explanation,
        3600
      );
      
      res.json({ source: 'generated', data: explanation });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }
}
```

```typescript
// services/conceptService.ts
export class ConceptService {
  constructor(
    private aiService: AIService,
    private userService: UserService,
    private analyticsService: AnalyticsService
  ) {}

  async explain(params: ExplainParams): Promise<Explanation> {
    // Get user context
    const userContext = await this.userService.getContext(params.userId);
    
    // Build prompt
    const prompt = this.buildPrompt(params, userContext);
    
    // Generate with AI
    const response = await this.aiService.generateWithFallback(prompt);
    
    // Parse and structure response
    const explanation = this.parseExplanation(response);
    
    // Track analytics
    await this.analyticsService.track('concept_explained', {
      userId: params.userId,
      concept: params.concept,
      level: params.level
    });
    
    return explanation;
  }

  private buildPrompt(params: ExplainParams, context: UserContext): string {
    return `
      System: You are an expert technical educator.
      
      User Level: ${context.expertiseLevel}
      Learning Style: ${context.learningStyle}
      
      Explain "${params.concept}" at ${params.level} level.
      Include code examples in ${params.language}.
    `.trim();
  }
}
```

### 6.3 Error Handling Strategy

```typescript
// middleware/errorHandler.ts
export class AppError extends Error {
  constructor(
    public statusCode: number,
    public message: string,
    public isOperational: boolean = true
  ) {
    super(message);
  }
}

export const errorHandler = (
  err: Error,
  req: Request,
  res: Response,
  next: NextFunction
) => {
  if (err instanceof AppError) {
    return res.status(err.statusCode).json({
      status: 'error',
      message: err.message
    });
  }
  
  // Log unexpected errors
  logger.error('Unexpected error:', err);
  
  res.status(500).json({
    status: 'error',
    message: 'Internal server error'
  });
};
```

### 6.4 Rate Limiting

```typescript
// middleware/rateLimiter.ts
import rateLimit from 'express-rate-limit';
import RedisStore from 'rate-limit-redis';

export const createRateLimiter = (options: RateLimitOptions) => {
  return rateLimit({
    store: new RedisStore({
      client: redisClient,
      prefix: 'rl:'
    }),
    windowMs: options.windowMs,
    max: options.max,
    message: 'Too many requests, please try again later',
    standardHeaders: true,
    legacyHeaders: false,
  });
};

// Usage
const apiLimiter = createRateLimiter({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100 // limit each IP to 100 requests per windowMs
});

const aiLimiter = createRateLimiter({
  windowMs: 60 * 60 * 1000, // 1 hour
  max: 50 // limit AI requests
});
```

### 6.5 Background Job Processing

```typescript
// jobs/documentationParser.ts
import Queue from 'bull';

const docQueue = new Queue('documentation-parsing', {
  redis: redisConfig
});

// Producer
export const queueDocumentationParsing = async (url: string, userId: string) => {
  await docQueue.add('parse', {
    url,
    userId,
    timestamp: Date.now()
  }, {
    attempts: 3,
    backoff: {
      type: 'exponential',
      delay: 2000
    }
  });
};

// Consumer
docQueue.process('parse', async (job) => {
  const { url, userId } = job.data;
  
  // Fetch documentation
  const content = await fetchDocumentation(url);
  
  // Parse and extract
  const parsed = await parseDocumentation(content);
  
  // Generate summary with AI
  const summary = await aiService.summarize(parsed);
  
  // Store in database
  await documentationRepo.save({
    url,
    userId,
    summary,
    content: parsed
  });
  
  // Notify user
  await notificationService.send(userId, 'Documentation processed');
});
```

---

## 7. Frontend Design

### 7.1 Component Architecture

```
src/
├── components/
│   ├── common/              # Reusable components
│   │   ├── Button/
│   │   ├── Input/
│   │   ├── Modal/
│   │   └── CodeEditor/
│   ├── features/            # Feature-specific components
│   │   ├── ConceptExplainer/
│   │   │   ├── ExplainerChat.tsx
│   │   │   ├── LevelSelector.tsx
│   │   │   └── ExampleViewer.tsx
│   │   ├── CodeSummarizer/
│   │   │   ├── CodeInput.tsx
│   │   │   ├── SummaryDisplay.tsx
│   │   │   └── MetricsPanel.tsx
│   │   ├── DebugAssistant/
│   │   ├── DocsHelper/
│   │   └── KnowledgeBase/
│   └── layout/
│       ├── Header.tsx
│       ├── Sidebar.tsx
│       └── Footer.tsx
├── pages/
│   ├── Dashboard.tsx
│   ├── Explainer.tsx
│   ├── Summarizer.tsx
│   ├── Debugger.tsx
│   ├── Documentation.tsx
│   └── Knowledge.tsx
├── hooks/                   # Custom React hooks
├── services/                # API clients
├── store/                   # Redux store
├── utils/                   # Helper functions
├── types/                   # TypeScript types
└── App.tsx
```

### 7.2 State Management

```typescript
// store/slices/conceptSlice.ts
import { createSlice, createAsyncThunk } from '@reduxjs/toolkit';

export const explainConcept = createAsyncThunk(
  'concept/explain',
  async (params: ExplainParams) => {
    const response = await conceptAPI.explain(params);
    return response.data;
  }
);

const conceptSlice = createSlice({
  name: 'concept',
  initialState: {
    currentExplanation: null,
    history: [],
    loading: false,
    error: null
  },
  reducers: {
    clearExplanation: (state) => {
      state.currentExplanation = null;
    }
  },
  extraReducers: (builder) => {
    builder
      .addCase(explainConcept.pending, (state) => {
        state.loading = true;
        state.error = null;
      })
      .addCase(explainConcept.fulfilled, (state, action) => {
        state.loading = false;
        state.currentExplanation = action.payload;
        state.history.push(action.payload);
      })
      .addCase(explainConcept.rejected, (state, action) => {
        state.loading = false;
        state.error = action.error.message;
      });
  }
});
```

### 7.3 Key UI Components

**Chat Interface**:
```typescript
// components/features/ConceptExplainer/ExplainerChat.tsx
export const ExplainerChat: React.FC = () => {
  const [messages, setMessages] = useState<Message[]>([]);
  const [input, setInput] = useState('');
  const dispatch = useDispatch();

  const handleSend = async () => {
    const userMessage = { role: 'user', content: input };
    setMessages([...messages, userMessage]);
    
    const response = await dispatch(explainConcept({
      concept: input,
      level: selectedLevel
    }));
    
    setMessages([...messages, userMessage, {
      role: 'assistant',
      content: response.payload
    }]);
  };

  return (
    <div className="chat-container">
      <MessageList messages={messages} />
      <ChatInput 
        value={input}
        onChange={setInput}
        onSend={handleSend}
      />
    </div>
  );
};
```

**Code Editor Component**:
```typescript
// components/common/CodeEditor/CodeEditor.tsx
import Editor from '@monaco-editor/react';

export const CodeEditor: React.FC<CodeEditorProps> = ({
  value,
  language,
  onChange,
  readOnly = false
}) => {
  return (
    <Editor
      height="400px"
      language={language}
      value={value}
      onChange={onChange}
      theme="vs-dark"
      options={{
        readOnly,
        minimap: { enabled: false },
        fontSize: 14,
        lineNumbers: 'on',
        scrollBeyondLastLine: false
      }}
    />
  );
};
```

### 7.4 Real-Time Communication

```typescript
// services/websocket.ts
import io from 'socket.io-client';

class WebSocketService {
  private socket: Socket;

  connect(token: string) {
    this.socket = io(WS_URL, {
      auth: { token }
    });

    this.socket.on('connect', () => {
      console.log('Connected to WebSocket');
    });

    this.socket.on('explanation_chunk', (chunk) => {
      // Handle streaming response
      store.dispatch(appendExplanationChunk(chunk));
    });
  }

  sendMessage(message: string) {
    this.socket.emit('explain', { message });
  }

  disconnect() {
    this.socket.disconnect();
  }
}

export const wsService = new WebSocketService();
```

---

## 8. Database Design

### 8.1 PostgreSQL Schema

**Users Table**:
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  username VARCHAR(100) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  full_name VARCHAR(255),
  expertise_level VARCHAR(50) DEFAULT 'intermediate',
  learning_style VARCHAR(50) DEFAULT 'balanced',
  subscription_tier VARCHAR(50) DEFAULT 'free',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  last_login TIMESTAMP
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_username ON users(username);
```

**Knowledge Entries Table**:
```sql
CREATE TABLE knowledge_entries (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  title VARCHAR(500) NOT NULL,
  content TEXT NOT NULL,
  entry_type VARCHAR(50) NOT NULL, -- concept, code, debug, doc
  category VARCHAR(100),
  language VARCHAR(50),
  source_url TEXT,
  embedding_id VARCHAR(255), -- Reference to vector DB
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  last_accessed TIMESTAMP,
  access_count INTEGER DEFAULT 0
);

CREATE INDEX idx_knowledge_user ON knowledge_entries(user_id);
CREATE INDEX idx_knowledge_type ON knowledge_entries(entry_type);
CREATE INDEX idx_knowledge_category ON knowledge_entries(category);
```

**Tags Table**:
```sql
CREATE TABLE tags (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(100) UNIQUE NOT NULL,
  color VARCHAR(7) DEFAULT '#3B82F6',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE knowledge_tags (
  knowledge_id UUID REFERENCES knowledge_entries(id) ON DELETE CASCADE,
  tag_id UUID REFERENCES tags(id) ON DELETE CASCADE,
  PRIMARY KEY (knowledge_id, tag_id)
);
```

**Knowledge Graph Table**:
```sql
CREATE TABLE knowledge_relationships (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  source_id UUID REFERENCES knowledge_entries(id) ON DELETE CASCADE,
  target_id UUID REFERENCES knowledge_entries(id) ON DELETE CASCADE,
  relationship_type VARCHAR(50) NOT NULL, -- related, prerequisite, example
  strength FLOAT DEFAULT 1.0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(source_id, target_id, relationship_type)
);

CREATE INDEX idx_relationships_source ON knowledge_relationships(source_id);
CREATE INDEX idx_relationships_target ON knowledge_relationships(target_id);
```

**Analytics Table**:
```sql
CREATE TABLE user_analytics (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  event_type VARCHAR(100) NOT NULL,
  event_data JSONB,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_analytics_user ON user_analytics(user_id);
CREATE INDEX idx_analytics_type ON user_analytics(event_type);
CREATE INDEX idx_analytics_created ON user_analytics(created_at);
```

### 8.2 MongoDB Collections

**Conversations Collection**:
```javascript
{
  _id: ObjectId,
  userId: UUID,
  sessionId: String,
  messages: [
    {
      role: String, // 'user' | 'assistant'
      content: String,
      timestamp: Date,
      metadata: {
        model: String,
        tokens: Number,
        cached: Boolean
      }
    }
  ],
  context: {
    topic: String,
    language: String,
    level: String
  },
  createdAt: Date,
  updatedAt: Date
}
```

**Code Analyses Collection**:
```javascript
{
  _id: ObjectId,
  userId: UUID,
  code: String,
  language: String,
  filename: String,
  analysis: {
    summary: String,
    functions: Array,
    classes: Array,
    imports: Array,
    complexity: {
      cyclomatic: Number,
      cognitive: Number
    },
    patterns: Array,
    suggestions: Array
  },
  codeHash: String, // For deduplication
  createdAt: Date
}
```

**Documentation Cache Collection**:
```javascript
{
  _id: ObjectId,
  url: String,
  version: String,
  title: String,
  content: String,
  summary: String,
  sections: [
    {
      title: String,
      content: String,
      codeExamples: Array
    }
  ],
  metadata: {
    lastFetched: Date,
    size: Number,
    language: String
  },
  expiresAt: Date
}
```

### 8.3 Redis Data Structures

**Session Storage**:
```
Key: session:{sessionId}
Type: Hash
TTL: 24 hours
Fields:
  - userId
  - token
  - lastActivity
  - preferences
```

**Rate Limiting**:
```
Key: ratelimit:{userId}:{endpoint}
Type: String (counter)
TTL: Based on window (15 min, 1 hour, etc.)
```

**Response Cache**:
```
Key: cache:concept:{concept}:{level}
Type: String (JSON)
TTL: 24 hours

Key: cache:code:{codeHash}
Type: String (JSON)
TTL: 1 hour
```

**Real-time Data**:
```
Key: active_users
Type: Set
Members: userId values

Key: user:{userId}:notifications
Type: List
Values: Notification objects
```

---

## 9. API Design

### 9.1 RESTful API Endpoints

**Base URL**: `https://api.devlearn.ai/v1`

#### Authentication Endpoints

```
POST   /auth/register          # Register new user
POST   /auth/login             # Login user
POST   /auth/logout            # Logout user
POST   /auth/refresh           # Refresh access token
POST   /auth/forgot-password   # Request password reset
POST   /auth/reset-password    # Reset password
GET    /auth/me                # Get current user
```

#### Concept Explainer Endpoints

```
POST   /concepts/explain       # Explain a concept
GET    /concepts/history       # Get explanation history
POST   /concepts/follow-up     # Ask follow-up question
GET    /concepts/suggestions   # Get concept suggestions
```

**Request Example**:
```json
POST /concepts/explain
{
  "concept": "React hooks",
  "level": "intermediate",
  "language": "javascript",
  "includeExamples": true,
  "context": "I'm building a web app"
}
```

**Response Example**:
```json
{
  "id": "exp_123abc",
  "concept": "React hooks",
  "explanation": {
    "simple": "Hooks are functions that let you...",
    "detailed": "React Hooks are a feature introduced...",
    "analogy": "Think of hooks like...",
    "examples": [
      {
        "title": "useState Example",
        "code": "const [count, setCount] = useState(0);",
        "explanation": "..."
      }
    ]
  },
  "relatedConcepts": ["useState", "useEffect", "custom hooks"],
  "metadata": {
    "model": "gpt-4",
    "tokens": 450,
    "cached": false,
    "generatedAt": "2026-02-12T10:30:00Z"
  }
}
```

#### Code Summarizer Endpoints

```
POST   /code/summarize         # Summarize code
POST   /code/analyze           # Deep code analysis
GET    /code/history           # Get analysis history
POST   /code/compare           # Compare two code snippets
```

**Request Example**:
```json
POST /code/summarize
{
  "code": "function fibonacci(n) { ... }",
  "language": "javascript",
  "filename": "utils.js",
  "options": {
    "includeMetrics": true,
    "identifyPatterns": true,
    "suggestImprovements": true
  }
}
```

**Response Example**:
```json
{
  "id": "sum_456def",
  "summary": {
    "purpose": "Calculates Fibonacci sequence recursively",
    "functionality": [
      "Base case handling for n <= 1",
      "Recursive calls for n-1 and n-2",
      "Returns sum of recursive results"
    ],
    "complexity": {
      "time": "O(2^n)",
      "space": "O(n)"
    }
  },
  "patterns": ["recursion"],
  "suggestions": [
    {
      "type": "performance",
      "message": "Consider using memoization to improve time complexity",
      "priority": "high"
    }
  ],
  "metrics": {
    "lines": 5,
    "cyclomaticComplexity": 2,
    "maintainabilityIndex": 85
  }
}
```

#### Debug Assistant Endpoints

```
POST   /debug/analyze          # Analyze error
POST   /debug/suggest          # Get solution suggestions
POST   /debug/feedback         # Provide feedback on solution
GET    /debug/history          # Get debug history
```

**Request Example**:
```json
POST /debug/analyze
{
  "error": {
    "message": "TypeError: Cannot read property 'map' of undefined",
    "stack": "at Component.render (App.js:25:18)...",
    "type": "runtime"
  },
  "code": "const items = data.items;\nreturn items.map(...)",
  "language": "javascript",
  "context": {
    "framework": "react",
    "environment": "browser"
  }
}
```

**Response Example**:
```json
{
  "id": "dbg_789ghi",
  "analysis": {
    "rootCause": "The 'data' object doesn't have an 'items' property",
    "errorType": "null_reference",
    "lineNumber": 25
  },
  "solutions": [
    {
      "rank": 1,
      "confidence": 0.95,
      "title": "Add null check before accessing items",
      "code": "const items = data?.items || [];\nreturn items.map(...)",
      "explanation": "Use optional chaining and provide default empty array"
    },
    {
      "rank": 2,
      "confidence": 0.85,
      "title": "Validate data structure",
      "code": "if (!data || !data.items) return null;\nconst items = data.items;",
      "explanation": "Add explicit validation before accessing nested properties"
    }
  ],
  "prevention": [
    "Always validate API responses",
    "Use TypeScript for type safety",
    "Add PropTypes validation"
  ],
  "resources": [
    {
      "title": "Optional Chaining in JavaScript",
      "url": "https://developer.mozilla.org/..."
    }
  ]
}
```

#### Documentation Helper Endpoints

```
POST   /docs/parse             # Parse documentation URL
GET    /docs/summary/:id       # Get documentation summary
POST   /docs/search            # Search documentation
GET    /docs/compare           # Compare documentation versions
```

#### Knowledge Management Endpoints

```
POST   /knowledge              # Create knowledge entry
GET    /knowledge              # List knowledge entries
GET    /knowledge/:id          # Get specific entry
PUT    /knowledge/:id          # Update entry
DELETE /knowledge/:id          # Delete entry
POST   /knowledge/search       # Semantic search
GET    /knowledge/graph        # Get knowledge graph
POST   /knowledge/export       # Export knowledge base
```

### 9.2 WebSocket Events

**Connection**:
```javascript
// Client connects
socket.emit('authenticate', { token: 'jwt_token' });

// Server confirms
socket.on('authenticated', { userId, sessionId });
```

**Real-time Explanation**:
```javascript
// Client requests
socket.emit('explain_stream', {
  concept: 'async/await',
  level: 'beginner'
});

// Server streams response
socket.on('explanation_chunk', { chunk: 'Async/await is...' });
socket.on('explanation_complete', { id: 'exp_123' });
```

**Notifications**:
```javascript
socket.on('notification', {
  type: 'documentation_ready',
  message: 'Your documentation has been processed',
  data: { docId: 'doc_456' }
});
```

### 9.3 API Versioning Strategy

- URL-based versioning: `/v1/`, `/v2/`
- Maintain backward compatibility for at least 2 versions
- Deprecation warnings in response headers
- Migration guides for breaking changes

### 9.4 API Response Format

**Success Response**:
```json
{
  "success": true,
  "data": { ... },
  "metadata": {
    "timestamp": "2026-02-12T10:30:00Z",
    "version": "1.0",
    "requestId": "req_123abc"
  }
}
```

**Error Response**:
```json
{
  "success": false,
  "error": {
    "code": "INVALID_INPUT",
    "message": "Concept field is required",
    "details": {
      "field": "concept",
      "constraint": "required"
    }
  },
  "metadata": {
    "timestamp": "2026-02-12T10:30:00Z",
    "requestId": "req_123abc"
  }
}
```

---

## 10. Security Considerations

### 10.1 Authentication & Authorization

**JWT-based Authentication**:
```typescript
// Token structure
interface JWTPayload {
  userId: string;
  email: string;
  role: string;
  tier: string;
  iat: number;
  exp: number;
}

// Token generation
const generateTokens = (user: User) => {
  const accessToken = jwt.sign(
    { userId: user.id, email: user.email, role: user.role },
    ACCESS_TOKEN_SECRET,
    { expiresIn: '15m' }
  );
  
  const refreshToken = jwt.sign(
    { userId: user.id },
    REFRESH_TOKEN_SECRET,
    { expiresIn: '7d' }
  );
  
  return { accessToken, refreshToken };
};
```

**Role-Based Access Control (RBAC)**:
```typescript
enum Role {
  USER = 'user',
  PRO = 'pro',
  ENTERPRISE = 'enterprise',
  ADMIN = 'admin'
}

const permissions = {
  [Role.USER]: ['read:own', 'write:own'],
  [Role.PRO]: ['read:own', 'write:own', 'export:own', 'advanced_features'],
  [Role.ENTERPRISE]: ['read:team', 'write:team', 'admin:team'],
  [Role.ADMIN]: ['*']
};
```

### 10.2 Data Encryption

**In Transit**:
- TLS 1.3 for all API communications
- WSS (WebSocket Secure) for real-time connections
- Certificate pinning for mobile apps

**At Rest**:
- AES-256 encryption for sensitive data
- Database-level encryption (PostgreSQL pgcrypto)
- Encrypted backups

```typescript
// Encryption utility
import crypto from 'crypto';

class EncryptionService {
  private algorithm = 'aes-256-gcm';
  private key = Buffer.from(process.env.ENCRYPTION_KEY, 'hex');

  encrypt(text: string): string {
    const iv = crypto.randomBytes(16);
    const cipher = crypto.createCipheriv(this.algorithm, this.key, iv);
    
    let encrypted = cipher.update(text, 'utf8', 'hex');
    encrypted += cipher.final('hex');
    
    const authTag = cipher.getAuthTag();
    
    return `${iv.toString('hex')}:${authTag.toString('hex')}:${encrypted}`;
  }

  decrypt(encryptedData: string): string {
    const [ivHex, authTagHex, encrypted] = encryptedData.split(':');
    
    const iv = Buffer.from(ivHex, 'hex');
    const authTag = Buffer.from(authTagHex, 'hex');
    const decipher = crypto.createDecipheriv(this.algorithm, this.key, iv);
    
    decipher.setAuthTag(authTag);
    
    let decrypted = decipher.update(encrypted, 'hex', 'utf8');
    decrypted += decipher.final('utf8');
    
    return decrypted;
  }
}
```

### 10.3 Input Validation & Sanitization

```typescript
import { z } from 'zod';

// Schema validation
const explainConceptSchema = z.object({
  concept: z.string().min(1).max(500),
  level: z.enum(['beginner', 'intermediate', 'advanced']),
  language: z.string().optional(),
  includeExamples: z.boolean().optional()
});

// Middleware
const validateRequest = (schema: z.ZodSchema) => {
  return (req: Request, res: Response, next: NextFunction) => {
    try {
      schema.parse(req.body);
      next();
    } catch (error) {
      res.status(400).json({
        success: false,
        error: {
          code: 'VALIDATION_ERROR',
          message: 'Invalid request data',
          details: error.errors
        }
      });
    }
  };
};
```

### 10.4 Code Injection Prevention

**SQL Injection**:
- Use parameterized queries (Prisma ORM)
- Never concatenate user input into SQL

**NoSQL Injection**:
- Validate and sanitize MongoDB queries
- Use schema validation

**Code Execution Prevention**:
```typescript
// Sandbox for code analysis
import { VM } from 'vm2';

const analyzeCodeSafely = (code: string) => {
  const vm = new VM({
    timeout: 5000,
    sandbox: {},
    eval: false,
    wasm: false
  });
  
  // Parse only, never execute user code
  const ast = parseCodeToAST(code);
  return analyzeAST(ast);
};
```

### 10.5 Rate Limiting & DDoS Protection

**Multi-tier Rate Limiting**:
```typescript
const rateLimits = {
  global: {
    windowMs: 15 * 60 * 1000,
    max: 1000
  },
  perUser: {
    windowMs: 15 * 60 * 1000,
    max: 100
  },
  aiEndpoints: {
    windowMs: 60 * 60 * 1000,
    max: 50
  },
  expensive: {
    windowMs: 60 * 60 * 1000,
    max: 10
  }
};
```

**DDoS Protection**:
- CloudFlare for edge protection
- IP-based blocking for suspicious patterns
- CAPTCHA for repeated failures
- Exponential backoff enforcement

### 10.6 API Security Headers

```typescript
import helmet from 'helmet';

app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      scriptSrc: ["'self'"],
      imgSrc: ["'self'", "data:", "https:"],
    }
  },
  hsts: {
    maxAge: 31536000,
    includeSubDomains: true,
    preload: true
  }
}));

// Additional headers
app.use((req, res, next) => {
  res.setHeader('X-Content-Type-Options', 'nosniff');
  res.setHeader('X-Frame-Options', 'DENY');
  res.setHeader('X-XSS-Protection', '1; mode=block');
  next();
});
```

### 10.7 Secrets Management

- Use environment variables for secrets
- AWS Secrets Manager or HashiCorp Vault for production
- Rotate secrets regularly
- Never commit secrets to version control

```typescript
// config/secrets.ts
export const secrets = {
  database: {
    url: process.env.DATABASE_URL,
    password: process.env.DB_PASSWORD
  },
  jwt: {
    accessSecret: process.env.JWT_ACCESS_SECRET,
    refreshSecret: process.env.JWT_REFRESH_SECRET
  },
  ai: {
    openaiKey: process.env.OPENAI_API_KEY,
    claudeKey: process.env.CLAUDE_API_KEY
  }
};

// Validate all required secrets on startup
const validateSecrets = () => {
  const required = [
    'DATABASE_URL',
    'JWT_ACCESS_SECRET',
    'OPENAI_API_KEY'
  ];
  
  const missing = required.filter(key => !process.env[key]);
  
  if (missing.length > 0) {
    throw new Error(`Missing required secrets: ${missing.join(', ')}`);
  }
};
```

### 10.8 Audit Logging

```typescript
// Log all sensitive operations
const auditLog = async (event: AuditEvent) => {
  await db.auditLogs.create({
    userId: event.userId,
    action: event.action,
    resource: event.resource,
    ipAddress: event.ipAddress,
    userAgent: event.userAgent,
    timestamp: new Date(),
    metadata: event.metadata
  });
};

// Usage
await auditLog({
  userId: user.id,
  action: 'DELETE_KNOWLEDGE',
  resource: `knowledge:${knowledgeId}`,
  ipAddress: req.ip,
  userAgent: req.headers['user-agent']
});
```

---

## 11. Scalability Plan

### 11.1 Horizontal Scaling Strategy

**Application Layer**:
- Stateless services for easy horizontal scaling
- Load balancer (Nginx/AWS ALB) distributes traffic
- Auto-scaling based on CPU/memory metrics
- Minimum 2 instances per service for high availability

**Database Layer**:
```
PostgreSQL:
- Read replicas for read-heavy operations
- Connection pooling (PgBouncer)
- Partitioning for large tables (by user_id, date)

MongoDB:
- Sharding for horizontal scaling
- Replica sets for high availability
- Indexes on frequently queried fields

Redis:
- Redis Cluster for distributed caching
- Separate instances for different use cases
  - Cache: Redis instance 1
  - Sessions: Redis instance 2
  - Queue: Redis instance 3
```

### 11.2 Caching Strategy

**Multi-Level Caching**:

```
Level 1: Browser Cache (Static Assets)
  ↓
Level 2: CDN Cache (CloudFlare)
  ↓
Level 3: Redis Cache (API Responses)
  ↓
Level 4: Application Memory Cache
  ↓
Database
```

**Cache Invalidation**:
```typescript
class CacheManager {
  async invalidate(pattern: string) {
    // Invalidate by pattern
    const keys = await redis.keys(pattern);
    if (keys.length > 0) {
      await redis.del(...keys);
    }
  }

  async invalidateUser(userId: string) {
    await this.invalidate(`user:${userId}:*`);
  }

  async invalidateKnowledge(knowledgeId: string) {
    await this.invalidate(`knowledge:${knowledgeId}:*`);
  }
}
```

### 11.3 Database Optimization

**Indexing Strategy**:
```sql
-- Composite indexes for common queries
CREATE INDEX idx_knowledge_user_type ON knowledge_entries(user_id, entry_type);
CREATE INDEX idx_knowledge_user_created ON knowledge_entries(user_id, created_at DESC);

-- Partial indexes for specific conditions
CREATE INDEX idx_active_users ON users(id) WHERE last_login > NOW() - INTERVAL '30 days';

-- Full-text search indexes
CREATE INDEX idx_knowledge_content_fts ON knowledge_entries 
  USING gin(to_tsvector('english', content));
```

**Query Optimization**:
```typescript
// Use pagination for large result sets
const getKnowledgeEntries = async (userId: string, page: number = 1, limit: number = 20) => {
  const offset = (page - 1) * limit;
  
  return await db.knowledgeEntries.findMany({
    where: { userId },
    take: limit,
    skip: offset,
    orderBy: { createdAt: 'desc' },
    select: {
      id: true,
      title: true,
      category: true,
      createdAt: true
      // Exclude large fields like 'content'
    }
  });
};

// Use cursor-based pagination for real-time feeds
const getKnowledgeFeed = async (userId: string, cursor?: string, limit: number = 20) => {
  return await db.knowledgeEntries.findMany({
    where: {
      userId,
      ...(cursor && { id: { lt: cursor } })
    },
    take: limit,
    orderBy: { createdAt: 'desc' }
  });
};
```

### 11.4 Async Processing

**Background Jobs**:
```typescript
// Heavy operations moved to background
const processDocumentation = async (url: string, userId: string) => {
  // Queue job instead of processing synchronously
  await docQueue.add('parse', {
    url,
    userId
  }, {
    priority: 2,
    attempts: 3,
    backoff: {
      type: 'exponential',
      delay: 2000
    }
  });
  
  return { status: 'queued', message: 'Processing started' };
};
```

### 11.5 CDN & Asset Optimization

**Static Assets**:
- Serve from CDN (CloudFlare)
- Aggressive caching headers
- Gzip/Brotli compression
- Image optimization (WebP format)
- Code splitting and lazy loading

```typescript
// Webpack configuration for optimization
module.exports = {
  optimization: {
    splitChunks: {
      chunks: 'all',
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          priority: 10
        }
      }
    }
  }
};
```

### 11.6 Monitoring & Auto-Scaling

**Metrics to Monitor**:
- CPU utilization
- Memory usage
- Request latency (p50, p95, p99)
- Error rates
- Database connection pool
- Cache hit ratio
- Queue length

**Auto-Scaling Rules**:
```yaml
# Kubernetes HPA configuration
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api-service
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

### 11.7 Load Testing Strategy

**Tools**: k6, Apache JMeter, Artillery

**Test Scenarios**:
```javascript
// k6 load test script
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '2m', target: 100 },  // Ramp up to 100 users
    { duration: '5m', target: 100 },  // Stay at 100 users
    { duration: '2m', target: 200 },  // Ramp up to 200 users
    { duration: '5m', target: 200 },  // Stay at 200 users
    { duration: '2m', target: 0 },    // Ramp down to 0 users
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'], // 95% of requests under 500ms
    http_req_failed: ['rate<0.01'],   // Error rate under 1%
  },
};

export default function () {
  const payload = JSON.stringify({
    concept: 'React hooks',
    level: 'intermediate'
  });

  const params = {
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${__ENV.API_TOKEN}`
    },
  };

  const res = http.post('https://api.devlearn.ai/v1/concepts/explain', payload, params);
  
  check(res, {
    'status is 200': (r) => r.status === 200,
    'response time < 500ms': (r) => r.timings.duration < 500,
  });

  sleep(1);
}
```

---

## 12. Deployment Plan

### 12.1 Deployment Architecture

**Environment Strategy**:
```
Development → Staging → Production

Development:
- Local Docker Compose
- Shared dev database
- Mock AI services for cost savings

Staging:
- Kubernetes cluster (smaller)
- Production-like configuration
- Real AI services with rate limits

Production:
- Multi-region Kubernetes
- High availability setup
- Full monitoring and alerting
```

### 12.2 Infrastructure as Code

**Terraform Configuration**:
```hcl
# main.tf
provider "aws" {
  region = var.aws_region
}

# VPC
module "vpc" {
  source = "terraform-aws-modules/vpc/aws"
  
  name = "devlearn-vpc"
  cidr = "10.0.0.0/16"
  
  azs             = ["us-east-1a", "us-east-1b", "us-east-1c"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24", "10.0.103.0/24"]
  
  enable_nat_gateway = true
  enable_vpn_gateway = false
}

# EKS Cluster
module "eks" {
  source = "terraform-aws-modules/eks/aws"
  
  cluster_name    = "devlearn-cluster"
  cluster_version = "1.28"
  
  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets
  
  eks_managed_node_groups = {
    general = {
      desired_size = 2
      min_size     = 2
      max_size     = 10
      
      instance_types = ["t3.large"]
    }
  }
}

# RDS PostgreSQL
resource "aws_db_instance" "postgres" {
  identifier        = "devlearn-postgres"
  engine            = "postgres"
  engine_version    = "16.1"
  instance_class    = "db.t3.medium"
  allocated_storage = 100
  
  db_name  = "devlearn"
  username = var.db_username
  password = var.db_password
  
  vpc_security_group_ids = [aws_security_group.rds.id]
  db_subnet_group_name   = aws_db_subnet_group.main.name
  
  backup_retention_period = 7
  multi_az               = true
  skip_final_snapshot    = false
}
```

### 12.3 Kubernetes Deployment

**Deployment Manifest**:
```yaml
# api-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-service
  namespace: devlearn
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api-service
  template:
    metadata:
      labels:
        app: api-service
    spec:
      containers:
      - name: api
        image: devlearn/api-service:latest
        ports:
        - containerPort: 3000
        env:
        - name: NODE_ENV
          value: "production"
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-secrets
              key: url
        - name: OPENAI_API_KEY
          valueFrom:
            secretKeyRef:
              name: ai-secrets
              key: openai-key
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: api-service
  namespace: devlearn
spec:
  selector:
    app: api-service
  ports:
  - protocol: TCP
    port: 80
    targetPort: 3000
  type: LoadBalancer
```

**Ingress Configuration**:
```yaml
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: devlearn-ingress
  namespace: devlearn
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
    nginx.ingress.kubernetes.io/rate-limit: "100"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - api.devlearn.ai
    secretName: devlearn-tls
  rules:
  - host: api.devlearn.ai
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 80
```

### 12.4 CI/CD Pipeline

**GitHub Actions Workflow**:
```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'
          
      - name: Install dependencies
        run: npm ci
        
      - name: Run tests
        run: npm test
        
      - name: Run linter
        run: npm run lint

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2
        
      - name: Login to Docker Hub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
          
      - name: Build and push
        uses: docker/build-push-action@v4
        with:
          context: .
          push: true
          tags: devlearn/api-service:${{ github.sha }},devlearn/api-service:latest
          cache-from: type=registry,ref=devlearn/api-service:latest
          cache-to: type=inline

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1
          
      - name: Update kubeconfig
        run: aws eks update-kubeconfig --name devlearn-cluster
        
      - name: Deploy to Kubernetes
        run: |
          kubectl set image deployment/api-service \
            api=devlearn/api-service:${{ github.sha }} \
            -n devlearn
          kubectl rollout status deployment/api-service -n devlearn
          
      - name: Run smoke tests
        run: |
          kubectl run smoke-test --rm -i --restart=Never \
            --image=curlimages/curl -- \
            curl -f http://api-service/health
```

### 12.5 Database Migration Strategy

**Migration Tool**: Prisma Migrate

```typescript
// prisma/migrations/20260212_initial_schema.sql
-- Create users table
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  -- ... other fields
);

-- Create indexes
CREATE INDEX idx_users_email ON users(email);
```

**Migration Process**:
```bash
# Development
npm run prisma:migrate:dev

# Production (automated in CI/CD)
npm run prisma:migrate:deploy
```

**Rollback Strategy**:
```bash
# Revert last migration
npm run prisma:migrate:resolve --rolled-back <migration_name>

# Database backup before migration
pg_dump devlearn > backup_$(date +%Y%m%d_%H%M%S).sql
```

### 12.6 Monitoring & Observability

**Prometheus Metrics**:
```typescript
// metrics.ts
import { Counter, Histogram, Gauge } from 'prom-client';

export const metrics = {
  httpRequestDuration: new Histogram({
    name: 'http_request_duration_seconds',
    help: 'Duration of HTTP requests in seconds',
    labelNames: ['method', 'route', 'status_code']
  }),
  
  aiRequestsTotal: new Counter({
    name: 'ai_requests_total',
    help: 'Total number of AI API requests',
    labelNames: ['provider', 'model', 'status']
  }),
  
  activeUsers: new Gauge({
    name: 'active_users',
    help: 'Number of currently active users'
  }),
  
  cacheHitRate: new Gauge({
    name: 'cache_hit_rate',
    help: 'Cache hit rate percentage'
  })
};
```

**Grafana Dashboard**:
- Request rate and latency
- Error rates by endpoint
- AI API usage and costs
- Database performance
- Cache hit rates
- Active users

**Alerting Rules**:
```yaml
# prometheus-alerts.yaml
groups:
- name: devlearn-alerts
  rules:
  - alert: HighErrorRate
    expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.05
    for: 5m
    labels:
      severity: critical
    annotations:
      summary: "High error rate detected"
      
  - alert: HighLatency
    expr: histogram_quantile(0.95, http_request_duration_seconds) > 1
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "95th percentile latency above 1s"
      
  - alert: DatabaseConnectionPoolExhausted
    expr: db_connection_pool_active / db_connection_pool_max > 0.9
    for: 2m
    labels:
      severity: critical
    annotations:
      summary: "Database connection pool nearly exhausted"
```

### 12.7 Backup & Disaster Recovery

**Backup Strategy**:
```bash
# Automated daily backups
# PostgreSQL
pg_dump -Fc devlearn > /backups/devlearn_$(date +%Y%m%d).dump

# MongoDB
mongodump --uri="mongodb://..." --out=/backups/mongo_$(date +%Y%m%d)

# Upload to S3
aws s3 cp /backups/ s3://devlearn-backups/ --recursive

# Retention: 30 days
```

**Disaster Recovery Plan**:
1. Database restoration from latest backup (RTO: 1 hour)
2. Application redeployment from Docker images
3. DNS failover to backup region (if multi-region)
4. Data validation and integrity checks

**Recovery Testing**:
- Monthly DR drills
- Automated backup restoration tests
- Documentation of recovery procedures

### 12.8 Blue-Green Deployment

```yaml
# Blue environment (current production)
apiVersion: v1
kind: Service
metadata:
  name: api-service-blue
spec:
  selector:
    app: api-service
    version: blue
  ports:
  - port: 80
    targetPort: 3000

---
# Green environment (new version)
apiVersion: v1
kind: Service
metadata:
  name: api-service-green
spec:
  selector:
    app: api-service
    version: green
  ports:
  - port: 80
    targetPort: 3000

---
# Main service (switch between blue/green)
apiVersion: v1
kind: Service
metadata:
  name: api-service
spec:
  selector:
    app: api-service
    version: blue  # Change to 'green' to switch
  ports:
  - port: 80
    targetPort: 3000
```

**Deployment Process**:
1. Deploy new version to green environment
2. Run smoke tests on green
3. Gradually shift traffic (10% → 50% → 100%)
4. Monitor metrics and error rates
5. Rollback to blue if issues detected
6. Once stable, green becomes new blue

---

## 13. Cost Optimization

### 13.1 AI API Cost Management

**Strategies**:
- Aggressive response caching (24-hour TTL)
- Use GPT-3.5 for simple queries (10x cheaper)
- Implement token budgets per user tier
- Batch similar requests
- Prompt optimization to reduce tokens

**Cost Monitoring**:
```typescript
class CostTracker {
  async trackAIUsage(userId: string, model: string, tokens: number) {
    const costPerToken = {
      'gpt-4': 0.00003,
      'gpt-3.5-turbo': 0.000002
    };
    
    const cost = tokens * costPerToken[model];
    
    await db.aiUsage.create({
      userId,
      model,
      tokens,
      cost,
      timestamp: new Date()
    });
  }
  
  async getUserMonthlyCost(userId: string): Promise<number> {
    const startOfMonth = new Date();
    startOfMonth.setDate(1);
    
    const result = await db.aiUsage.aggregate({
      where: {
        userId,
        timestamp: { gte: startOfMonth }
      },
      _sum: { cost: true }
    });
    
    return result._sum.cost || 0;
  }
}
```

### 13.2 Infrastructure Cost Optimization

- Use spot instances for non-critical workloads
- Auto-scaling to match demand
- Reserved instances for baseline capacity
- S3 lifecycle policies for old data
- CloudFront caching to reduce origin requests

---

## Document Control

**Version**: 1.0  
**Last Updated**: February 12, 2026  
**Status**: Design Phase  
**Next Review**: March 2026

---

*This design document provides the technical blueprint for the DevLearn AI Assistant. It should be reviewed and updated as implementation progresses and new requirements emerge.*
