# Design Document: PartnerAI Platform

## Overview

PartnerAI is a cloud-native, AI-powered mentorship SaaS platform built on a modular monolith architecture that can evolve into microservices at scale. The system leverages modern serverless and container technologies, multi-provider LLM integration, and intelligent caching to deliver personalized mentorship experiences while maintaining cost efficiency and high performance.

**Core Design Principles**:
1. **API-First**: All functionality exposed through well-documented REST APIs
2. **Cloud-Native**: Serverless-first with auto-scaling and pay-per-use economics
3. **AI-Optimized**: Intelligent routing, caching, and prompt engineering to minimize costs
4. **Security-First**: Zero-trust architecture with encryption, authentication, and audit logging
5. **Observable**: Comprehensive monitoring, logging, and tracing for rapid debugging
6. **Cost-Conscious**: Every architectural decision evaluated for cost impact at scale

## Microservices vs Monolith Decision

**Decision: Start with Modular Monolith, Evolve to Microservices**

**Rationale**:

**MVP Phase (0-10K users): Modular Monolith**
- **Faster Development**: Single codebase, shared types, easier refactoring
- **Simpler Operations**: One deployment, one database, fewer moving parts
- **Lower Costs**: No service mesh overhead, reduced infrastructure complexity
- **Team Size**: 2-3 engineers can manage effectively
- **Acceptable Trade-offs**: Scaling limitations acceptable at this stage

**Scale Phase (10K-100K users): Selective Microservices**
- **Extract High-Load Services**: AI inference, notifications, analytics become independent services
- **Independent Scaling**: Scale expensive AI operations separately from CRUD operations
- **Technology Flexibility**: Use Python for AI/ML, Node.js for API, Go for high-throughput services
- **Team Growth**: Multiple teams can own services independently

**Architecture Evolution Path**:
```
Phase 1: Monolith with clear module boundaries
  ↓
Phase 2: Extract AI service (highest cost/load)
  ↓
Phase 3: Extract notification service (async, high volume)
  ↓
Phase 4: Extract analytics service (compute-intensive)
  ↓
Phase 5: Full microservices with API gateway
```

**Module Boundaries in Monolith** (prepare for future extraction):
- `auth-module`: Authentication and authorization
- `user-module`: User profiles and settings
- `goal-module`: Goal and habit management
- `ai-module`: LLM integration and conversation management
- `notification-module`: Reminders and alerts
- `analytics-module`: Data aggregation and insights
- `room-module`: Group AI rooms
- `api-module`: REST API layer

## System Components

### High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         Client Layer                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │  Web App     │  │  Mobile App  │  │  API Clients │          │
│  │  (React)     │  │  (Future)    │  │  (3rd Party) │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      CDN / Edge Layer                            │
│                    (CloudFront / Vercel)                         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      API Gateway Layer                           │
│              (AWS API Gateway + Load Balancer)                   │
│         Rate Limiting │ Auth │ Routing │ Monitoring              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Application Layer                             │
│  ┌────────────────────────────────────────────────────────┐     │
│  │           Modular Monolith (Node.js/TypeScript)        │     │
│  │  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐        │     │
│  │  │ Auth │ │ User │ │ Goal │ │  AI  │ │ Room │        │     │
│  │  │Module│ │Module│ │Module│ │Module│ │Module│        │     │
│  │  └──────┘ └──────┘ └──────┘ └──────┘ └──────┘        │     │
│  │  ┌──────┐ ┌──────┐ ┌──────┐                           │     │
│  │  │Notif │ │Analyt│ │ API  │                           │     │
│  │  │Module│ │Module│ │Module│                           │     │
│  │  └──────┘ └──────┘ └──────┘                           │     │
│  └────────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Data Layer                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │  PostgreSQL  │  │    Redis     │  │   Pinecone   │          │
│  │  (Primary)   │  │   (Cache)    │  │   (Vector)   │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                   External Services Layer                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   OpenAI     │  │   Anthropic  │  │    Stripe    │          │
│  │   (LLM)      │  │    (LLM)     │  │  (Payments)  │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   SendGrid   │  │    Auth0     │  │   DataDog    │          │
│  │   (Email)    │  │   (Auth)     │  │ (Monitoring) │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
```


## Frontend Architecture

### Technology Stack

**Core Framework**: React 18 with TypeScript
- **Reasoning**: Industry standard, large talent pool, excellent ecosystem
- **Type Safety**: TypeScript prevents runtime errors and improves developer experience
- **Concurrent Features**: React 18's concurrent rendering for smooth AI streaming

**State Management**: Zustand
- **Reasoning**: Simpler than Redux, less boilerplate, better performance
- **Use Cases**: User session, UI state, optimistic updates
- **Alternative**: TanStack Query for server state management

**UI Components**: Tailwind CSS + shadcn/ui
- **Reasoning**: Utility-first CSS for rapid development, shadcn for accessible components
- **Customization**: Easy theming for brand identity
- **Performance**: Minimal CSS bundle size with PurgeCSS

**Real-Time Communication**: WebSocket (Socket.io)
- **Use Cases**: Live AI responses (streaming), group chat, notifications
- **Fallback**: Long polling for environments blocking WebSockets

**Build Tool**: Vite
- **Reasoning**: Faster than Webpack, better DX, optimized production builds
- **HMR**: Instant hot module replacement during development

### Application Structure

```
src/
├── components/          # Reusable UI components
│   ├── ui/             # shadcn/ui components
│   ├── chat/           # Chat interface components
│   ├── goals/          # Goal management components
│   ├── habits/         # Habit tracking components
│   └── analytics/      # Dashboard and charts
├── features/           # Feature-based modules
│   ├── auth/           # Authentication flows
│   ├── onboarding/     # User onboarding
│   ├── mentor/         # AI mentor chat
│   ├── goals/          # Goal management
│   ├── habits/         # Habit tracking
│   ├── rooms/          # Group AI rooms
│   └── analytics/      # Analytics dashboard
├── hooks/              # Custom React hooks
├── lib/                # Utilities and helpers
├── services/           # API client and external services
├── stores/             # Zustand stores
├── types/              # TypeScript type definitions
└── App.tsx             # Root component
```

### Key Frontend Features

**AI Response Streaming**:
```typescript
// Stream AI responses token-by-token for better UX
const streamAIResponse = async (message: string) => {
  const response = await fetch('/api/chat/stream', {
    method: 'POST',
    body: JSON.stringify({ message }),
  });
  
  const reader = response.body.getReader();
  const decoder = new TextDecoder();
  
  while (true) {
    const { done, value } = await reader.read();
    if (done) break;
    
    const chunk = decoder.decode(value);
    // Update UI incrementally
    appendToMessage(chunk);
  }
};
```

**Optimistic Updates**:
```typescript
// Update UI immediately, rollback on error
const completeGoal = async (goalId: string) => {
  // Optimistic update
  updateGoalLocally(goalId, { completed: true });
  
  try {
    await api.goals.complete(goalId);
  } catch (error) {
    // Rollback on failure
    updateGoalLocally(goalId, { completed: false });
    showError('Failed to complete goal');
  }
};
```

**Offline Support** (Phase 2):
- Service Worker for offline goal/habit tracking
- IndexedDB for local data persistence
- Sync queue for pending operations

## Backend Architecture

### Technology Stack

**Language & Framework**: Node.js with TypeScript + Express.js
- **Reasoning**: JavaScript ecosystem consistency with frontend, excellent async I/O for AI calls
- **Alternative**: Python with FastAPI (better for ML/AI workloads, consider for Phase 2)

**API Design**: RESTful with OpenAPI 3.0 specification
- **Versioning**: URL-based versioning (`/api/v1/`)
- **Documentation**: Auto-generated from OpenAPI spec using Swagger UI

**Authentication**: Auth0 (managed service)
- **Reasoning**: Reduces security burden, handles OAuth, MFA, session management
- **JWT Tokens**: Stateless authentication with 24-hour expiration
- **Refresh Tokens**: 30-day expiration with rotation

**Background Jobs**: AWS SQS + Lambda workers
- **Use Cases**: Email sending, analytics aggregation, AI batch processing
- **Reasoning**: Serverless, auto-scaling, pay-per-use

### Application Structure

```
src/
├── modules/
│   ├── auth/
│   │   ├── auth.controller.ts
│   │   ├── auth.service.ts
│   │   ├── auth.middleware.ts
│   │   └── auth.types.ts
│   ├── users/
│   │   ├── user.controller.ts
│   │   ├── user.service.ts
│   │   ├── user.repository.ts
│   │   └── user.model.ts
│   ├── goals/
│   ├── habits/
│   ├── ai/
│   │   ├── ai.controller.ts
│   │   ├── ai.service.ts
│   │   ├── llm-provider.ts      # Multi-provider abstraction
│   │   ├── prompt-templates.ts
│   │   ├── context-manager.ts   # Conversation context
│   │   └── cache.service.ts
│   ├── notifications/
│   ├── analytics/
│   └── rooms/
├── shared/
│   ├── database/
│   │   ├── connection.ts
│   │   ├── migrations/
│   │   └── seeds/
│   ├── middleware/
│   │   ├── error-handler.ts
│   │   ├── rate-limiter.ts
│   │   ├── validator.ts
│   │   └── logger.ts
│   ├── utils/
│   └── types/
├── config/
│   ├── database.ts
│   ├── redis.ts
│   ├── llm.ts
│   └── env.ts
└── server.ts
```

### API Structure

**Base URL**: `https://api.partnerai.com/v1`

**Core Endpoints**:

```
Authentication:
POST   /auth/register
POST   /auth/login
POST   /auth/logout
POST   /auth/refresh
GET    /auth/me

Users:
GET    /users/:id
PATCH  /users/:id
DELETE /users/:id
GET    /users/:id/stats

Goals:
GET    /goals
POST   /goals
GET    /goals/:id
PATCH  /goals/:id
DELETE /goals/:id
POST   /goals/:id/complete

Habits:
GET    /habits
POST   /habits
GET    /habits/:id
PATCH  /habits/:id
DELETE /habits/:id
POST   /habits/:id/log

AI Chat:
POST   /chat/message
POST   /chat/stream          # Server-Sent Events
GET    /chat/history
DELETE /chat/history/:id

Roadmaps:
POST   /roadmaps/generate
GET    /roadmaps/:id
PATCH  /roadmaps/:id/progress

Rooms:
GET    /rooms
POST   /rooms
GET    /rooms/:id
POST   /rooms/:id/join
POST   /rooms/:id/leave
POST   /rooms/:id/messages
GET    /rooms/:id/messages

Analytics:
GET    /analytics/dashboard
GET    /analytics/goals
GET    /analytics/habits
GET    /analytics/insights

Notifications:
GET    /notifications
PATCH  /notifications/:id/read
POST   /notifications/preferences
```

**Response Format**:
```json
{
  "success": true,
  "data": { ... },
  "meta": {
    "timestamp": "2024-01-15T10:30:00Z",
    "requestId": "req_abc123"
  }
}
```

**Error Format**:
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": [
      {
        "field": "email",
        "message": "Invalid email format"
      }
    ]
  },
  "meta": {
    "timestamp": "2024-01-15T10:30:00Z",
    "requestId": "req_abc123"
  }
}
```


## Database Design

### Primary Database: PostgreSQL

**Schema Design**:

```sql
-- Users table
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  auth_provider VARCHAR(50) NOT NULL, -- 'email', 'google', 'github'
  auth_provider_id VARCHAR(255),
  full_name VARCHAR(255),
  role VARCHAR(50) NOT NULL, -- 'student', 'developer', 'founder'
  subscription_tier VARCHAR(50) DEFAULT 'free', -- 'free', 'pro', 'team', 'enterprise'
  subscription_status VARCHAR(50) DEFAULT 'active',
  stripe_customer_id VARCHAR(255),
  onboarding_completed BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  deleted_at TIMESTAMP
);

-- User profiles (extended data)
CREATE TABLE user_profiles (
  user_id UUID PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
  timezone VARCHAR(50) DEFAULT 'UTC',
  language VARCHAR(10) DEFAULT 'en',
  notification_preferences JSONB DEFAULT '{}',
  ai_preferences JSONB DEFAULT '{}', -- AI personality, verbosity, etc.
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Goals table
CREATE TABLE goals (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  title VARCHAR(500) NOT NULL,
  description TEXT,
  status VARCHAR(50) DEFAULT 'active', -- 'active', 'completed', 'archived'
  priority INTEGER DEFAULT 0, -- 0=low, 1=medium, 2=high
  deadline TIMESTAMP,
  completed_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_user_status (user_id, status),
  INDEX idx_deadline (deadline)
);

-- Habits table
CREATE TABLE habits (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  frequency VARCHAR(50) DEFAULT 'daily', -- 'daily', 'weekly', 'custom'
  frequency_config JSONB, -- For custom frequencies
  current_streak INTEGER DEFAULT 0,
  longest_streak INTEGER DEFAULT 0,
  total_completions INTEGER DEFAULT 0,
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_user_active (user_id, is_active)
);

-- Habit logs (tracking completions)
CREATE TABLE habit_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  habit_id UUID NOT NULL REFERENCES habits(id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  completed_at TIMESTAMP DEFAULT NOW(),
  notes TEXT,
  INDEX idx_habit_date (habit_id, completed_at),
  INDEX idx_user_date (user_id, completed_at)
);

-- Conversations (AI chat sessions)
CREATE TABLE conversations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  title VARCHAR(255), -- Auto-generated or user-defined
  context_summary TEXT, -- Summarized context for long conversations
  message_count INTEGER DEFAULT 0,
  last_message_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_user_updated (user_id, updated_at DESC)
);

-- Messages (individual chat messages)
CREATE TABLE messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  conversation_id UUID NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  role VARCHAR(50) NOT NULL, -- 'user', 'assistant', 'system'
  content TEXT NOT NULL,
  tokens_used INTEGER,
  model_used VARCHAR(100),
  cost_usd DECIMAL(10, 6),
  metadata JSONB, -- Prompt version, temperature, etc.
  created_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_conversation (conversation_id, created_at),
  INDEX idx_user_date (user_id, created_at DESC)
);

-- Roadmaps (learning paths)
CREATE TABLE roadmaps (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  skill_level VARCHAR(50), -- 'beginner', 'intermediate', 'advanced'
  estimated_duration_weeks INTEGER,
  structure JSONB NOT NULL, -- Milestones, resources, etc.
  progress_percentage INTEGER DEFAULT 0,
  status VARCHAR(50) DEFAULT 'active',
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_user_status (user_id, status)
);

-- Rooms (group AI chat rooms)
CREATE TABLE rooms (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  creator_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  topic VARCHAR(255),
  visibility VARCHAR(50) DEFAULT 'private', -- 'public', 'private'
  max_participants INTEGER DEFAULT 50,
  participant_count INTEGER DEFAULT 1,
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_visibility_active (visibility, is_active)
);

-- Room participants
CREATE TABLE room_participants (
  room_id UUID NOT NULL REFERENCES rooms(id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  role VARCHAR(50) DEFAULT 'member', -- 'creator', 'moderator', 'member'
  joined_at TIMESTAMP DEFAULT NOW(),
  last_read_at TIMESTAMP,
  PRIMARY KEY (room_id, user_id),
  INDEX idx_user_rooms (user_id, joined_at DESC)
);

-- Room messages
CREATE TABLE room_messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  room_id UUID NOT NULL REFERENCES rooms(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id) ON DELETE SET NULL, -- NULL for AI messages
  role VARCHAR(50) NOT NULL, -- 'user', 'assistant'
  content TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_room_created (room_id, created_at DESC)
);

-- Notifications/Reminders
CREATE TABLE notifications (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  type VARCHAR(50) NOT NULL, -- 'reminder', 'goal_due', 'habit_due', 'room_message'
  title VARCHAR(255) NOT NULL,
  content TEXT,
  related_entity_type VARCHAR(50), -- 'goal', 'habit', 'room'
  related_entity_id UUID,
  scheduled_for TIMESTAMP,
  delivered_at TIMESTAMP,
  read_at TIMESTAMP,
  status VARCHAR(50) DEFAULT 'pending', -- 'pending', 'delivered', 'failed'
  delivery_method VARCHAR(50) DEFAULT 'in_app', -- 'in_app', 'email', 'push'
  created_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_user_scheduled (user_id, scheduled_for),
  INDEX idx_status_scheduled (status, scheduled_for)
);

-- API keys (for developer access)
CREATE TABLE api_keys (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  key_hash VARCHAR(255) NOT NULL UNIQUE,
  name VARCHAR(255),
  last_used_at TIMESTAMP,
  expires_at TIMESTAMP,
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_user_active (user_id, is_active)
);

-- Usage tracking (for billing and rate limiting)
CREATE TABLE usage_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  resource_type VARCHAR(50) NOT NULL, -- 'ai_message', 'api_call', 'storage'
  quantity INTEGER DEFAULT 1,
  cost_usd DECIMAL(10, 6),
  metadata JSONB,
  created_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_user_date (user_id, created_at),
  INDEX idx_date (created_at) -- For aggregation queries
);
```

**Indexing Strategy**:
- Primary keys: UUID for distributed scalability
- Foreign keys: All indexed for join performance
- Composite indexes: For common query patterns (user_id + status, user_id + date)
- Partial indexes: For active records only (WHERE is_active = true)

**Data Retention**:
- Messages: Keep last 90 days in hot storage, archive older to S3
- Usage logs: Aggregate daily, keep raw logs for 30 days
- Deleted users: Soft delete with 30-day grace period, then hard delete

### Cache Layer: Redis

**Use Cases**:

1. **Session Storage**:
```
Key: session:{sessionId}
Value: { userId, expiresAt, ... }
TTL: 24 hours
```

2. **Rate Limiting**:
```
Key: ratelimit:{userId}:{endpoint}
Value: request count
TTL: 1 minute/hour (depending on limit)
```

3. **AI Response Caching**:
```
Key: ai:cache:{hash(prompt+context)}
Value: { response, model, timestamp }
TTL: 1 hour
```

4. **User Context Cache**:
```
Key: user:context:{userId}
Value: { goals, habits, recent_messages }
TTL: 15 minutes
```

5. **Leaderboards/Stats** (Phase 2):
```
Key: leaderboard:streaks
Type: Sorted Set
Members: userId, Score: streak_count
```

**Redis Configuration**:
- **Persistence**: RDB snapshots every 5 minutes + AOF for durability
- **Eviction Policy**: allkeys-lru (least recently used)
- **Max Memory**: 2GB for MVP, scale to 16GB at 10K users
- **Clustering**: Single instance for MVP, Redis Cluster for scale


### Vector Database: Pinecone

**Use Cases**:

1. **Semantic Search** (Phase 2):
   - Search past conversations by meaning, not keywords
   - Find similar goals/habits from other users (anonymized)

2. **RAG (Retrieval-Augmented Generation)** (Phase 3):
   - User's personal knowledge base (documents, notes, code)
   - Retrieve relevant context before generating AI responses

3. **Recommendation Engine** (Phase 3):
   - Suggest relevant learning resources
   - Match users with similar goals for AI rooms

**Schema Design**:

```typescript
// Conversation embeddings
{
  id: "msg_abc123",
  values: [0.1, 0.2, ...], // 1536-dim vector (OpenAI embedding)
  metadata: {
    userId: "user_xyz",
    conversationId: "conv_123",
    content: "How do I learn system design?",
    timestamp: "2024-01-15T10:30:00Z",
    role: "user"
  }
}

// Knowledge base embeddings (Phase 3)
{
  id: "doc_abc123",
  values: [0.1, 0.2, ...],
  metadata: {
    userId: "user_xyz",
    documentType: "note", // 'note', 'code', 'article'
    title: "System Design Notes",
    source: "user_upload",
    timestamp: "2024-01-15T10:30:00Z"
  }
}
```

**Configuration**:
- **Dimensions**: 1536 (OpenAI text-embedding-3-small)
- **Metric**: Cosine similarity
- **Index Type**: Starter (1M vectors) → Standard (10M vectors)
- **Namespaces**: Separate by user for data isolation

## Authentication & Authorization

### Authentication Flow

**JWT-Based Authentication with Auth0**:

```
1. User initiates login (email/password or OAuth)
   ↓
2. Auth0 validates credentials
   ↓
3. Auth0 returns access token (JWT) + refresh token
   ↓
4. Client stores tokens (httpOnly cookie for refresh, memory for access)
   ↓
5. Client includes access token in Authorization header
   ↓
6. API validates JWT signature and expiration
   ↓
7. API extracts userId from token and processes request
```

**Token Structure**:

```json
// Access Token (JWT)
{
  "sub": "auth0|user_abc123",
  "email": "user@example.com",
  "aud": "https://api.partnerai.com",
  "iss": "https://partnerai.auth0.com/",
  "exp": 1705324800,
  "iat": 1705238400,
  "scope": "read:profile write:goals"
}
```

**Refresh Token Flow**:
- Access token expires after 24 hours
- Refresh token valid for 30 days
- Client automatically refreshes access token when expired
- Refresh token rotation: New refresh token issued on each refresh

### Authorization Model

**Role-Based Access Control (RBAC)**:

```typescript
enum UserRole {
  FREE = 'free',
  PRO = 'pro',
  TEAM = 'team',
  ENTERPRISE = 'enterprise',
  ADMIN = 'admin'
}

enum Permission {
  // Goals
  CREATE_GOAL = 'create:goal',
  READ_GOAL = 'read:goal',
  UPDATE_GOAL = 'update:goal',
  DELETE_GOAL = 'delete:goal',
  
  // AI
  SEND_AI_MESSAGE = 'send:ai_message',
  STREAM_AI_RESPONSE = 'stream:ai_response',
  GENERATE_ROADMAP = 'generate:roadmap',
  
  // Rooms
  CREATE_ROOM = 'create:room',
  JOIN_PUBLIC_ROOM = 'join:public_room',
  CREATE_PRIVATE_ROOM = 'create:private_room',
  
  // API
  USE_API = 'use:api',
  
  // Admin
  VIEW_ALL_USERS = 'view:all_users',
  MANAGE_SUBSCRIPTIONS = 'manage:subscriptions'
}

const rolePermissions: Record<UserRole, Permission[]> = {
  [UserRole.FREE]: [
    Permission.CREATE_GOAL,
    Permission.READ_GOAL,
    Permission.UPDATE_GOAL,
    Permission.DELETE_GOAL,
    Permission.SEND_AI_MESSAGE,
    Permission.JOIN_PUBLIC_ROOM
  ],
  [UserRole.PRO]: [
    ...rolePermissions[UserRole.FREE],
    Permission.STREAM_AI_RESPONSE,
    Permission.GENERATE_ROADMAP,
    Permission.CREATE_PRIVATE_ROOM,
    Permission.USE_API
  ],
  [UserRole.TEAM]: [
    ...rolePermissions[UserRole.PRO],
    Permission.CREATE_ROOM
  ],
  [UserRole.ENTERPRISE]: [
    ...rolePermissions[UserRole.TEAM]
  ],
  [UserRole.ADMIN]: [
    ...Object.values(Permission)
  ]
};
```

**Resource-Level Authorization**:

```typescript
// Middleware to check resource ownership
const authorizeResourceAccess = async (
  req: Request,
  res: Response,
  next: NextFunction
) => {
  const { userId } = req.auth; // From JWT
  const { goalId } = req.params;
  
  const goal = await goalRepository.findById(goalId);
  
  if (!goal) {
    return res.status(404).json({ error: 'Goal not found' });
  }
  
  if (goal.userId !== userId && !req.auth.isAdmin) {
    return res.status(403).json({ error: 'Forbidden' });
  }
  
  req.resource = goal;
  next();
};
```

**Rate Limiting by Tier**:

```typescript
const rateLimits: Record<UserRole, RateLimitConfig> = {
  [UserRole.FREE]: {
    aiMessages: { limit: 50, window: '1d' },
    apiCalls: { limit: 0, window: '1h' },
    roomCreation: { limit: 0, window: '1d' }
  },
  [UserRole.PRO]: {
    aiMessages: { limit: 500, window: '1d' },
    apiCalls: { limit: 1000, window: '1h' },
    roomCreation: { limit: 5, window: '1d' }
  },
  [UserRole.TEAM]: {
    aiMessages: { limit: 2000, window: '1d' },
    apiCalls: { limit: 5000, window: '1h' },
    roomCreation: { limit: 20, window: '1d' }
  },
  [UserRole.ENTERPRISE]: {
    aiMessages: { limit: 10000, window: '1d' },
    apiCalls: { limit: 50000, window: '1h' },
    roomCreation: { limit: 100, window: '1d' }
  }
};
```

## LLM Integration Layer

### Multi-Provider Architecture

**Provider Abstraction**:

```typescript
interface LLMProvider {
  name: string;
  generateResponse(params: GenerateParams): Promise<LLMResponse>;
  streamResponse(params: GenerateParams): AsyncGenerator<string>;
  estimateCost(params: GenerateParams): number;
  checkAvailability(): Promise<boolean>;
}

interface GenerateParams {
  messages: Message[];
  model: string;
  temperature?: number;
  maxTokens?: number;
  systemPrompt?: string;
}

interface LLMResponse {
  content: string;
  model: string;
  tokensUsed: number;
  costUSD: number;
  finishReason: string;
}
```

**Provider Implementations**:

```typescript
class OpenAIProvider implements LLMProvider {
  name = 'openai';
  
  async generateResponse(params: GenerateParams): Promise<LLMResponse> {
    const response = await openai.chat.completions.create({
      model: params.model,
      messages: params.messages,
      temperature: params.temperature ?? 0.7,
      max_tokens: params.maxTokens
    });
    
    return {
      content: response.choices[0].message.content,
      model: response.model,
      tokensUsed: response.usage.total_tokens,
      costUSD: this.calculateCost(response),
      finishReason: response.choices[0].finish_reason
    };
  }
  
  async *streamResponse(params: GenerateParams): AsyncGenerator<string> {
    const stream = await openai.chat.completions.create({
      model: params.model,
      messages: params.messages,
      stream: true
    });
    
    for await (const chunk of stream) {
      const content = chunk.choices[0]?.delta?.content;
      if (content) yield content;
    }
  }
  
  private calculateCost(response: any): number {
    const pricing = {
      'gpt-4-turbo': { input: 0.01, output: 0.03 }, // per 1K tokens
      'gpt-3.5-turbo': { input: 0.0005, output: 0.0015 }
    };
    
    const model = response.model;
    const inputTokens = response.usage.prompt_tokens;
    const outputTokens = response.usage.completion_tokens;
    
    return (
      (inputTokens / 1000) * pricing[model].input +
      (outputTokens / 1000) * pricing[model].output
    );
  }
}

class AnthropicProvider implements LLMProvider {
  name = 'anthropic';
  
  async generateResponse(params: GenerateParams): Promise<LLMResponse> {
    const response = await anthropic.messages.create({
      model: params.model,
      messages: params.messages,
      max_tokens: params.maxTokens ?? 4096,
      temperature: params.temperature ?? 0.7
    });
    
    return {
      content: response.content[0].text,
      model: response.model,
      tokensUsed: response.usage.input_tokens + response.usage.output_tokens,
      costUSD: this.calculateCost(response),
      finishReason: response.stop_reason
    };
  }
  
  // ... similar implementation
}
```

**Intelligent Routing**:

```typescript
class LLMRouter {
  private providers: Map<string, LLMProvider>;
  private cache: CacheService;
  
  async route(params: GenerateParams): Promise<LLMResponse> {
    // 1. Check cache first
    const cacheKey = this.generateCacheKey(params);
    const cached = await this.cache.get(cacheKey);
    if (cached) return cached;
    
    // 2. Classify query complexity
    const complexity = this.classifyComplexity(params.messages);
    
    // 3. Select provider and model based on complexity and cost
    const { provider, model } = this.selectProvider(complexity);
    
    // 4. Generate response with fallback
    try {
      const response = await provider.generateResponse({
        ...params,
        model
      });
      
      // 5. Cache response
      await this.cache.set(cacheKey, response, 3600); // 1 hour TTL
      
      return response;
    } catch (error) {
      // Fallback to secondary provider
      return this.fallbackGenerate(params);
    }
  }
  
  private classifyComplexity(messages: Message[]): 'simple' | 'medium' | 'complex' {
    const lastMessage = messages[messages.length - 1].content;
    const wordCount = lastMessage.split(' ').length;
    const hasCodeBlock = lastMessage.includes('```');
    const conversationLength = messages.length;
    
    if (wordCount < 20 && !hasCodeBlock && conversationLength < 5) {
      return 'simple';
    } else if (wordCount > 100 || hasCodeBlock || conversationLength > 10) {
      return 'complex';
    }
    return 'medium';
  }
  
  private selectProvider(complexity: string): { provider: LLMProvider, model: string } {
    switch (complexity) {
      case 'simple':
        return { provider: this.providers.get('openai'), model: 'gpt-3.5-turbo' };
      case 'medium':
        return { provider: this.providers.get('openai'), model: 'gpt-4-turbo' };
      case 'complex':
        return { provider: this.providers.get('anthropic'), model: 'claude-3-opus' };
    }
  }
}
```


## Prompt Engineering Strategy

### System Prompts by User Role

**Base System Prompt**:
```
You are PartnerAI, an intelligent mentor assistant designed to help users achieve their goals through personalized guidance, accountability, and actionable advice.

Core Principles:
1. Be supportive and encouraging, but honest and direct
2. Provide specific, actionable advice rather than generic platitudes
3. Ask clarifying questions when context is missing
4. Reference the user's goals, habits, and progress when relevant
5. Adapt your communication style to the user's preferences
6. Celebrate wins and help users learn from setbacks

Current Context:
- User: {userName}
- Role: {userRole}
- Active Goals: {goalCount}
- Current Streaks: {habitStreaks}
- Recent Progress: {recentAchievements}
```

**Role-Specific Augmentations**:

```typescript
const rolePrompts = {
  student: `
    You're mentoring a student focused on learning and academic success.
    - Emphasize learning strategies, time management, and exam preparation
    - Suggest study techniques and resource recommendations
    - Help break down complex topics into manageable chunks
    - Encourage consistent practice and spaced repetition
  `,
  
  developer: `
    You're mentoring a software developer focused on technical growth.
    - Provide coding best practices and architectural guidance
    - Suggest learning resources for new technologies
    - Help with debugging approaches and problem-solving strategies
    - Encourage building projects and contributing to open source
    - Reference industry standards and career progression paths
  `,
  
  founder: `
    You're mentoring a startup founder focused on building and scaling a business.
    - Provide strategic advice on product, market, and growth
    - Help with prioritization and decision-making frameworks
    - Suggest resources for fundraising, hiring, and operations
    - Encourage validated learning and customer feedback
    - Reference startup best practices and founder experiences
  `
};
```

### Dynamic Context Injection

**Context Builder**:

```typescript
class ContextBuilder {
  async buildContext(userId: string): Promise<string> {
    const [user, goals, habits, recentMessages] = await Promise.all([
      userService.getUser(userId),
      goalService.getActiveGoals(userId),
      habitService.getActiveHabits(userId),
      messageService.getRecentMessages(userId, 10)
    ]);
    
    const context = {
      user: {
        name: user.fullName,
        role: user.role,
        timezone: user.profile.timezone,
        preferences: user.profile.aiPreferences
      },
      goals: goals.map(g => ({
        title: g.title,
        deadline: g.deadline,
        priority: g.priority
      })),
      habits: habits.map(h => ({
        name: h.name,
        currentStreak: h.currentStreak,
        frequency: h.frequency
      })),
      recentActivity: this.summarizeActivity(recentMessages)
    };
    
    return this.formatContext(context);
  }
  
  private formatContext(context: any): string {
    return `
User Profile:
- Name: ${context.user.name}
- Role: ${context.user.role}
- Timezone: ${context.user.timezone}

Active Goals (${context.goals.length}):
${context.goals.map(g => `- ${g.title} (Priority: ${g.priority}, Due: ${g.deadline})`).join('\n')}

Active Habits (${context.habits.length}):
${context.habits.map(h => `- ${h.name} (${h.currentStreak} day streak)`).join('\n')}

Recent Activity:
${context.recentActivity}
    `.trim();
  }
}
```

### Prompt Templates

**Goal Setting Assistance**:
```
User wants to set a new goal. Help them:
1. Clarify the goal with SMART criteria (Specific, Measurable, Achievable, Relevant, Time-bound)
2. Break it down into smaller milestones if it's large
3. Suggest a realistic timeline based on their current commitments
4. Recommend related habits that support this goal

User's request: {userMessage}
```

**Daily Check-in**:
```
Conduct a daily check-in with the user:
1. Review their goals for today
2. Ask about progress on active habits
3. Identify any blockers or challenges
4. Provide encouragement and specific next steps
5. Suggest one priority action for today

Keep the tone conversational and supportive, not interrogative.
```

**Learning Roadmap Generation**:
```
Generate a personalized learning roadmap for: {topic}

User Context:
- Current skill level: {skillLevel}
- Available time: {hoursPerWeek} hours/week
- Learning style: {learningStyle}
- Goals: {relatedGoals}

Create a structured plan with:
1. Prerequisites (if any)
2. Core concepts to master (in order)
3. Recommended resources (courses, books, projects)
4. Milestones with estimated timeframes
5. Practice exercises and projects
6. Assessment checkpoints

Format as a JSON structure that can be saved as a roadmap.
```

### Conversation Memory Management

**Token Budget Management**:

```typescript
class ConversationManager {
  private readonly MAX_CONTEXT_TOKENS = 8000; // Reserve tokens for response
  private readonly SUMMARY_THRESHOLD = 10; // Messages before summarization
  
  async prepareMessages(conversationId: string): Promise<Message[]> {
    const messages = await messageRepository.getByConversation(conversationId);
    
    if (messages.length <= this.SUMMARY_THRESHOLD) {
      return messages;
    }
    
    // Summarize older messages, keep recent ones
    const recentMessages = messages.slice(-5);
    const olderMessages = messages.slice(0, -5);
    
    const summary = await this.summarizeMessages(olderMessages);
    
    return [
      { role: 'system', content: `Previous conversation summary: ${summary}` },
      ...recentMessages
    ];
  }
  
  private async summarizeMessages(messages: Message[]): Promise<string> {
    const summaryPrompt = `
      Summarize the following conversation, preserving:
      - Key topics discussed
      - Important decisions or commitments made
      - User's current challenges or blockers
      - Relevant context for future conversations
      
      Conversation:
      ${messages.map(m => `${m.role}: ${m.content}`).join('\n')}
    `;
    
    const response = await llmRouter.route({
      messages: [{ role: 'user', content: summaryPrompt }],
      model: 'gpt-3.5-turbo', // Use cheaper model for summarization
      temperature: 0.3
    });
    
    return response.content;
  }
}
```

## Memory Design

### Short-Term Memory (Session-Based)

**Redis-Backed Session Store**:

```typescript
interface SessionMemory {
  userId: string;
  conversationId: string;
  context: {
    currentTopic: string;
    mentionedGoals: string[];
    mentionedHabits: string[];
    userMood: 'positive' | 'neutral' | 'struggling';
    lastInteraction: Date;
  };
  temporaryData: Record<string, any>; // For multi-turn interactions
}

class ShortTermMemory {
  private redis: Redis;
  private TTL = 3600; // 1 hour
  
  async store(userId: string, memory: SessionMemory): Promise<void> {
    const key = `session:${userId}`;
    await this.redis.setex(key, this.TTL, JSON.stringify(memory));
  }
  
  async retrieve(userId: string): Promise<SessionMemory | null> {
    const key = `session:${userId}`;
    const data = await this.redis.get(key);
    return data ? JSON.parse(data) : null;
  }
  
  async extend(userId: string): Promise<void> {
    const key = `session:${userId}`;
    await this.redis.expire(key, this.TTL);
  }
}
```

### Long-Term Memory (Database-Backed)

**Persistent User Context**:

```typescript
interface LongTermMemory {
  userId: string;
  profile: {
    learningStyle: string;
    communicationPreferences: string;
    topicsOfInterest: string[];
    expertiseAreas: string[];
  };
  history: {
    totalGoalsCompleted: number;
    longestHabitStreak: number;
    preferredGoalTypes: string[];
    commonChallenges: string[];
  };
  insights: {
    productivityPatterns: string; // "Most productive in mornings"
    motivationTriggers: string[]; // What keeps them engaged
    learningPace: string; // "Fast learner" vs "Prefers deep dives"
  };
  lastUpdated: Date;
}

class LongTermMemory {
  async buildProfile(userId: string): Promise<LongTermMemory> {
    // Aggregate data from multiple sources
    const [goals, habits, messages, analytics] = await Promise.all([
      goalRepository.getUserGoals(userId),
      habitRepository.getUserHabits(userId),
      messageRepository.getUserMessages(userId),
      analyticsService.getUserInsights(userId)
    ]);
    
    return {
      userId,
      profile: this.extractProfile(messages),
      history: this.aggregateHistory(goals, habits),
      insights: this.generateInsights(analytics),
      lastUpdated: new Date()
    };
  }
  
  private extractProfile(messages: Message[]): any {
    // Use LLM to extract user preferences from conversations
    // This runs periodically (e.g., weekly) to update profile
  }
  
  private aggregateHistory(goals: Goal[], habits: Habit[]): any {
    return {
      totalGoalsCompleted: goals.filter(g => g.status === 'completed').length,
      longestHabitStreak: Math.max(...habits.map(h => h.longestStreak)),
      preferredGoalTypes: this.categorizeGoals(goals),
      commonChallenges: this.identifyChallenges(goals)
    };
  }
}
```

### Memory Retrieval Strategy

**Hybrid Approach**:

```typescript
class MemoryRetrieval {
  async getRelevantMemory(userId: string, currentMessage: string): Promise<string> {
    // 1. Get short-term memory (current session)
    const sessionMemory = await shortTermMemory.retrieve(userId);
    
    // 2. Get long-term profile
    const profile = await longTermMemory.getProfile(userId);
    
    // 3. Semantic search for relevant past conversations (Phase 2)
    const relevantPastConversations = await this.semanticSearch(
      userId,
      currentMessage,
      limit: 3
    );
    
    // 4. Combine into context
    return this.formatMemoryContext({
      session: sessionMemory,
      profile,
      pastConversations: relevantPastConversations
    });
  }
  
  private async semanticSearch(
    userId: string,
    query: string,
    limit: number
  ): Promise<Message[]> {
    // Generate embedding for current message
    const queryEmbedding = await embeddingService.generate(query);
    
    // Search vector database
    const results = await pinecone.query({
      vector: queryEmbedding,
      filter: { userId },
      topK: limit
    });
    
    // Fetch full messages
    return messageRepository.getByIds(results.matches.map(m => m.id));
  }
}
```


## Reminder & Notification System Design

### Architecture

**Event-Driven Notification Pipeline**:

```
Event Source → Event Queue (SQS) → Processor (Lambda) → Delivery Service → User
```

**Components**:

1. **Event Producers**: Generate notification events
   - Scheduled reminders (cron jobs)
   - Goal deadlines (database triggers)
   - Habit due times (scheduled tasks)
   - Room messages (real-time events)

2. **Event Queue**: AWS SQS for reliable delivery
   - Standard queue for non-critical notifications
   - FIFO queue for ordered notifications (e.g., conversation threads)

3. **Notification Processor**: Lambda function
   - Deduplicates notifications
   - Applies user preferences
   - Batches notifications to reduce spam
   - Routes to appropriate delivery channel

4. **Delivery Services**:
   - In-app: WebSocket push
   - Email: SendGrid
   - Push notifications: Firebase Cloud Messaging (Phase 2)

### Notification Types

```typescript
enum NotificationType {
  GOAL_REMINDER = 'goal_reminder',
  GOAL_DUE_SOON = 'goal_due_soon',
  GOAL_OVERDUE = 'goal_overdue',
  HABIT_REMINDER = 'habit_reminder',
  HABIT_STREAK_MILESTONE = 'habit_streak_milestone',
  HABIT_STREAK_BROKEN = 'habit_streak_broken',
  ROOM_MESSAGE = 'room_message',
  ROOM_MENTION = 'room_mention',
  DAILY_CHECKIN = 'daily_checkin',
  WEEKLY_SUMMARY = 'weekly_summary',
  ACHIEVEMENT_UNLOCKED = 'achievement_unlocked'
}

interface NotificationEvent {
  id: string;
  userId: string;
  type: NotificationType;
  priority: 'low' | 'medium' | 'high';
  title: string;
  content: string;
  relatedEntityType?: string;
  relatedEntityId?: string;
  scheduledFor: Date;
  metadata?: Record<string, any>;
}
```

### Scheduling System

**Cron-Based Scheduler** (AWS EventBridge):

```typescript
// Daily check-in reminders
const dailyCheckinSchedule = {
  schedule: 'cron(0 9 * * ? *)', // 9 AM daily
  handler: async () => {
    const users = await userRepository.getActiveUsers();
    
    for (const user of users) {
      const timezone = user.profile.timezone;
      const localTime = convertToTimezone(new Date(), timezone);
      
      if (localTime.getHours() === 9) {
        await notificationService.schedule({
          userId: user.id,
          type: NotificationType.DAILY_CHECKIN,
          priority: 'medium',
          title: 'Good morning! Ready to tackle today?',
          content: 'Let\'s review your goals and plan your day.',
          scheduledFor: new Date()
        });
      }
    }
  }
};

// Habit reminders
const habitReminderSchedule = {
  schedule: 'rate(15 minutes)', // Check every 15 minutes
  handler: async () => {
    const dueHabits = await habitRepository.getDueHabits();
    
    for (const habit of dueHabits) {
      await notificationService.schedule({
        userId: habit.userId,
        type: NotificationType.HABIT_REMINDER,
        priority: 'high',
        title: `Time for: ${habit.name}`,
        content: `Keep your ${habit.currentStreak} day streak going!`,
        relatedEntityType: 'habit',
        relatedEntityId: habit.id,
        scheduledFor: new Date()
      });
    }
  }
};
```

### User Preferences

```typescript
interface NotificationPreferences {
  channels: {
    inApp: boolean;
    email: boolean;
    push: boolean;
  };
  types: {
    [key in NotificationType]: {
      enabled: boolean;
      channels: ('inApp' | 'email' | 'push')[];
      quietHours?: {
        start: string; // "22:00"
        end: string;   // "08:00"
      };
    };
  };
  batching: {
    enabled: boolean;
    windowMinutes: number; // Batch notifications within this window
  };
  digest: {
    enabled: boolean;
    frequency: 'daily' | 'weekly';
    time: string; // "09:00"
  };
}
```

### Batching Logic

```typescript
class NotificationBatcher {
  private readonly BATCH_WINDOW = 15 * 60 * 1000; // 15 minutes
  
  async process(userId: string, notification: NotificationEvent): Promise<void> {
    const preferences = await userRepository.getNotificationPreferences(userId);
    
    if (!preferences.batching.enabled) {
      return this.deliverImmediately(notification);
    }
    
    // Check for pending notifications in batch window
    const pending = await this.getPendingNotifications(
      userId,
      Date.now() - this.BATCH_WINDOW
    );
    
    if (pending.length === 0) {
      // First notification in window, schedule delivery
      await this.scheduleBatchDelivery(userId, notification);
    } else {
      // Add to existing batch
      await this.addToBatch(userId, notification);
    }
  }
  
  private async deliverBatch(userId: string, notifications: NotificationEvent[]): Promise<void> {
    const grouped = this.groupByType(notifications);
    
    const summary = {
      title: `You have ${notifications.length} updates`,
      content: this.formatBatchContent(grouped),
      notifications
    };
    
    await deliveryService.send(userId, summary);
  }
  
  private formatBatchContent(grouped: Map<NotificationType, NotificationEvent[]>): string {
    const lines: string[] = [];
    
    for (const [type, notifications] of grouped) {
      lines.push(`${notifications.length} ${this.getTypeLabel(type)}`);
    }
    
    return lines.join('\n');
  }
}
```

### Delivery Reliability

**Retry Strategy**:

```typescript
class NotificationDelivery {
  private readonly MAX_RETRIES = 3;
  private readonly RETRY_DELAYS = [60, 300, 900]; // 1min, 5min, 15min
  
  async deliver(notification: NotificationEvent, attempt: number = 0): Promise<void> {
    try {
      await this.send(notification);
      await this.markDelivered(notification.id);
    } catch (error) {
      if (attempt < this.MAX_RETRIES) {
        const delay = this.RETRY_DELAYS[attempt];
        await this.scheduleRetry(notification, attempt + 1, delay);
      } else {
        await this.markFailed(notification.id, error);
        await this.alertOps(notification, error);
      }
    }
  }
  
  private async send(notification: NotificationEvent): Promise<void> {
    const user = await userRepository.getUser(notification.userId);
    const preferences = user.profile.notificationPreferences;
    
    const channels = preferences.types[notification.type]?.channels || ['inApp'];
    
    await Promise.all(
      channels.map(channel => this.sendToChannel(channel, notification))
    );
  }
  
  private async sendToChannel(
    channel: string,
    notification: NotificationEvent
  ): Promise<void> {
    switch (channel) {
      case 'inApp':
        await websocketService.send(notification.userId, notification);
        break;
      case 'email':
        await emailService.send(notification.userId, notification);
        break;
      case 'push':
        await pushService.send(notification.userId, notification);
        break;
    }
  }
}
```

## Group AI Room Design

### Real-Time Architecture

**WebSocket-Based Communication**:

```
Client ←→ WebSocket Gateway ←→ Room Service ←→ Database
                ↓
           AI Service (for @mentions)
```

**Room State Management**:

```typescript
interface RoomState {
  roomId: string;
  participants: Map<string, ParticipantInfo>;
  messageBuffer: Message[];
  aiContext: {
    conversationSummary: string;
    activeTopics: string[];
    lastAIResponse: Date;
  };
}

interface ParticipantInfo {
  userId: string;
  userName: string;
  role: 'creator' | 'moderator' | 'member';
  joinedAt: Date;
  lastSeen: Date;
  isTyping: boolean;
}

class RoomManager {
  private rooms: Map<string, RoomState> = new Map();
  
  async handleMessage(roomId: string, userId: string, content: string): Promise<void> {
    const room = this.rooms.get(roomId);
    
    // 1. Store message
    const message = await messageRepository.createRoomMessage({
      roomId,
      userId,
      content,
      role: 'user'
    });
    
    // 2. Broadcast to all participants
    await this.broadcast(roomId, message);
    
    // 3. Check for AI mention
    if (this.mentionsAI(content)) {
      await this.triggerAIResponse(roomId, message);
    }
    
    // 4. Update room state
    room.messageBuffer.push(message);
    if (room.messageBuffer.length > 50) {
      room.messageBuffer.shift(); // Keep last 50 messages in memory
    }
  }
  
  private mentionsAI(content: string): boolean {
    return /(@ai|@partnerai|@mentor)/i.test(content);
  }
  
  private async triggerAIResponse(roomId: string, triggerMessage: Message): Promise<void> {
    const room = this.rooms.get(roomId);
    
    // Build context from recent messages
    const context = this.buildRoomContext(room);
    
    // Generate AI response
    const response = await llmRouter.route({
      messages: [
        { role: 'system', content: this.getRoomSystemPrompt(room) },
        ...context,
        { role: 'user', content: triggerMessage.content }
      ],
      model: 'gpt-4-turbo'
    });
    
    // Store and broadcast AI response
    const aiMessage = await messageRepository.createRoomMessage({
      roomId,
      userId: null, // AI message
      content: response.content,
      role: 'assistant'
    });
    
    await this.broadcast(roomId, aiMessage);
  }
  
  private getRoomSystemPrompt(room: RoomState): string {
    return `
      You are PartnerAI facilitating a group discussion in a room about: ${room.aiContext.activeTopics.join(', ')}
      
      There are ${room.participants.size} participants in this conversation.
      
      Guidelines:
      - Be concise and relevant to the group discussion
      - Address the specific question or mention
      - Encourage collaboration and peer learning
      - Reference previous messages when relevant
      - Don't dominate the conversation - let humans lead
    `;
  }
  
  private async broadcast(roomId: string, message: Message): Promise<void> {
    const room = this.rooms.get(roomId);
    
    for (const [userId, participant] of room.participants) {
      await websocketService.send(userId, {
        type: 'room_message',
        roomId,
        message
      });
    }
  }
}
```

### Room Discovery & Moderation

**Public Room Discovery**:

```typescript
class RoomDiscovery {
  async searchRooms(query: string, filters: RoomFilters): Promise<Room[]> {
    const rooms = await roomRepository.search({
      visibility: 'public',
      topic: query,
      minParticipants: filters.minParticipants,
      maxParticipants: filters.maxParticipants,
      isActive: true
    });
    
    // Rank by relevance and activity
    return rooms.sort((a, b) => {
      const scoreA = this.calculateRoomScore(a, query);
      const scoreB = this.calculateRoomScore(b, query);
      return scoreB - scoreA;
    });
  }
  
  private calculateRoomScore(room: Room, query: string): number {
    let score = 0;
    
    // Topic relevance
    if (room.topic.toLowerCase().includes(query.toLowerCase())) {
      score += 10;
    }
    
    // Recent activity
    const hoursSinceLastMessage = (Date.now() - room.updatedAt.getTime()) / (1000 * 60 * 60);
    score += Math.max(0, 10 - hoursSinceLastMessage);
    
    // Participant count (sweet spot: 5-15 people)
    const participantScore = Math.max(0, 10 - Math.abs(room.participantCount - 10));
    score += participantScore;
    
    return score;
  }
}
```

**Moderation Features** (Phase 2):

```typescript
interface ModerationAction {
  type: 'mute' | 'kick' | 'ban' | 'delete_message';
  targetUserId?: string;
  targetMessageId?: string;
  reason: string;
  duration?: number; // For temporary actions
}

class RoomModeration {
  async executeAction(
    roomId: string,
    moderatorId: string,
    action: ModerationAction
  ): Promise<void> {
    // Verify moderator permissions
    const hasPermission = await this.verifyModeratorPermission(roomId, moderatorId);
    if (!hasPermission) {
      throw new Error('Insufficient permissions');
    }
    
    switch (action.type) {
      case 'kick':
        await this.kickUser(roomId, action.targetUserId);
        break;
      case 'mute':
        await this.muteUser(roomId, action.targetUserId, action.duration);
        break;
      case 'delete_message':
        await this.deleteMessage(action.targetMessageId);
        break;
    }
    
    // Log moderation action
    await this.logAction(roomId, moderatorId, action);
  }
}
```


## Analytics System

### Data Pipeline

```
User Actions → Event Stream → Aggregation → Storage → Visualization
```

**Event Collection**:

```typescript
interface AnalyticsEvent {
  eventId: string;
  userId: string;
  eventType: string;
  timestamp: Date;
  properties: Record<string, any>;
  sessionId: string;
}

class AnalyticsCollector {
  async track(event: AnalyticsEvent): Promise<void> {
    // 1. Validate event
    this.validateEvent(event);
    
    // 2. Enrich with metadata
    const enriched = await this.enrichEvent(event);
    
    // 3. Send to event stream (Kinesis or SQS)
    await eventStream.publish(enriched);
    
    // 4. Update real-time counters (Redis)
    await this.updateRealTimeMetrics(enriched);
  }
  
  private async enrichEvent(event: AnalyticsEvent): Promise<AnalyticsEvent> {
    const user = await userRepository.getUser(event.userId);
    
    return {
      ...event,
      properties: {
        ...event.properties,
        userRole: user.role,
        subscriptionTier: user.subscriptionTier,
        userTimezone: user.profile.timezone,
        daysSinceSignup: this.calculateDaysSince(user.createdAt)
      }
    };
  }
}
```

**Event Types**:

```typescript
enum AnalyticsEventType {
  // User events
  USER_SIGNED_UP = 'user_signed_up',
  USER_LOGGED_IN = 'user_logged_in',
  USER_COMPLETED_ONBOARDING = 'user_completed_onboarding',
  
  // Goal events
  GOAL_CREATED = 'goal_created',
  GOAL_COMPLETED = 'goal_completed',
  GOAL_UPDATED = 'goal_updated',
  GOAL_DELETED = 'goal_deleted',
  
  // Habit events
  HABIT_CREATED = 'habit_created',
  HABIT_LOGGED = 'habit_logged',
  HABIT_STREAK_MILESTONE = 'habit_streak_milestone',
  
  // AI events
  AI_MESSAGE_SENT = 'ai_message_sent',
  AI_RESPONSE_RECEIVED = 'ai_response_received',
  ROADMAP_GENERATED = 'roadmap_generated',
  
  // Room events
  ROOM_CREATED = 'room_created',
  ROOM_JOINED = 'room_joined',
  ROOM_MESSAGE_SENT = 'room_message_sent',
  
  // Engagement events
  SESSION_STARTED = 'session_started',
  SESSION_ENDED = 'session_ended',
  FEATURE_USED = 'feature_used'
}
```

### Aggregation Jobs

**Daily Aggregation** (Lambda scheduled job):

```typescript
class DailyAggregator {
  async aggregate(date: Date): Promise<void> {
    const events = await eventRepository.getEventsByDate(date);
    
    // Aggregate by user
    const userMetrics = this.aggregateByUser(events);
    await this.storeUserMetrics(userMetrics);
    
    // Aggregate platform-wide
    const platformMetrics = this.aggregatePlatform(events);
    await this.storePlatformMetrics(platformMetrics);
  }
  
  private aggregateByUser(events: AnalyticsEvent[]): Map<string, UserDailyMetrics> {
    const metrics = new Map<string, UserDailyMetrics>();
    
    for (const event of events) {
      if (!metrics.has(event.userId)) {
        metrics.set(event.userId, {
          userId: event.userId,
          date: event.timestamp,
          goalsCreated: 0,
          goalsCompleted: 0,
          habitsLogged: 0,
          aiMessagesCount: 0,
          sessionDurationMinutes: 0,
          featuresUsed: new Set()
        });
      }
      
      const userMetrics = metrics.get(event.userId);
      
      switch (event.eventType) {
        case AnalyticsEventType.GOAL_CREATED:
          userMetrics.goalsCreated++;
          break;
        case AnalyticsEventType.GOAL_COMPLETED:
          userMetrics.goalsCompleted++;
          break;
        case AnalyticsEventType.HABIT_LOGGED:
          userMetrics.habitsLogged++;
          break;
        case AnalyticsEventType.AI_MESSAGE_SENT:
          userMetrics.aiMessagesCount++;
          break;
      }
    }
    
    return metrics;
  }
}
```

### Dashboard Queries

**User Dashboard**:

```typescript
class UserAnalytics {
  async getDashboard(userId: string, timeRange: TimeRange): Promise<Dashboard> {
    const [goals, habits, aiUsage, productivity] = await Promise.all([
      this.getGoalMetrics(userId, timeRange),
      this.getHabitMetrics(userId, timeRange),
      this.getAIUsageMetrics(userId, timeRange),
      this.getProductivityScore(userId, timeRange)
    ]);
    
    return {
      goals,
      habits,
      aiUsage,
      productivity,
      insights: await this.generateInsights(userId, timeRange)
    };
  }
  
  private async getGoalMetrics(userId: string, timeRange: TimeRange): Promise<GoalMetrics> {
    const metrics = await analyticsRepository.getUserMetrics(userId, timeRange);
    
    return {
      totalGoals: metrics.goalsCreated,
      completedGoals: metrics.goalsCompleted,
      completionRate: metrics.goalsCompleted / metrics.goalsCreated,
      averageCompletionTime: this.calculateAverageCompletionTime(userId, timeRange),
      goalsByPriority: await this.getGoalDistribution(userId, timeRange),
      trend: this.calculateTrend(metrics)
    };
  }
  
  private async getHabitMetrics(userId: string, timeRange: TimeRange): Promise<HabitMetrics> {
    const habits = await habitRepository.getUserHabits(userId);
    const logs = await habitLogRepository.getUserLogs(userId, timeRange);
    
    return {
      activeHabits: habits.filter(h => h.isActive).length,
      totalCompletions: logs.length,
      averageStreak: habits.reduce((sum, h) => sum + h.currentStreak, 0) / habits.length,
      longestStreak: Math.max(...habits.map(h => h.longestStreak)),
      completionRate: this.calculateHabitCompletionRate(habits, logs, timeRange),
      habitsByFrequency: this.groupHabitsByFrequency(habits)
    };
  }
  
  private async getProductivityScore(userId: string, timeRange: TimeRange): Promise<number> {
    const metrics = await analyticsRepository.getUserMetrics(userId, timeRange);
    
    // Weighted scoring algorithm
    const goalScore = (metrics.goalsCompleted / Math.max(metrics.goalsCreated, 1)) * 40;
    const habitScore = (metrics.habitsLogged / (timeRange.days * 3)) * 30; // Assume 3 habits
    const consistencyScore = this.calculateConsistencyScore(userId, timeRange) * 30;
    
    return Math.min(100, goalScore + habitScore + consistencyScore);
  }
  
  private async generateInsights(userId: string, timeRange: TimeRange): Promise<string[]> {
    const insights: string[] = [];
    const metrics = await analyticsRepository.getUserMetrics(userId, timeRange);
    
    // Pattern detection
    if (metrics.goalsCompleted > metrics.goalsCreated * 0.8) {
      insights.push("You're crushing your goals! Consider setting more ambitious targets.");
    }
    
    if (metrics.habitsLogged < timeRange.days * 2) {
      insights.push("Your habit tracking has been inconsistent. Try setting reminders.");
    }
    
    const peakHours = await this.detectPeakProductivityHours(userId, timeRange);
    insights.push(`You're most productive between ${peakHours.start} and ${peakHours.end}.`);
    
    return insights;
  }
}
```

### AI-Generated Insights

```typescript
class InsightGenerator {
  async generateWeeklyInsights(userId: string): Promise<string> {
    const weekData = await analyticsRepository.getUserMetrics(userId, { days: 7 });
    const previousWeekData = await analyticsRepository.getUserMetrics(userId, { 
      days: 7, 
      offset: 7 
    });
    
    const prompt = `
      Analyze this user's productivity data and generate 3-5 actionable insights:
      
      This Week:
      - Goals completed: ${weekData.goalsCompleted}
      - Habits logged: ${weekData.habitsLogged}
      - AI messages: ${weekData.aiMessagesCount}
      - Productivity score: ${weekData.productivityScore}
      
      Last Week:
      - Goals completed: ${previousWeekData.goalsCompleted}
      - Habits logged: ${previousWeekData.habitsLogged}
      - Productivity score: ${previousWeekData.productivityScore}
      
      Provide:
      1. Trend analysis (improving/declining/stable)
      2. Specific wins to celebrate
      3. Areas for improvement
      4. Actionable recommendations
      
      Keep it encouraging and specific.
    `;
    
    const response = await llmRouter.route({
      messages: [{ role: 'user', content: prompt }],
      model: 'gpt-4-turbo',
      temperature: 0.7
    });
    
    return response.content;
  }
}
```

## Deployment Strategy

### Cloud Provider: AWS

**Rationale**:
- Mature serverless ecosystem (Lambda, API Gateway, SQS)
- Cost-effective for variable workloads
- Excellent managed services (RDS, ElastiCache, CloudFront)
- Strong security and compliance certifications

### Infrastructure Components

**Compute**:
- **AWS Lambda**: API endpoints, background jobs, scheduled tasks
- **ECS Fargate**: WebSocket server (long-running connections)
- **Auto Scaling**: Based on CPU/memory and custom metrics

**Storage**:
- **RDS PostgreSQL**: Primary database (Multi-AZ for HA)
- **ElastiCache Redis**: Session store and caching
- **S3**: File storage, backups, logs
- **Pinecone**: Vector database (external service)

**Networking**:
- **API Gateway**: REST API management
- **Application Load Balancer**: WebSocket traffic
- **CloudFront**: CDN for static assets
- **Route 53**: DNS management

**Security**:
- **WAF**: Web application firewall
- **Secrets Manager**: API keys and credentials
- **KMS**: Encryption key management
- **IAM**: Fine-grained access control

**Monitoring**:
- **CloudWatch**: Logs, metrics, alarms
- **X-Ray**: Distributed tracing
- **DataDog**: Unified observability (optional, premium)

### Environment Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Production                              │
│  - Multi-AZ deployment                                       │
│  - Auto-scaling enabled                                      │
│  - Full monitoring and alerting                              │
│  - Automated backups                                         │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                       Staging                                │
│  - Production-like configuration                             │
│  - Reduced capacity                                          │
│  - Integration testing                                       │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                     Development                              │
│  - Minimal resources                                         │
│  - Shared database                                           │
│  - Feature branch deployments                                │
└─────────────────────────────────────────────────────────────┘
```

### Infrastructure as Code

**Terraform Configuration**:

```hcl
# Main VPC
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true
  
  tags = {
    Name        = "partnerai-vpc"
    Environment = var.environment
  }
}

# RDS PostgreSQL
resource "aws_db_instance" "postgres" {
  identifier           = "partnerai-db"
  engine              = "postgres"
  engine_version      = "15.4"
  instance_class      = var.db_instance_class
  allocated_storage   = 100
  storage_encrypted   = true
  
  db_name  = "partnerai"
  username = var.db_username
  password = var.db_password
  
  multi_az               = var.environment == "production"
  backup_retention_period = 7
  backup_window          = "03:00-04:00"
  maintenance_window     = "mon:04:00-mon:05:00"
  
  vpc_security_group_ids = [aws_security_group.db.id]
  db_subnet_group_name   = aws_db_subnet_group.main.name
  
  tags = {
    Name        = "partnerai-db"
    Environment = var.environment
  }
}

# ElastiCache Redis
resource "aws_elasticache_cluster" "redis" {
  cluster_id           = "partnerai-redis"
  engine               = "redis"
  engine_version       = "7.0"
  node_type            = var.redis_node_type
  num_cache_nodes      = 1
  parameter_group_name = "default.redis7"
  port                 = 6379
  
  subnet_group_name    = aws_elasticache_subnet_group.main.name
  security_group_ids   = [aws_security_group.redis.id]
  
  tags = {
    Name        = "partnerai-redis"
    Environment = var.environment
  }
}

# Lambda function for API
resource "aws_lambda_function" "api" {
  filename         = "api.zip"
  function_name    = "partnerai-api"
  role            = aws_iam_role.lambda_exec.arn
  handler         = "index.handler"
  runtime         = "nodejs20.x"
  timeout         = 30
  memory_size     = 1024
  
  environment {
    variables = {
      DATABASE_URL = aws_db_instance.postgres.endpoint
      REDIS_URL    = aws_elasticache_cluster.redis.cache_nodes[0].address
      OPENAI_API_KEY = var.openai_api_key
    }
  }
  
  vpc_config {
    subnet_ids         = aws_subnet.private[*].id
    security_group_ids = [aws_security_group.lambda.id]
  }
  
  tags = {
    Name        = "partnerai-api"
    Environment = var.environment
  }
}
```


## CI/CD Pipeline

### Pipeline Stages

```
Code Push → Lint & Test → Build → Deploy to Staging → Integration Tests → Deploy to Production
```

**GitHub Actions Workflow**:

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  lint-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run linter
        run: npm run lint
      
      - name: Run type check
        run: npm run type-check
      
      - name: Run unit tests
        run: npm run test:unit
      
      - name: Run integration tests
        run: npm run test:integration
        env:
          DATABASE_URL: ${{ secrets.TEST_DATABASE_URL }}
          REDIS_URL: ${{ secrets.TEST_REDIS_URL }}
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3

  build:
    needs: lint-and-test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1
      
      - name: Build Docker image
        run: |
          docker build -t partnerai-api:${{ github.sha }} .
          docker tag partnerai-api:${{ github.sha }} partnerai-api:latest
      
      - name: Push to ECR
        run: |
          aws ecr get-login-password | docker login --username AWS --password-stdin ${{ secrets.ECR_REGISTRY }}
          docker push partnerai-api:${{ github.sha }}
          docker push partnerai-api:latest

  deploy-staging:
    needs: build
    if: github.ref == 'refs/heads/develop'
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - uses: actions/checkout@v3
      
      - name: Deploy to staging
        run: |
          aws lambda update-function-code \
            --function-name partnerai-api-staging \
            --image-uri ${{ secrets.ECR_REGISTRY }}/partnerai-api:${{ github.sha }}
      
      - name: Run smoke tests
        run: npm run test:smoke
        env:
          API_URL: https://staging-api.partnerai.com

  deploy-production:
    needs: deploy-staging
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v3
      
      - name: Deploy to production
        run: |
          aws lambda update-function-code \
            --function-name partnerai-api-production \
            --image-uri ${{ secrets.ECR_REGISTRY }}/partnerai-api:${{ github.sha }}
      
      - name: Run smoke tests
        run: npm run test:smoke
        env:
          API_URL: https://api.partnerai.com
      
      - name: Notify team
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ job.status }}
          text: 'Production deployment completed'
          webhook_url: ${{ secrets.SLACK_WEBHOOK }}
```

### Database Migrations

**Migration Strategy**:

```typescript
// Using node-pg-migrate or similar tool

// migrations/1705238400000_create_users_table.ts
export async function up(pgm: MigrationBuilder): Promise<void> {
  pgm.createTable('users', {
    id: {
      type: 'uuid',
      primaryKey: true,
      default: pgm.func('gen_random_uuid()')
    },
    email: {
      type: 'varchar(255)',
      notNull: true,
      unique: true
    },
    created_at: {
      type: 'timestamp',
      notNull: true,
      default: pgm.func('NOW()')
    }
  });
  
  pgm.createIndex('users', 'email');
}

export async function down(pgm: MigrationBuilder): Promise<void> {
  pgm.dropTable('users');
}
```

**Migration Execution**:
- Automated in CI/CD pipeline before deployment
- Rollback capability for failed migrations
- Zero-downtime migrations using blue-green deployment

### Deployment Strategies

**Blue-Green Deployment**:

```
1. Deploy new version (Green) alongside current version (Blue)
2. Run health checks on Green
3. Gradually shift traffic from Blue to Green (10% → 50% → 100%)
4. Monitor error rates and latency
5. If issues detected, rollback to Blue
6. If successful, decommission Blue
```

**Canary Deployment** (for high-risk changes):

```
1. Deploy to 5% of users
2. Monitor for 1 hour
3. If metrics are good, increase to 25%
4. Monitor for 1 hour
5. If metrics are good, increase to 100%
6. At any point, rollback if issues detected
```

## Scalability Plan

### Scaling Dimensions

**Vertical Scaling** (MVP → 1K users):
- Increase Lambda memory (512MB → 1024MB)
- Upgrade RDS instance (db.t3.micro → db.t3.small)
- Increase Redis memory (1GB → 2GB)

**Horizontal Scaling** (1K → 10K users):
- Add Lambda concurrency limits
- Enable RDS read replicas
- Implement Redis clustering
- Add CloudFront caching

**Service Extraction** (10K → 100K users):
- Extract AI service as separate microservice
- Extract notification service
- Extract analytics service
- Implement API gateway with rate limiting

### Auto-Scaling Configuration

**Lambda Auto-Scaling**:

```typescript
// Provisioned concurrency for predictable load
const provisionedConcurrency = {
  minCapacity: 10,
  maxCapacity: 100,
  targetUtilization: 0.7
};

// Reserved concurrency to prevent runaway costs
const reservedConcurrency = {
  api: 500,
  backgroundJobs: 200,
  notifications: 100
};
```

**ECS Auto-Scaling** (for WebSocket server):

```hcl
resource "aws_appautoscaling_target" "ecs_target" {
  max_capacity       = 20
  min_capacity       = 2
  resource_id        = "service/${aws_ecs_cluster.main.name}/${aws_ecs_service.websocket.name}"
  scalable_dimension = "ecs:service:DesiredCount"
  service_namespace  = "ecs"
}

resource "aws_appautoscaling_policy" "ecs_policy" {
  name               = "websocket-scaling-policy"
  policy_type        = "TargetTrackingScaling"
  resource_id        = aws_appautoscaling_target.ecs_target.resource_id
  scalable_dimension = aws_appautoscaling_target.ecs_target.scalable_dimension
  service_namespace  = aws_appautoscaling_target.ecs_target.service_namespace

  target_tracking_scaling_policy_configuration {
    target_value       = 70.0
    predefined_metric_specification {
      predefined_metric_type = "ECSServiceAverageCPUUtilization"
    }
  }
}
```

**Database Scaling**:

```
Phase 1 (0-1K users): Single RDS instance (db.t3.small)
Phase 2 (1K-10K users): Add read replica, connection pooling
Phase 3 (10K-50K users): Upgrade to db.r5.large, multiple read replicas
Phase 4 (50K+ users): Consider Aurora PostgreSQL with auto-scaling
```

### Caching Strategy

**Multi-Layer Caching**:

```
Browser Cache (static assets)
  ↓
CloudFront CDN (API responses, images)
  ↓
Redis Cache (user data, AI responses)
  ↓
Database Query Cache
  ↓
PostgreSQL
```

**Cache Invalidation**:

```typescript
class CacheInvalidation {
  async invalidateUserCache(userId: string): Promise<void> {
    const keys = [
      `user:${userId}`,
      `user:context:${userId}`,
      `user:goals:${userId}`,
      `user:habits:${userId}`
    ];
    
    await redis.del(...keys);
  }
  
  async invalidateAICache(prompt: string): Promise<void> {
    const cacheKey = `ai:cache:${this.hashPrompt(prompt)}`;
    await redis.del(cacheKey);
  }
}
```

## Load Handling Strategy

### Traffic Patterns

**Expected Load**:
- Peak hours: 8-10 AM, 6-8 PM (user timezone)
- Weekend traffic: 60% of weekday
- Seasonal spikes: New Year (resolutions), September (back to school)

**Capacity Planning**:

```
MVP (1K users):
- 50 requests/second average
- 200 requests/second peak
- 5K AI messages/day

Scale (10K users):
- 500 requests/second average
- 2K requests/second peak
- 50K AI messages/day

Growth (100K users):
- 5K requests/second average
- 20K requests/second peak
- 500K AI messages/day
```

### Rate Limiting

**Implementation**:

```typescript
class RateLimiter {
  private redis: Redis;
  
  async checkLimit(
    userId: string,
    resource: string,
    limit: number,
    windowSeconds: number
  ): Promise<{ allowed: boolean; remaining: number; resetAt: Date }> {
    const key = `ratelimit:${userId}:${resource}`;
    const now = Date.now();
    const windowStart = now - (windowSeconds * 1000);
    
    // Remove old entries
    await this.redis.zremrangebyscore(key, 0, windowStart);
    
    // Count requests in current window
    const count = await this.redis.zcard(key);
    
    if (count >= limit) {
      const oldestEntry = await this.redis.zrange(key, 0, 0, 'WITHSCORES');
      const resetAt = new Date(parseInt(oldestEntry[1]) + (windowSeconds * 1000));
      
      return {
        allowed: false,
        remaining: 0,
        resetAt
      };
    }
    
    // Add current request
    await this.redis.zadd(key, now, `${now}-${Math.random()}`);
    await this.redis.expire(key, windowSeconds);
    
    return {
      allowed: true,
      remaining: limit - count - 1,
      resetAt: new Date(now + (windowSeconds * 1000))
    };
  }
}
```

**Rate Limit Headers**:

```typescript
app.use(async (req, res, next) => {
  const userId = req.auth.userId;
  const tier = req.auth.subscriptionTier;
  const limits = rateLimits[tier];
  
  const result = await rateLimiter.checkLimit(
    userId,
    'api',
    limits.apiCalls.limit,
    3600 // 1 hour
  );
  
  res.setHeader('X-RateLimit-Limit', limits.apiCalls.limit);
  res.setHeader('X-RateLimit-Remaining', result.remaining);
  res.setHeader('X-RateLimit-Reset', result.resetAt.toISOString());
  
  if (!result.allowed) {
    return res.status(429).json({
      error: 'Rate limit exceeded',
      retryAfter: result.resetAt
    });
  }
  
  next();
});
```

### Circuit Breaker Pattern

**For External Services**:

```typescript
class CircuitBreaker {
  private state: 'CLOSED' | 'OPEN' | 'HALF_OPEN' = 'CLOSED';
  private failureCount = 0;
  private lastFailureTime: Date | null = null;
  
  private readonly FAILURE_THRESHOLD = 5;
  private readonly TIMEOUT_MS = 60000; // 1 minute
  private readonly RETRY_TIMEOUT_MS = 30000; // 30 seconds
  
  async execute<T>(fn: () => Promise<T>): Promise<T> {
    if (this.state === 'OPEN') {
      if (Date.now() - this.lastFailureTime.getTime() > this.RETRY_TIMEOUT_MS) {
        this.state = 'HALF_OPEN';
      } else {
        throw new Error('Circuit breaker is OPEN');
      }
    }
    
    try {
      const result = await Promise.race([
        fn(),
        this.timeout()
      ]);
      
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure();
      throw error;
    }
  }
  
  private onSuccess(): void {
    this.failureCount = 0;
    this.state = 'CLOSED';
  }
  
  private onFailure(): void {
    this.failureCount++;
    this.lastFailureTime = new Date();
    
    if (this.failureCount >= this.FAILURE_THRESHOLD) {
      this.state = 'OPEN';
    }
  }
  
  private timeout(): Promise<never> {
    return new Promise((_, reject) => {
      setTimeout(() => reject(new Error('Request timeout')), this.TIMEOUT_MS);
    });
  }
}

// Usage
const openaiCircuitBreaker = new CircuitBreaker();

async function callOpenAI(params: any): Promise<any> {
  return openaiCircuitBreaker.execute(async () => {
    return await openai.chat.completions.create(params);
  });
}
```


## Cost Control Strategy

### Cost Monitoring

**Real-Time Cost Tracking**:

```typescript
class CostTracker {
  async trackAICost(userId: string, cost: number, metadata: any): Promise<void> {
    // Store in usage_logs table
    await usageLogRepository.create({
      userId,
      resourceType: 'ai_message',
      quantity: 1,
      costUSD: cost,
      metadata
    });
    
    // Update real-time counter in Redis
    const monthKey = `cost:${userId}:${this.getCurrentMonth()}`;
    await redis.incrbyfloat(monthKey, cost);
    
    // Check if user is approaching limit
    const monthlySpend = await redis.get(monthKey);
    const limit = this.getCostLimit(userId);
    
    if (parseFloat(monthlySpend) > limit * 0.9) {
      await this.alertUser(userId, 'approaching_limit');
    }
    
    if (parseFloat(monthlySpend) > limit) {
      await this.throttleUser(userId);
    }
  }
  
  private getCostLimit(userId: string): number {
    const tier = userService.getSubscriptionTier(userId);
    
    const limits = {
      free: 1.0,      // $1/month
      pro: 10.0,      // $10/month
      team: 50.0,     // $50/month
      enterprise: 500.0 // $500/month
    };
    
    return limits[tier];
  }
}
```

**Cost Optimization Techniques**:

1. **Prompt Compression**:
```typescript
class PromptOptimizer {
  compress(messages: Message[]): Message[] {
    return messages.map(msg => ({
      ...msg,
      content: this.removeRedundancy(msg.content)
    }));
  }
  
  private removeRedundancy(content: string): string {
    // Remove excessive whitespace
    content = content.replace(/\s+/g, ' ').trim();
    
    // Remove filler words in system prompts
    const fillerWords = ['basically', 'actually', 'literally'];
    fillerWords.forEach(word => {
      content = content.replace(new RegExp(`\\b${word}\\b`, 'gi'), '');
    });
    
    return content;
  }
}
```

2. **Response Caching**:
```typescript
class ResponseCache {
  async getCachedResponse(prompt: string, context: any): Promise<string | null> {
    const cacheKey = this.generateCacheKey(prompt, context);
    const cached = await redis.get(cacheKey);
    
    if (cached) {
      // Track cache hit for metrics
      await metrics.increment('ai.cache.hit');
      return cached;
    }
    
    await metrics.increment('ai.cache.miss');
    return null;
  }
  
  private generateCacheKey(prompt: string, context: any): string {
    // Create semantic hash that ignores minor variations
    const normalized = this.normalizePrompt(prompt);
    const contextHash = this.hashContext(context);
    return `ai:cache:${this.hash(normalized + contextHash)}`;
  }
  
  private normalizePrompt(prompt: string): string {
    return prompt
      .toLowerCase()
      .replace(/[^\w\s]/g, '')
      .replace(/\s+/g, ' ')
      .trim();
  }
}
```

3. **Model Selection**:
```typescript
class ModelSelector {
  selectModel(complexity: string, userTier: string): string {
    // Free tier: Always use cheapest model
    if (userTier === 'free') {
      return 'gpt-3.5-turbo';
    }
    
    // Paid tiers: Use appropriate model for complexity
    const modelMap = {
      simple: 'gpt-3.5-turbo',      // $0.0015/1K tokens
      medium: 'gpt-4-turbo',         // $0.01/1K tokens
      complex: 'claude-3-opus'       // $0.015/1K tokens
    };
    
    return modelMap[complexity] || 'gpt-3.5-turbo';
  }
}
```

### Budget Alerts

**CloudWatch Alarms**:

```hcl
resource "aws_cloudwatch_metric_alarm" "high_ai_cost" {
  alarm_name          = "high-ai-cost"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = "1"
  metric_name         = "AISpend"
  namespace           = "PartnerAI"
  period              = "3600"
  statistic           = "Sum"
  threshold           = "100" # $100/hour
  alarm_description   = "AI costs exceeding budget"
  alarm_actions       = [aws_sns_topic.alerts.arn]
}

resource "aws_budgets_budget" "monthly" {
  name              = "monthly-budget"
  budget_type       = "COST"
  limit_amount      = "5000"
  limit_unit        = "USD"
  time_period_start = "2024-01-01_00:00"
  time_unit         = "MONTHLY"

  notification {
    comparison_operator        = "GREATER_THAN"
    threshold                  = 80
    threshold_type            = "PERCENTAGE"
    notification_type         = "ACTUAL"
    subscriber_email_addresses = ["ops@partnerai.com"]
  }
}
```

## Security & Data Privacy

### Security Layers

**1. Network Security**:
- VPC with private subnets for databases
- Security groups with least-privilege rules
- WAF rules to block common attacks (SQL injection, XSS)
- DDoS protection via CloudFront and Shield

**2. Application Security**:
- Input validation and sanitization
- Parameterized queries (prevent SQL injection)
- CSRF tokens for state-changing operations
- Content Security Policy headers

**3. Data Security**:
- Encryption at rest (AES-256)
- Encryption in transit (TLS 1.3)
- Field-level encryption for sensitive data
- Secure key management (AWS KMS)

**4. Authentication Security**:
- Multi-factor authentication (optional)
- Password hashing (bcrypt with salt)
- Session token rotation
- OAuth 2.0 for third-party integrations

### Data Privacy Implementation

**GDPR Compliance**:

```typescript
class DataPrivacy {
  async exportUserData(userId: string): Promise<UserDataExport> {
    // Collect all user data
    const [profile, goals, habits, messages, analytics] = await Promise.all([
      userRepository.getUser(userId),
      goalRepository.getUserGoals(userId),
      habitRepository.getUserHabits(userId),
      messageRepository.getUserMessages(userId),
      analyticsRepository.getUserData(userId)
    ]);
    
    return {
      profile: this.sanitizeProfile(profile),
      goals,
      habits,
      conversations: this.sanitizeMessages(messages),
      analytics,
      exportedAt: new Date(),
      format: 'JSON'
    };
  }
  
  async deleteUserData(userId: string): Promise<void> {
    // Soft delete with 30-day grace period
    await userRepository.softDelete(userId);
    
    // Schedule hard delete after 30 days
    await scheduledJobService.schedule({
      type: 'hard_delete_user',
      userId,
      executeAt: new Date(Date.now() + 30 * 24 * 60 * 60 * 1000)
    });
  }
  
  async anonymizeForTraining(userId: string): Promise<void> {
    // Only if user opted in
    const consent = await consentRepository.getConsent(userId, 'ai_training');
    
    if (!consent) {
      return;
    }
    
    // Anonymize messages for AI training
    const messages = await messageRepository.getUserMessages(userId);
    
    for (const message of messages) {
      const anonymized = this.anonymizeMessage(message);
      await trainingDataRepository.store(anonymized);
    }
  }
  
  private anonymizeMessage(message: Message): AnonymizedMessage {
    let content = message.content;
    
    // Remove PII using regex and NER
    content = content.replace(/\b[A-Z][a-z]+ [A-Z][a-z]+\b/g, '[NAME]');
    content = content.replace(/\b[\w.-]+@[\w.-]+\.\w+\b/g, '[EMAIL]');
    content = content.replace(/\b\d{3}-\d{3}-\d{4}\b/g, '[PHONE]');
    
    return {
      content,
      role: message.role,
      timestamp: message.createdAt,
      userId: null // Remove user association
    };
  }
}
```

**Data Retention Policy**:

```typescript
const retentionPolicies = {
  messages: {
    active: 90, // days
    archived: 365,
    deleted: 0 // Immediate deletion after archive period
  },
  usageLogs: {
    raw: 30,
    aggregated: 730 // 2 years
  },
  auditLogs: {
    retention: 2555 // 7 years for compliance
  },
  deletedUsers: {
    gracePeriod: 30,
    hardDelete: 0
  }
};
```

### Audit Logging

```typescript
interface AuditLog {
  id: string;
  userId: string;
  action: string;
  resource: string;
  resourceId: string;
  changes: Record<string, any>;
  ipAddress: string;
  userAgent: string;
  timestamp: Date;
}

class AuditLogger {
  async log(event: AuditLog): Promise<void> {
    // Store in dedicated audit log table
    await auditLogRepository.create(event);
    
    // Also send to CloudWatch for monitoring
    await cloudwatch.putLogEvents({
      logGroupName: '/partnerai/audit',
      logStreamName: event.userId,
      logEvents: [{
        message: JSON.stringify(event),
        timestamp: event.timestamp.getTime()
      }]
    });
  }
}

// Usage in middleware
app.use(async (req, res, next) => {
  const originalSend = res.send;
  
  res.send = function(data) {
    // Log after response
    if (req.method !== 'GET') {
      auditLogger.log({
        userId: req.auth.userId,
        action: `${req.method} ${req.path}`,
        resource: req.path.split('/')[2],
        resourceId: req.params.id,
        changes: req.body,
        ipAddress: req.ip,
        userAgent: req.get('user-agent'),
        timestamp: new Date()
      });
    }
    
    return originalSend.call(this, data);
  };
  
  next();
});
```

## Logging & Monitoring

### Logging Strategy

**Log Levels**:
- ERROR: System errors, exceptions
- WARN: Degraded performance, approaching limits
- INFO: Important business events (user signup, goal completed)
- DEBUG: Detailed debugging information (development only)

**Structured Logging**:

```typescript
class Logger {
  private context: Record<string, any>;
  
  constructor(context: Record<string, any> = {}) {
    this.context = context;
  }
  
  info(message: string, metadata: Record<string, any> = {}): void {
    this.log('INFO', message, metadata);
  }
  
  error(message: string, error: Error, metadata: Record<string, any> = {}): void {
    this.log('ERROR', message, {
      ...metadata,
      error: {
        message: error.message,
        stack: error.stack,
        name: error.name
      }
    });
  }
  
  private log(level: string, message: string, metadata: Record<string, any>): void {
    const logEntry = {
      timestamp: new Date().toISOString(),
      level,
      message,
      ...this.context,
      ...metadata,
      environment: process.env.NODE_ENV,
      service: 'partnerai-api',
      version: process.env.APP_VERSION
    };
    
    console.log(JSON.stringify(logEntry));
  }
}

// Usage
const logger = new Logger({ userId: req.auth.userId, requestId: req.id });
logger.info('Goal created', { goalId: goal.id, title: goal.title });
```

### Monitoring Dashboards

**Key Metrics to Track**:

1. **Application Metrics**:
   - Request rate (requests/second)
   - Response time (p50, p95, p99)
   - Error rate (%)
   - Success rate (%)

2. **Business Metrics**:
   - Active users (DAU, MAU)
   - Goal completion rate
   - Habit streak average
   - AI message volume
   - Conversion rate (free → paid)

3. **Infrastructure Metrics**:
   - Lambda invocations and duration
   - Database connections and query time
   - Redis hit rate
   - API Gateway latency

4. **Cost Metrics**:
   - AI cost per user
   - Infrastructure cost per user
   - Total monthly spend
   - Cost by service

**CloudWatch Dashboard**:

```typescript
const dashboard = {
  widgets: [
    {
      type: 'metric',
      properties: {
        metrics: [
          ['PartnerAI', 'APIRequests', { stat: 'Sum' }],
          ['PartnerAI', 'APIErrors', { stat: 'Sum' }]
        ],
        period: 300,
        stat: 'Average',
        region: 'us-east-1',
        title: 'API Traffic'
      }
    },
    {
      type: 'metric',
      properties: {
        metrics: [
          ['PartnerAI', 'ResponseTime', { stat: 'p95' }],
          ['PartnerAI', 'ResponseTime', { stat: 'p99' }]
        ],
        period: 300,
        stat: 'Average',
        region: 'us-east-1',
        title: 'Response Time'
      }
    },
    {
      type: 'metric',
      properties: {
        metrics: [
          ['PartnerAI', 'AISpend', { stat: 'Sum' }]
        ],
        period: 3600,
        stat: 'Sum',
        region: 'us-east-1',
        title: 'AI Costs (Hourly)'
      }
    }
  ]
};
```

### Alerting Rules

```typescript
const alerts = [
  {
    name: 'HighErrorRate',
    condition: 'ErrorRate > 5% for 5 minutes',
    severity: 'critical',
    action: 'page_oncall'
  },
  {
    name: 'SlowResponseTime',
    condition: 'p95 ResponseTime > 2s for 10 minutes',
    severity: 'warning',
    action: 'notify_slack'
  },
  {
    name: 'DatabaseConnectionPoolExhausted',
    condition: 'AvailableConnections < 5',
    severity: 'critical',
    action: 'page_oncall'
  },
  {
    name: 'HighAICost',
    condition: 'HourlyAISpend > $100',
    severity: 'warning',
    action: 'notify_slack'
  },
  {
    name: 'LowCacheHitRate',
    condition: 'CacheHitRate < 60% for 30 minutes',
    severity: 'info',
    action: 'notify_slack'
  }
];
```

## Backup Strategy

### Database Backups

**Automated Backups**:
- Daily full backups at 3 AM UTC
- Continuous WAL archiving for point-in-time recovery
- 7-day retention for daily backups
- 30-day retention for weekly backups
- Cross-region replication for disaster recovery

**Backup Configuration**:

```hcl
resource "aws_db_instance" "postgres" {
  # ... other configuration
  
  backup_retention_period = 7
  backup_window          = "03:00-04:00"
  
  # Enable automated backups
  skip_final_snapshot = false
  final_snapshot_identifier = "partnerai-final-snapshot"
  
  # Point-in-time recovery
  enabled_cloudwatch_logs_exports = ["postgresql"]
}

# Backup to S3
resource "aws_s3_bucket" "backups" {
  bucket = "partnerai-backups"
  
  lifecycle_rule {
    enabled = true
    
    transition {
      days          = 30
      storage_class = "GLACIER"
    }
    
    expiration {
      days = 365
    }
  }
  
  versioning {
    enabled = true
  }
}
```

### Disaster Recovery

**Recovery Time Objective (RTO)**: 4 hours
**Recovery Point Objective (RPO)**: 1 hour

**DR Plan**:

1. **Database Failure**:
   - Automatic failover to read replica (< 5 minutes)
   - Promote read replica to primary
   - Update application configuration

2. **Region Failure**:
   - Restore from cross-region backup
   - Deploy application to secondary region
   - Update DNS to point to new region
   - Estimated recovery time: 2-4 hours

3. **Data Corruption**:
   - Identify corruption timestamp
   - Restore from point-in-time backup
   - Replay transactions after restore point
   - Estimated recovery time: 1-2 hours

**Testing**:
- Quarterly DR drills
- Automated backup restoration tests
- Documented runbooks for each scenario


## Technical Development Roadmap

### Phase 1: MVP Foundation (Months 1-2)

**Week 1-2: Infrastructure Setup**
- Set up AWS account and configure IAM roles
- Create VPC, subnets, security groups
- Deploy PostgreSQL RDS instance
- Deploy Redis ElastiCache
- Set up CI/CD pipeline with GitHub Actions
- Configure monitoring and logging

**Week 3-4: Core Backend**
- Implement authentication with Auth0
- Build user management module
- Create database schema and migrations
- Implement API gateway and routing
- Set up LLM integration layer (OpenAI)

**Week 5-6: Goal & Habit Features**
- Implement goal CRUD operations
- Implement habit tracking and streak calculation
- Build notification scheduling system
- Create basic analytics aggregation

**Week 7-8: AI Integration & Frontend**
- Implement AI chat with context management
- Build conversation storage and retrieval
- Develop React frontend with core UI
- Implement WebSocket for real-time updates
- Integration testing and bug fixes

### Phase 2: Enhanced Features (Months 3-4)

**Week 9-10: Learning Roadmaps**
- Implement roadmap generation
- Build milestone tracking
- Create progress visualization

**Week 11-12: Group AI Rooms**
- Implement room creation and management
- Build real-time messaging
- Add AI facilitation in rooms

**Week 13-14: Analytics Dashboard**
- Build comprehensive analytics queries
- Implement AI-generated insights
- Create data visualization components

**Week 15-16: Polish & Launch**
- Performance optimization
- Security audit
- Load testing
- Beta user testing
- Production deployment
- Marketing launch

### Phase 3: Scale & Expand (Months 5-6)

**Scaling Infrastructure**
- Implement read replicas for database
- Add Redis clustering
- Optimize caching strategy
- Extract AI service as microservice

**Advanced Features**
- Vector database integration (Pinecone)
- Semantic search for conversations
- RAG for personal knowledge base
- Mobile-responsive optimizations

**Business Features**
- Team collaboration features
- Advanced API access
- Integration marketplace (Google Calendar, Notion, Slack)
- White-label options for enterprise

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Authentication & User Management Properties

**Property 1: Account Creation Persistence**
*For any* valid user credentials (email/OAuth), when a user signs up, the system should create an account record in the database and send a verification email.
**Validates: Requirements 1.1**

**Property 2: Onboarding Data Persistence**
*For any* set of onboarding responses, when a user completes onboarding, all responses should be stored in the user profile and retrievable in subsequent sessions.
**Validates: Requirements 1.2**

**Property 3: Credential Encryption**
*For any* user password, the stored value in the database should never match the plaintext password and should use bcrypt hashing.
**Validates: Requirements 1.5**

**Property 4: Profile Update Persistence**
*For any* valid profile update, when a user modifies their profile information, the changes should be immediately persisted and reflected in subsequent queries.
**Validates: Requirements 9.1**

**Property 5: Data Export Completeness**
*For any* user, when they request a data export, the resulting JSON should contain all their goals, habits, conversations, and analytics data.
**Validates: Requirements 9.6**

**Property 6: Account Deletion Anonymization**
*For any* user, when they request account deletion, all personally identifiable information should be removed or anonymized within the specified timeframe.
**Validates: Requirements 9.5**

### Goal Management Properties

**Property 7: Goal Creation and Association**
*For any* valid goal (description and deadline), when a user creates it, the goal should be stored in the database and associated with the correct user ID.
**Validates: Requirements 2.1**

**Property 8: Goal Completion State Transition**
*For any* active goal, when a user marks it as complete, the goal status should change to "completed" and a completion timestamp should be recorded.
**Validates: Requirements 2.2**

**Property 9: Goal Sorting Correctness**
*For any* set of user goals, when retrieved, they should be sorted first by priority (high to low) and then by deadline (earliest first).
**Validates: Requirements 2.3**

**Property 10: Overdue Goal Detection**
*For any* goal with a deadline in the past and status not "completed", the system should mark it as overdue.
**Validates: Requirements 2.4**

**Property 11: Goal Update Persistence**
*For any* goal field (description, deadline, priority), when updated, the new value should persist and be reflected in subsequent queries.
**Validates: Requirements 2.5**

**Property 12: Goal Soft Delete**
*For any* goal, when deleted by a user, it should be archived (not permanently removed) and excluded from active goal queries.
**Validates: Requirements 2.6**

### Habit Tracking Properties

**Property 13: Habit Creation Initialization**
*For any* valid habit (name and frequency), when created, it should be stored with initial values: current_streak=0, longest_streak=0, total_completions=0.
**Validates: Requirements 5.1**

**Property 14: Habit Streak Increment**
*For any* habit, when logged as completed on consecutive days, the current_streak should increment by 1 each day.
**Validates: Requirements 5.2**

**Property 15: Habit Streak Reset**
*For any* habit with a current streak, when a day is missed, the current_streak should reset to 0 and the previous streak should be archived.
**Validates: Requirements 5.3**

**Property 16: Habit Statistics Calculation**
*For any* user's habits, the dashboard should display correct completion rates calculated as (total_completions / expected_completions) for the time period.
**Validates: Requirements 5.4**

**Property 17: Habit Frequency Support**
*For any* habit, the system should correctly track completions for daily, weekly, and custom frequency patterns.
**Validates: Requirements 5.6**

### AI Conversation Properties

**Property 18: AI Response Time**
*For any* user message to AI, the system should return a response within 5 seconds for 95% of requests.
**Validates: Requirements 3.1**

**Property 19: Context Inclusion in Prompts**
*For any* AI request, the prompt sent to the LLM should include the user's profile data, active goals, and recent conversation history.
**Validates: Requirements 3.2**

**Property 20: Conversation Summarization**
*For any* conversation exceeding the token limit, the system should summarize older messages while preserving key context.
**Validates: Requirements 3.3**

**Property 21: Session Context Persistence**
*For any* conversation, when a user closes and reopens a session, the conversation history should be retrievable and context should be maintained.
**Validates: Requirements 3.4**

**Property 22: Inappropriate Content Rejection**
*For any* message containing inappropriate or harmful content, the system should decline to process it and return a polite refusal.
**Validates: Requirements 3.6**

### Learning Roadmap Properties

**Property 23: Roadmap Structure Completeness**
*For any* generated roadmap, it should contain all required fields: title, milestones, resources, estimated duration, and skill level.
**Validates: Requirements 4.1**

**Property 24: Roadmap Context Inclusion**
*For any* roadmap generation request, the prompt should include the user's current skill level and available time commitment.
**Validates: Requirements 4.2**

**Property 25: Roadmap Progress Tracking**
*For any* roadmap milestone, when marked complete, the overall roadmap progress percentage should update correctly.
**Validates: Requirements 4.3**

**Property 26: Roadmap Customization Persistence**
*For any* roadmap modification (timeline, milestone order), the changes should persist and be reflected in subsequent retrievals.
**Validates: Requirements 4.4**

**Property 27: Roadmap Session Persistence**
*For any* created roadmap, it should be accessible across sessions and persist until explicitly deleted.
**Validates: Requirements 4.5**

### Notification System Properties

**Property 28: Reminder Storage Completeness**
*For any* scheduled reminder, it should be stored with all required fields: timestamp, delivery method, user ID, and content.
**Validates: Requirements 6.1**

**Property 29: Notification Delivery Timing**
*For any* scheduled notification, it should be delivered within 1 minute of the scheduled time.
**Validates: Requirements 6.2**

**Property 30: Reminder State Management**
*For any* reminder, when dismissed or snoozed, its status should update correctly and rescheduling should occur if configured.
**Validates: Requirements 6.3**

**Property 31: Recurring Reminder Repetition**
*For any* recurring reminder, it should be rescheduled automatically according to its frequency (daily, weekly, custom).
**Validates: Requirements 6.4**

**Property 32: Notification Preference Enforcement**
*For any* user with notifications disabled, no notifications should be delivered regardless of scheduled reminders.
**Validates: Requirements 6.5**

**Property 33: Notification Batching**
*For any* set of notifications scheduled within 15 minutes for the same user, they should be batched into a single delivery.
**Validates: Requirements 6.6**

### Group AI Room Properties

**Property 34: Room Creation Uniqueness**
*For any* created AI room, it should be assigned a unique identifier that doesn't conflict with existing rooms.
**Validates: Requirements 7.1**

**Property 35: Room Participant Management**
*For any* user joining a room, they should be added to the participant list and granted access to message history.
**Validates: Requirements 7.2**

**Property 36: Message Broadcasting**
*For any* message sent in a room, it should be broadcast to all current participants and stored in the database.
**Validates: Requirements 7.3**

**Property 37: AI Room Response Triggering**
*For any* message mentioning AI (@ai, @partnerai, @mentor), the system should generate an AI response considering the group context.
**Validates: Requirements 7.4**

**Property 38: Room Visibility Enforcement**
*For any* public room, it should be discoverable in search; for any private room, it should only be accessible via invitation.
**Validates: Requirements 7.5**

**Property 39: Room Access Revocation**
*For any* participant removed from a room, they should immediately lose access to send messages and view new messages.
**Validates: Requirements 7.6**

**Property 40: Room Capacity Limit**
*For any* room, the system should reject join requests when the participant count reaches 50.
**Validates: Requirements 7.7**

### Analytics Properties

**Property 41: Dashboard Metric Completeness**
*For any* user accessing the analytics dashboard, it should display goal completion rates, habit streaks, and activity trends.
**Validates: Requirements 8.1**

**Property 42: Productivity Score Calculation**
*For any* user, the weekly productivity score should be calculated using the formula: (goal_completion_rate * 40) + (habit_adherence * 30) + (consistency_score * 30).
**Validates: Requirements 8.2**

**Property 43: Time Range Filtering**
*For any* selected time range, analytics data should only include events within that date range.
**Validates: Requirements 8.3**

**Property 44: Chart Data Accuracy**
*For any* analytics chart, the underlying data should accurately reflect the user's actual goal completions and habit logs.
**Validates: Requirements 8.4**

**Property 45: AI Insight Generation**
*For any* user with sufficient data (>7 days of activity), the system should generate AI insights about patterns and recommendations.
**Validates: Requirements 8.5**

**Property 46: Real-Time Dashboard Updates**
*For any* goal completion or habit log, the dashboard metrics should update within 5 seconds.
**Validates: Requirements 8.6**

### API Access Properties

**Property 47: API Key Generation Security**
*For any* generated API key, it should be cryptographically secure (minimum 32 bytes entropy) and displayed only once.
**Validates: Requirements 10.1**

**Property 48: API Key Authentication**
*For any* API request with a valid key, the system should authenticate the user and process the request.
**Validates: Requirements 10.2**

**Property 49: Rate Limit Enforcement**
*For any* API request exceeding the user's tier rate limit, the system should return HTTP 429 with a Retry-After header.
**Validates: Requirements 10.3**

**Property 50: API Key Revocation**
*For any* revoked API key, subsequent requests using that key should be rejected with HTTP 401.
**Validates: Requirements 10.6**

### Performance Properties

**Property 51: API Response Time**
*For any* API endpoint, 95% of requests should complete within 2 seconds under normal load.
**Validates: Requirements 11.1**

**Property 52: Streaming Response Latency**
*For any* AI streaming response, the first token should be delivered within 1 second of the request.
**Validates: Requirements 11.2**

**Property 53: Database Query Performance**
*For any* database query, 99% should complete within 100ms.
**Validates: Requirements 11.6**

### Security Properties

**Property 54: Data Encryption at Rest**
*For any* data stored in the database, it should be encrypted using AES-256 encryption.
**Validates: Requirements 12.1**

**Property 55: TLS Encryption**
*For any* API request, the connection should use TLS 1.3 or higher.
**Validates: Requirements 12.2**

**Property 56: Session Token Expiration**
*For any* session token, it should expire exactly 24 hours after creation.
**Validates: Requirements 12.3**

**Property 57: Brute Force Protection**
*For any* user account, after 5 failed login attempts, the account should be locked for 15 minutes.
**Validates: Requirements 12.4**

**Property 58: Consent-Based Data Usage**
*For any* user conversation data, it should only be anonymized for AI training if the user has explicitly consented.
**Validates: Requirements 12.6**

### Cost Optimization Properties

**Property 59: Model Selection Optimization**
*For any* AI request, the system should route to the most cost-effective model that meets the complexity requirements (simple→GPT-3.5, complex→GPT-4).
**Validates: Requirements 13.1**

**Property 60: Response Caching**
*For any* AI query, if a semantically similar query was made within the cache TTL, the cached response should be returned.
**Validates: Requirements 13.2**

**Property 61: Usage Limit Enforcement**
*For any* user, when their AI usage exceeds their tier limit, subsequent requests should be throttled or rejected.
**Validates: Requirements 13.4**

**Property 62: Embedding Batching**
*For any* set of embedding generation requests within a 5-second window, they should be batched into a single API call.
**Validates: Requirements 13.5**

### Observability Properties

**Property 63: Request Logging Completeness**
*For any* API request, the log entry should contain timestamp, user ID, endpoint, HTTP method, and response time.
**Validates: Requirements 14.1**

**Property 64: Error Context Capture**
*For any* error, the log should include the full stack trace, error message, and relevant context (user ID, request ID).
**Validates: Requirements 14.2**

**Property 65: Metrics Tracking**
*For any* request, the system should track and expose metrics for response time, error rate, and AI cost.
**Validates: Requirements 14.3**

**Property 66: Critical Error Alerting**
*For any* critical error (5xx errors, database connection failures), an alert should be sent to the operations team within 2 minutes.
**Validates: Requirements 14.4**

**Property 67: Log Retention**
*For any* log entry, it should be retained for 90 days in hot storage and then archived.
**Validates: Requirements 14.5**

**Property 68: Distributed Tracing**
*For any* request spanning multiple services, a trace ID should propagate through all services and be included in logs.
**Validates: Requirements 14.6**


## Error Handling

### Error Classification

**Error Categories**:

1. **Client Errors (4xx)**:
   - 400 Bad Request: Invalid input data
   - 401 Unauthorized: Missing or invalid authentication
   - 403 Forbidden: Insufficient permissions
   - 404 Not Found: Resource doesn't exist
   - 409 Conflict: Resource state conflict
   - 422 Unprocessable Entity: Validation errors
   - 429 Too Many Requests: Rate limit exceeded

2. **Server Errors (5xx)**:
   - 500 Internal Server Error: Unexpected server error
   - 502 Bad Gateway: Upstream service failure
   - 503 Service Unavaila