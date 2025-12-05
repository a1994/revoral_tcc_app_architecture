# TCC App - Detailed Architecture Overview
**Revoral - Tobacco Cessation Counseling Platform**

---

## Executive Summary

This architecture is designed for:
- **Scale**: 1000 patients, 10 counsellors (Year 1), expandable to 10K+ users
- **Budget**: <$500/month infrastructure cost
- **Timeline**: 3-month MVP launch
- **Platforms**: iOS & Android (Flutter)
- **Team**: Self-managed with in-house DevOps
- **Geography**: Multi-region support for expansion

---

## Technology Stack Decisions

### Frontend (Mobile Apps)
- **Framework**: Flutter 3.x
- **State Management**: Riverpod (scalable, testable)
- **Local Database**: Hive (encrypted, offline-first)
- **Real-time**: WebSocket (socket_io_client)
- **Security**: flutter_secure_storage, local_auth (biometrics)

**Why Flutter?**
- Single codebase = 40% faster development
- Native performance for both platforms
- Strong security features for healthcare
- Excellent offline support
- Cost-effective for <$500 budget

### Backend Architecture
- **API Layer**: Node.js (Express.js/Fastify) + TypeScript
- **Database**: PostgreSQL 15 (primary data)
- **Cache**: Redis 7.x (sessions, real-time data)
- **Real-time**: Socket.io (chat, notifications)
- **File Storage**: MinIO (self-hosted S3-compatible)
- **Queue**: BullMQ + Redis (background jobs)

**Why This Stack?**
- Node.js: Handles real-time WebSockets efficiently
- PostgreSQL: ACID compliance for healthcare data
- Redis: Fast caching, pub/sub for real-time
- MinIO: Self-hosted = no AWS S3 costs
- All can run on single VPS initially

### AI/ML Stack (Self-Hosted)
- **LLM**: Ollama + Llama 3.1 (8B model)
- **Vector DB**: Qdrant (for context-aware AI)
- **ML Framework**: Python + scikit-learn (pattern analysis)
- **Serving**: FastAPI (Python microservice)

**Why Self-Hosted?**
- Zero per-API-call costs
- Complete data privacy
- ~$80/month GPU instance
- Can run on same server as backend initially

---

## Infrastructure Design

### Phase 1: MVP (Month 1-3) - Single Server
**Cost: ~$250/month**

```
Single VPS (Hetzner/DigitalOcean)
├── 16 GB RAM, 8 vCPU, 320 GB SSD
├── Docker Compose orchestration
├── Services:
│   ├── Node.js API (2 containers)
│   ├── PostgreSQL
│   ├── Redis
│   ├── MinIO
│   ├── Nginx (reverse proxy)
│   └── AI Service (Ollama)
```

### Phase 2: Scaled (Month 4-12) - Distributed
**Cost: ~$450/month**

```
Load Balancer ($20/month)
├── API Servers (2x VPS) - $150/month
├── Database Server (1x VPS) - $120/month
├── AI/ML Server (1x GPU) - $80/month
├── Redis Cluster - $50/month
└── MinIO Storage - $30/month
```

---

## Cost Breakdown (Monthly)

| Component | MVP (0-3M) | Scale (4-12M) |
|-----------|------------|---------------|
| Main VPS | $200 | - |
| API Servers | - | $150 |
| Database | Included | $120 |
| AI/ML Server | $50 | $80 |
| Storage | Included | $30 |
| Load Balancer | - | $20 |
| Redis | Included | $50 |
| **TOTAL** | **$250** | **$450** |

**Savings vs Cloud Managed**: ~$2000/month (80% cost reduction)

---

## System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                                 │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │   Admin      │  │  Counsellor  │  │   Patient    │              │
│  │   Flutter    │  │   Flutter    │  │   Flutter    │              │
│  │     App      │  │     App      │  │     App      │              │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘              │
│         │                  │                  │                       │
└─────────┼──────────────────┼──────────────────┼───────────────────────┘
          │                  │                  │
          │         HTTPS/WSS (SSL/TLS)         │
          │                  │                  │
┌─────────┼──────────────────┼──────────────────┼───────────────────────┐
│         │         API GATEWAY LAYER           │                       │
├─────────┴──────────────────┴──────────────────┴───────────────────────┤
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────┐   │
│  │              Nginx Reverse Proxy + Load Balancer              │   │
│  │   - SSL Termination                                            │   │
│  │   - Rate Limiting (100 req/min per user)                      │   │
│  │   - DDoS Protection                                            │   │
│  │   - Request Routing                                            │   │
│  └───────────────────┬───────────────────────────────────────────┘   │
│                      │                                                 │
└──────────────────────┼─────────────────────────────────────────────────┘
                       │
┌──────────────────────┼─────────────────────────────────────────────────┐
│         APPLICATION LAYER                                               │
├──────────────────────┴─────────────────────────────────────────────────┤
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │              Node.js API Servers (Clustered)                     │  │
│  │                                                                   │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │  │
│  │  │   Auth       │  │   Session    │  │   User       │          │  │
│  │  │   Service    │  │   Service    │  │   Service    │          │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘          │  │
│  │                                                                   │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │  │
│  │  │ Prescription │  │   Module     │  │   Tracker    │          │  │
│  │  │   Service    │  │   Service    │  │   Service    │          │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘          │  │
│  │                                                                   │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │  │
│  │  │   Chat       │  │   Alert      │  │  Analytics   │          │  │
│  │  │   Service    │  │   Service    │  │   Service    │          │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘          │  │
│  │                                                                   │  │
│  └─────────────────────────────────────────────────────────────────┘  │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │              Socket.io Server (Real-time)                        │  │
│  │   - Chat messaging                                                │  │
│  │   - Live notifications                                            │  │
│  │   - Presence tracking                                             │  │
│  └─────────────────────────────────────────────────────────────────┘  │
│                                                                          │
└──────────────────────┬──────────────────┬──────────────────────────────┘
                       │                  │
┌──────────────────────┼──────────────────┼──────────────────────────────┐
│         AI/ML LAYER  │                  │                              │
├──────────────────────┴──────────────────┴──────────────────────────────┤
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │              AI Service (FastAPI + Python)                       │  │
│  │                                                                   │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │  │
│  │  │   Ollama     │  │   Qdrant     │  │   ML Models  │          │  │
│  │  │  (Llama 3.1) │  │  (Vector DB) │  │  (Sklearn)   │          │  │
│  │  │              │  │              │  │              │          │  │
│  │  │ • Chatbot    │  │ • Context    │  │ • Craving    │          │  │
│  │  │ • Insights   │  │ • Memory     │  │   Prediction │          │  │
│  │  │ • Summaries  │  │ • RAG        │  │ • Trigger    │          │  │
│  │  │              │  │              │  │   Analysis   │          │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘          │  │
│  │                                                                   │  │
│  └─────────────────────────────────────────────────────────────────┘  │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
                       │
┌──────────────────────┼──────────────────────────────────────────────────┐
│         DATA LAYER   │                                                  │
├──────────────────────┴──────────────────────────────────────────────────┤
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │              PostgreSQL 15 (Primary Database)                    │  │
│  │                                                                   │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │  │
│  │  │    Users     │  │   Sessions   │  │ Prescriptions│          │  │
│  │  │   Schema     │  │   Schema     │  │   Schema     │          │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘          │  │
│  │                                                                   │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │  │
│  │  │   Trackers   │  │   Modules    │  │   Analytics  │          │  │
│  │  │   Schema     │  │   Schema     │  │   Schema     │          │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘          │  │
│  │                                                                   │  │
│  │  • Encrypted at rest (AES-256)                                   │  │
│  │  • Row-level security                                            │  │
│  │  • Automated backups (daily)                                     │  │
│  └─────────────────────────────────────────────────────────────────┘  │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │              Redis Cluster (Cache + Queue)                       │  │
│  │                                                                   │  │
│  │  • Session storage (JWT tokens)                                  │  │
│  │  • Real-time data cache                                          │  │
│  │  • Pub/Sub for notifications                                     │  │
│  │  • BullMQ job queues                                             │  │
│  └─────────────────────────────────────────────────────────────────┘  │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │              MinIO (Object Storage)                              │  │
│  │                                                                   │  │
│  │  • Prescription PDFs                                             │  │
│  │  • Module videos/documents                                       │  │
│  │  • User profile images                                           │  │
│  │  • Encrypted buckets                                             │  │
│  └─────────────────────────────────────────────────────────────────┘  │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────────┐
│         BACKGROUND JOBS LAYER                                            │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │              BullMQ Job Processors                               │    │
│  │                                                                   │    │
│  │  • Notification Scheduler (reminders)                            │    │
│  │  • Email/SMS Service                                             │    │
│  │  • Analytics Aggregator (nightly)                                │    │
│  │  • AI Report Generator                                           │    │
│  │  • Backup Manager                                                │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                            │
└──────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────────┐
│         MONITORING & LOGGING LAYER                                       │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│  • Prometheus (metrics)                                                   │
│  • Grafana (dashboards)                                                   │
│  • Loki (log aggregation)                                                 │
│  • Uptime Kuma (availability monitoring)                                  │
│  • All self-hosted                                                        │
│                                                                            │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## Database Schema Design

### Core Tables

#### 1. Users Table
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(20) NOT NULL CHECK (role IN ('admin', 'counsellor', 'patient')),
    status VARCHAR(20) DEFAULT 'active' CHECK (status IN ('active', 'inactive', 'suspended')),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    last_login TIMESTAMP,
    mfa_enabled BOOLEAN DEFAULT FALSE,
    mfa_secret VARCHAR(255)
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);
```

#### 2. Profiles Table (Polymorphic)
```sql
-- Admin Profiles
CREATE TABLE admin_profiles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    full_name VARCHAR(255) NOT NULL,
    phone VARCHAR(20),
    created_at TIMESTAMP DEFAULT NOW()
);

-- Counsellor Profiles
CREATE TABLE counsellor_profiles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    full_name VARCHAR(255) NOT NULL,
    photo_url TEXT,
    qualifications TEXT[],
    specialization VARCHAR(255),
    years_experience INTEGER,
    languages_spoken TEXT[],
    bio TEXT,
    rating DECIMAL(3,2) DEFAULT 0.00,
    total_patients INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Patient Profiles
CREATE TABLE patient_profiles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    counsellor_id UUID REFERENCES users(id),
    full_name VARCHAR(255) NOT NULL,
    date_of_birth DATE,
    phone VARCHAR(20),
    emergency_contact VARCHAR(20),
    tobacco_type VARCHAR(50),
    usage_years INTEGER,
    daily_consumption INTEGER,
    package_start_date DATE,
    package_end_date DATE,
    onboarding_completed BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_patient_counsellor ON patient_profiles(counsellor_id);
```

#### 3. Sessions Table
```sql
CREATE TABLE counselling_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id UUID REFERENCES users(id) ON DELETE CASCADE,
    counsellor_id UUID REFERENCES users(id) ON DELETE CASCADE,
    scheduled_at TIMESTAMP NOT NULL,
    duration_minutes INTEGER DEFAULT 30,
    status VARCHAR(20) DEFAULT 'scheduled' 
        CHECK (status IN ('scheduled', 'completed', 'missed', 'rescheduled', 'cancelled')),
    meeting_link TEXT,
    notes TEXT,
    attended BOOLEAN,
    attended_at TIMESTAMP,
    reschedule_count INTEGER DEFAULT 0,
    reschedule_reason TEXT,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_session_patient ON counselling_sessions(patient_id);
CREATE INDEX idx_session_counsellor ON counselling_sessions(counsellor_id);
CREATE INDEX idx_session_scheduled ON counselling_sessions(scheduled_at);
CREATE INDEX idx_session_status ON counselling_sessions(status);
```

#### 4. Prescriptions Table
```sql
CREATE TABLE prescriptions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id UUID REFERENCES users(id) ON DELETE CASCADE,
    counsellor_id UUID REFERENCES users(id),
    session_id UUID REFERENCES counselling_sessions(id),
    file_url TEXT NOT NULL,
    file_hash VARCHAR(64), -- SHA-256 for integrity
    content_encrypted TEXT,
    version INTEGER DEFAULT 1,
    status VARCHAR(20) DEFAULT 'draft' 
        CHECK (status IN ('draft', 'published', 'viewed', 'archived')),
    viewed_at TIMESTAMP,
    view_count INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE prescription_edit_history (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    prescription_id UUID REFERENCES prescriptions(id) ON DELETE CASCADE,
    edited_by UUID REFERENCES users(id),
    previous_version INTEGER,
    changes JSONB,
    reason TEXT,
    edited_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_prescription_patient ON prescriptions(patient_id);
CREATE INDEX idx_prescription_edit ON prescription_edit_history(prescription_id);
```

#### 5. Modules & Content Table
```sql
CREATE TABLE educational_modules (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title VARCHAR(255) NOT NULL,
    description TEXT,
    week_number INTEGER,
    content_type VARCHAR(20) CHECK (content_type IN ('video', 'article', 'quiz', 'exercise')),
    content_url TEXT,
    duration_minutes INTEGER,
    order_index INTEGER,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE patient_module_progress (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id UUID REFERENCES users(id) ON DELETE CASCADE,
    module_id UUID REFERENCES educational_modules(id),
    status VARCHAR(20) DEFAULT 'not_started' 
        CHECK (status IN ('not_started', 'in_progress', 'completed')),
    started_at TIMESTAMP,
    completed_at TIMESTAMP,
    time_spent_seconds INTEGER DEFAULT 0,
    quiz_score DECIMAL(5,2),
    assignment_submitted BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_module_progress ON patient_module_progress(patient_id, module_id);
```

#### 6. Tobacco Tracker Table
```sql
CREATE TABLE tobacco_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id UUID REFERENCES users(id) ON DELETE CASCADE,
    log_type VARCHAR(20) CHECK (log_type IN ('cigarette', 'chewing', 'vape', 'other')),
    quantity INTEGER NOT NULL,
    timestamp TIMESTAMP DEFAULT NOW(),
    location_lat DECIMAL(10,8),
    location_lng DECIMAL(11,8),
    mood VARCHAR(50),
    cost_per_unit DECIMAL(10,2),
    notes TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_tobacco_patient_time ON tobacco_logs(patient_id, timestamp DESC);
```

#### 7. Craving & Trigger Tables
```sql
CREATE TABLE craving_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id UUID REFERENCES users(id) ON DELETE CASCADE,
    intensity INTEGER CHECK (intensity BETWEEN 1 AND 10),
    timestamp TIMESTAMP DEFAULT NOW(),
    mood VARCHAR(50),
    trigger_type VARCHAR(50),
    location VARCHAR(100),
    activity VARCHAR(100),
    coping_strategy_used TEXT,
    urge_passed BOOLEAN,
    duration_minutes INTEGER,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE trigger_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id UUID REFERENCES users(id) ON DELETE CASCADE,
    trigger_category VARCHAR(50) 
        CHECK (trigger_category IN ('stress', 'boredom', 'social', 'smell', 'alcohol', 'other')),
    emotion VARCHAR(50),
    intensity INTEGER CHECK (intensity BETWEEN 1 AND 10),
    coping_strategy TEXT,
    success_rating INTEGER CHECK (success_rating BETWEEN 1 AND 5),
    timestamp TIMESTAMP DEFAULT NOW(),
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_craving_patient_time ON craving_logs(patient_id, timestamp DESC);
CREATE INDEX idx_trigger_patient ON trigger_logs(patient_id);
```

#### 8. AI Chat Logs Table
```sql
CREATE TABLE ai_chat_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id UUID REFERENCES users(id) ON DELETE CASCADE,
    started_at TIMESTAMP DEFAULT NOW(),
    ended_at TIMESTAMP,
    total_messages INTEGER DEFAULT 0,
    outcome VARCHAR(50),
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE ai_chat_messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id UUID REFERENCES ai_chat_sessions(id) ON DELETE CASCADE,
    role VARCHAR(20) CHECK (role IN ('user', 'assistant')),
    content_encrypted TEXT NOT NULL,
    sentiment VARCHAR(20),
    risk_keywords TEXT[],
    timestamp TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_chat_session ON ai_chat_messages(session_id);
```

#### 9. SOS Alerts Table
```sql
CREATE TABLE sos_alerts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id UUID REFERENCES users(id) ON DELETE CASCADE,
    counsellor_id UUID REFERENCES users(id),
    severity VARCHAR(20) DEFAULT 'medium' 
        CHECK (severity IN ('low', 'medium', 'high', 'critical')),
    reason TEXT,
    location_lat DECIMAL(10,8),
    location_lng DECIMAL(11,8),
    status VARCHAR(20) DEFAULT 'open' 
        CHECK (status IN ('open', 'acknowledged', 'resolved')),
    acknowledged_by UUID REFERENCES users(id),
    acknowledged_at TIMESTAMP,
    resolved_at TIMESTAMP,
    followup_notes TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_sos_patient ON sos_alerts(patient_id);
CREATE INDEX idx_sos_status ON sos_alerts(status);
```

#### 10. Notifications Table
```sql
CREATE TABLE notifications (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    type VARCHAR(50) NOT NULL,
    title VARCHAR(255) NOT NULL,
    message TEXT NOT NULL,
    data JSONB,
    read BOOLEAN DEFAULT FALSE,
    read_at TIMESTAMP,
    sent_at TIMESTAMP DEFAULT NOW(),
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_notification_user ON notifications(user_id, read);
```

#### 11. Audit Logs Table
```sql
CREATE TABLE audit_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    action VARCHAR(100) NOT NULL,
    resource_type VARCHAR(50),
    resource_id UUID,
    ip_address INET,
    user_agent TEXT,
    changes JSONB,
    timestamp TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_audit_user ON audit_logs(user_id);
CREATE INDEX idx_audit_time ON audit_logs(timestamp DESC);
CREATE INDEX idx_audit_resource ON audit_logs(resource_type, resource_id);
```

#### 12. Streaks & Rewards Table
```sql
CREATE TABLE patient_streaks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id UUID REFERENCES users(id) ON DELETE CASCADE,
    streak_type VARCHAR(50), -- 'daily_login', 'tobacco_free', 'module_completion'
    current_streak INTEGER DEFAULT 0,
    longest_streak INTEGER DEFAULT 0,
    last_activity_date DATE,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    UNIQUE(patient_id, streak_type)
);

CREATE TABLE badges (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) NOT NULL,
    description TEXT,
    icon_url TEXT,
    criteria JSONB,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE patient_badges (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id UUID REFERENCES users(id) ON DELETE CASCADE,
    badge_id UUID REFERENCES badges(id),
    earned_at TIMESTAMP DEFAULT NOW(),
    UNIQUE(patient_id, badge_id)
);

CREATE INDEX idx_streak_patient ON patient_streaks(patient_id);
```

---

## Security Architecture

### 1. Authentication Flow

```
┌──────────────┐
│   Client     │
│   (Flutter)  │
└──────┬───────┘
       │ 1. Login (email + password)
       │
       ▼
┌──────────────────────────────────┐
│   API Gateway (Nginx)            │
│   - Rate Limiting                │
│   - Request Validation           │
└──────┬───────────────────────────┘
       │
       ▼
┌──────────────────────────────────┐
│   Auth Service (Node.js)         │
│   - Bcrypt password verify       │
│   - Generate JWT                 │
│   - MFA validation (if enabled)  │
└──────┬───────────────────────────┘
       │ 2. JWT Token + Refresh Token
       │
       ▼
┌──────────────────────────────────┐
│   Redis (Session Store)          │
│   - Store refresh token          │
│   - TTL: 7 days                  │
└──────────────────────────────────┘
       │
       ▼
┌──────────────┐
│   Client     │
│   Stores JWT in                  │
│   flutter_secure_storage         │
└──────────────┘
```

**JWT Payload**:
```json
{
  "userId": "uuid",
  "role": "patient|counsellor|admin",
  "email": "user@example.com",
  "iat": 1234567890,
  "exp": 1234567890
}
```

### 2. Authorization (Role-Based Access Control)

```typescript
// Middleware Example
const rolePermissions = {
  admin: ['*'], // Full access
  counsellor: [
    'read:own_patients',
    'read:own_sessions',
    'write:prescriptions',
    'read:modules',
    'write:session_notes'
  ],
  patient: [
    'read:own_profile',
    'write:own_logs',
    'read:own_prescriptions',
    'read:modules',
    'write:chat'
  ]
};
```

### 3. Data Encryption

#### At Rest:
- **Database**: PostgreSQL with AES-256 encryption
- **Files**: MinIO with server-side encryption (SSE)
- **Sensitive Fields**: Application-level encryption using `crypto-js`

```typescript
// Encryption for sensitive data
import CryptoJS from 'crypto-js';

const encryptField = (data: string): string => {
  return CryptoJS.AES.encrypt(data, process.env.ENCRYPTION_KEY).toString();
};

const decryptField = (encrypted: string): string => {
  const bytes = CryptoJS.AES.decrypt(encrypted, process.env.ENCRYPTION_KEY);
  return bytes.toString(CryptoJS.enc.Utf8);
};
```

#### In Transit:
- **TLS 1.3** for all API communication
- **Certificate pinning** in Flutter app
- **WSS (WebSocket Secure)** for real-time chat

### 4. Screenshot & Screen Recording Prevention

```dart
// Flutter implementation
import 'package:flutter_windowmanager/flutter_windowmanager.dart';

class SecurityService {
  static Future<void> enableScreenshotProtection() async {
    await FlutterWindowManager.addFlags(
      FlutterWindowManager.FLAG_SECURE
    );
  }
  
  // Camera detection for lens blur
  static Future<void> startCameraDetection() async {
    // Monitor ambient light sensor
    // Detect camera lens reflection patterns
    // Blur screen if suspicious activity
  }
}
```

### 5. Security Headers (Nginx)

```nginx
add_header X-Frame-Options "DENY" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
add_header Content-Security-Policy "default-src 'self'" always;
add_header Referrer-Policy "no-referrer" always;
```

### 6. Rate Limiting Strategy

| Endpoint Type | Rate Limit | Window |
|--------------|------------|---------|
| Login | 5 attempts | 15 min |
| API (authenticated) | 100 requests | 1 min |
| File Upload | 10 uploads | 1 hour |
| AI Chat | 30 messages | 5 min |
| Password Reset | 3 attempts | 1 hour |

---

## API Design & Endpoints

### RESTful API Structure

**Base URL**: `https://api.revoral.com/v1`

#### Authentication Endpoints
```
POST   /auth/login                    # User login
POST   /auth/logout                   # User logout
POST   /auth/refresh                  # Refresh JWT token
POST   /auth/forgot-password          # Request password reset
POST   /auth/reset-password           # Reset password with token
POST   /auth/mfa/enable               # Enable MFA
POST   /auth/mfa/verify               # Verify MFA code
```

#### Admin Endpoints
```
GET    /admin/dashboard               # Dashboard overview
GET    /admin/counsellors             # List all counsellors
POST   /admin/counsellors             # Create counsellor
PUT    /admin/counsellors/:id         # Update counsellor
DELETE /admin/counsellors/:id         # Delete counsellor
GET    /admin/patients                # List all patients
GET    /admin/patients/:id            # Get patient details
PUT    /admin/patients/:id/assign     # Assign patient to counsellor
GET    /admin/sessions                # All sessions (with filters)
GET    /admin/prescriptions           # All prescriptions
PUT    /admin/prescriptions/:id       # Edit prescription (admin only)
GET    /admin/analytics/engagement    # Engagement analytics
GET    /admin/analytics/adherence     # Adherence reports
GET    /admin/analytics/counsellor/:id # Counsellor performance
GET    /admin/audit-logs              # Full audit logs
```

#### Counsellor Endpoints
```
GET    /counsellor/profile            # Own profile
PUT    /counsellor/profile            # Update profile
GET    /counsellor/patients           # Assigned patients only
GET    /counsellor/patients/:id       # Patient details
GET    /counsellor/calendar           # Own calendar
POST   /counsellor/slots              # Add available slots
DELETE /counsellor/slots/:id          # Remove slot
GET    /counsellor/sessions           # Own sessions
PUT    /counsellor/sessions/:id/notes # Add session notes
POST   /counsellor/prescriptions      # Create prescription
GET    /counsellor/prescriptions/:id  # View prescription
GET    /counsellor/modules/progress/:patientId # Patient module progress
```

#### Patient Endpoints
```
GET    /patient/profile               # Own profile
PUT    /patient/profile               # Update profile
GET    /patient/counsellor            # Assigned counsellor info
GET    /patient/sessions              # Own sessions
POST   /patient/sessions/book         # Book session
PUT    /patient/sessions/:id/reschedule # Reschedule session
GET    /patient/prescriptions         # Own prescriptions
PUT    /patient/prescriptions/:id/viewed # Mark prescription as viewed
GET    /patient/modules               # Available modules
GET    /patient/modules/:id           # Module details
POST   /patient/modules/:id/progress  # Update progress
POST   /patient/tobacco-logs          # Log tobacco use
GET    /patient/tobacco-logs          # Get logs with analytics
POST   /patient/craving-logs          # Log craving
GET    /patient/craving-logs          # Get craving history
POST   /patient/trigger-logs          # Log trigger
GET    /patient/trigger-logs          # Get trigger analysis
GET    /patient/streaks               # Get current streaks
GET    /patient/badges                # Get earned badges
POST   /patient/sos                   # Trigger SOS alert
```

#### AI Endpoints
```
POST   /ai/chat                       # Send message to AI assistant
GET    /ai/chat/history/:sessionId    # Get chat history
POST   /ai/insights/cravings          # Get craving predictions
POST   /ai/insights/triggers          # Get trigger analysis
POST   /ai/summary/weekly             # Generate weekly summary
```

#### Notification Endpoints
```
GET    /notifications                 # Get user notifications
PUT    /notifications/:id/read        # Mark as read
PUT    /notifications/read-all        # Mark all as read
DELETE /notifications/:id             # Delete notification
```

### API Response Format

**Success Response**:
```json
{
  "success": true,
  "data": { },
  "message": "Operation successful",
  "timestamp": "2025-12-04T10:30:00Z"
}
```

**Error Response**:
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
  "timestamp": "2025-12-04T10:30:00Z"
}
```

---

## Real-time Features Architecture

### WebSocket Implementation (Socket.io)

#### Connection Flow
```javascript
// Server-side (Node.js)
io.use(async (socket, next) => {
  // JWT authentication
  const token = socket.handshake.auth.token;
  const user = await verifyJWT(token);
  socket.user = user;
  next();
});

io.on('connection', (socket) => {
  // Join user-specific room
  socket.join(`user:${socket.user.id}`);
  
  // Join role-specific rooms
  if (socket.user.role === 'counsellor') {
    socket.join(`counsellor:${socket.user.id}`);
  }
  
  // Handle events
  socket.on('chat:message', handleChatMessage);
  socket.on('typing', handleTyping);
  socket.on('disconnect', handleDisconnect);
});
```

#### Real-time Events

**Chat Messaging**:
```javascript
// Client sends
socket.emit('chat:message', {
  sessionId: 'uuid',
  content: 'encrypted_message',
  type: 'text' // or 'image', 'file'
});

// Server broadcasts
io.to(`session:${sessionId}`).emit('chat:message', {
  id: 'uuid',
  senderId: 'uuid',
  content: 'encrypted_message',
  timestamp: '2025-12-04T10:30:00Z'
});
```

**Live Notifications**:
```javascript
// Server pushes notification
io.to(`user:${userId}`).emit('notification', {
  id: 'uuid',
  type: 'session_reminder',
  title: 'Session Starting Soon',
  message: 'Your session starts in 60 minutes',
  data: { sessionId: 'uuid' },
  timestamp: '2025-12-04T10:30:00Z'
});
```

**SOS Alerts** (Non-instant but prioritized):
```javascript
// Patient triggers SOS
socket.emit('sos:trigger', {
  reason: 'Strong craving',
  severity: 'high'
});

// Server notifies counsellor and admin
io.to(`counsellor:${counsellorId}`).emit('sos:alert', {
  patientId: 'uuid',
  patientName: 'John Doe',
  severity: 'high',
  reason: 'Strong craving',
  timestamp: '2025-12-04T10:30:00Z'
});

// Also store in database for tracking
await createSOSAlert(data);
```

**Presence Tracking**:
```javascript
// Track online status
socket.on('presence:update', (status) => {
  redis.setex(`presence:${socket.user.id}`, 300, status);
  socket.broadcast.emit('presence:change', {
    userId: socket.user.id,
    status: status // 'online', 'away', 'offline'
  });
});
```

---

## AI/ML Implementation Details

### 1. Self-Hosted AI Stack Setup

#### Ollama + Llama 3.1 Configuration
```yaml
# docker-compose.yml
services:
  ollama:
    image: ollama/ollama:latest
    container_name: tcc_ollama
    ports:
      - "11434:11434"
    volumes:
      - ollama_data:/root/.ollama
    environment:
      - OLLAMA_HOST=0.0.0.0
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
```

#### AI Service (FastAPI)
```python
# ai_service/main.py
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
import ollama
from qdrant_client import QdrantClient
from typing import List, Optional

app = FastAPI()

# Initialize Ollama client
ollama_client = ollama.Client(host='http://ollama:11434')

# Initialize Qdrant for vector search
qdrant = QdrantClient(host="qdrant", port=6333)

class ChatRequest(BaseModel):
    patient_id: str
    message: str
    context: Optional[List[dict]] = None

class ChatResponse(BaseModel):
    response: str
    sentiment: str
    risk_level: str
    suggestions: List[str]

@app.post("/chat", response_model=ChatResponse)
async def chat_with_ai(request: ChatRequest):
    # Get patient context from vector DB
    context = await get_patient_context(request.patient_id)
    
    # Build prompt with context
    system_prompt = f"""You are a compassionate tobacco cessation counselor AI.
Patient context: {context}
Provide supportive, evidence-based guidance.
If patient shows signs of relapse risk, be extra supportive.
Keep responses under 150 words."""
    
    # Stream response from Llama
    response = ollama_client.chat(
        model='llama3.1:8b',
        messages=[
            {'role': 'system', 'content': system_prompt},
            {'role': 'user', 'content': request.message}
        ],
        stream=False
    )
    
    # Analyze sentiment and risk
    sentiment = analyze_sentiment(request.message)
    risk_level = assess_risk(request.message, context)
    
    # Generate suggestions
    suggestions = generate_coping_suggestions(risk_level)
    
    return ChatResponse(
        response=response['message']['content'],
        sentiment=sentiment,
        risk_level=risk_level,
        suggestions=suggestions
    )

async def get_patient_context(patient_id: str):
    # Retrieve recent logs, cravings, triggers from vector DB
    results = qdrant.search(
        collection_name="patient_contexts",
        query_vector=embed_patient_id(patient_id),
        limit=5
    )
    return results

def analyze_sentiment(text: str) -> str:
    # Simple sentiment analysis
    # Can use transformers library for better accuracy
    negative_words = ['stress', 'anxious', 'craving', 'difficult', 'hard']
    positive_words = ['better', 'good', 'progress', 'proud', 'strong']
    
    text_lower = text.lower()
    neg_count = sum(1 for word in negative_words if word in text_lower)
    pos_count = sum(1 for word in positive_words if word in text_lower)
    
    if neg_count > pos_count:
        return 'negative'
    elif pos_count > neg_count:
        return 'positive'
    return 'neutral'

def assess_risk(message: str, context: dict) -> str:
    # Risk assessment based on keywords and patterns
    high_risk_keywords = ['relapse', 'give up', 'can\'t do this', 'too hard']
    medium_risk_keywords = ['difficult', 'struggling', 'stress']
    
    message_lower = message.lower()
    
    if any(keyword in message_lower for keyword in high_risk_keywords):
        return 'high'
    elif any(keyword in message_lower for keyword in medium_risk_keywords):
        return 'medium'
    return 'low'

def generate_coping_suggestions(risk_level: str) -> List[str]:
    suggestions = {
        'high': [
            'Try the 4-7-8 breathing technique',
            'Contact your counselor immediately',
            'Take a 10-minute walk',
            'Use your craving tracking app'
        ],
        'medium': [
            'Practice mindfulness meditation',
            'Drink a glass of water',
            'Review your progress so far',
            'Call a supportive friend'
        ],
        'low': [
            'Keep up the great work!',
            'Log your daily progress',
            'Celebrate small wins'
        ]
    }
    return suggestions.get(risk_level, suggestions['low'])
```

### 2. Craving Prediction Model

```python
# ml_models/craving_predictor.py
import numpy as np
from sklearn.ensemble import RandomForestClassifier
from sklearn.preprocessing import StandardScaler
import joblib

class CravingPredictor:
    def __init__(self):
        self.model = None
        self.scaler = StandardScaler()
        
    def train(self, patient_data):
        """
        Features:
        - Hour of day
        - Day of week
        - Time since last craving
        - Average daily tobacco use
        - Stress level (from mood logs)
        - Common trigger presence
        """
        X = self.prepare_features(patient_data)
        y = patient_data['had_craving']  # Binary: 0 or 1
        
        X_scaled = self.scaler.fit_transform(X)
        
        self.model = RandomForestClassifier(
            n_estimators=100,
            max_depth=10,
            random_state=42
        )
        self.model.fit(X_scaled, y)
        
    def predict_next_craving(self, patient_id, current_hour):
        """Predict likelihood of craving in next hour"""
        features = self.get_current_features(patient_id, current_hour)
        features_scaled = self.scaler.transform([features])
        
        probability = self.model.predict_proba(features_scaled)[0][1]
        
        return {
            'patient_id': patient_id,
            'predicted_hour': current_hour + 1,
            'probability': probability,
            'risk_level': 'high' if probability > 0.7 else 'medium' if probability > 0.4 else 'low'
        }
    
    def prepare_features(self, data):
        # Extract relevant features from patient data
        features = []
        for record in data:
            features.append([
                record['hour'],
                record['day_of_week'],
                record['time_since_last_craving'],
                record['avg_daily_use'],
                record['stress_level'],
                record['trigger_present']
            ])
        return np.array(features)
```

### 3. Trigger Pattern Analysis

```python
# ml_models/trigger_analyzer.py
from sklearn.cluster import KMeans
import pandas as pd

class TriggerAnalyzer:
    def analyze_patterns(self, patient_id, trigger_logs):
        """Identify common trigger patterns"""
        df = pd.DataFrame(trigger_logs)
        
        # Clustering triggers by time and category
        features = df[['hour', 'day_of_week', 'intensity']]
        kmeans = KMeans(n_clusters=3, random_state=42)
        df['cluster'] = kmeans.fit_predict(features)
        
        # Find most common triggers per cluster
        patterns = []
        for cluster in range(3):
            cluster_data = df[df['cluster'] == cluster]
            pattern = {
                'cluster_id': cluster,
                'common_time': cluster_data['hour'].mode()[0],
                'common_day': cluster_data['day_of_week'].mode()[0],
                'top_triggers': cluster_data['trigger_category'].value_counts().head(3).to_dict(),
                'avg_intensity': cluster_data['intensity'].mean()
            }
            patterns.append(pattern)
        
        return patterns
    
    def recommend_strategies(self, patterns):
        """Recommend coping strategies based on patterns"""
        recommendations = []
        
        strategy_map = {
            'stress': ['Deep breathing', 'Progressive muscle relaxation', 'Short walk'],
            'boredom': ['Hobby engagement', 'Physical exercise', 'Social connection'],
            'social': ['Assertiveness training', 'Alternative activities', 'Support system'],
            'alcohol': ['Avoid triggers', 'Plan ahead', 'Alternative beverages']
        }
        
        for pattern in patterns:
            top_trigger = list(pattern['top_triggers'].keys())[0]
            recommendations.append({
                'trigger': top_trigger,
                'time': f"{pattern['common_time']}:00",
                'strategies': strategy_map.get(top_trigger, ['Mindfulness', 'Distraction'])
            })
        
        return recommendations
```

### 4. AI Integration with Backend

```typescript
// backend/services/aiService.ts
import axios from 'axios';

const AI_SERVICE_URL = process.env.AI_SERVICE_URL || 'http://ai-service:8000';

export class AIService {
  async getChatResponse(patientId: string, message: string, context?: any[]) {
    try {
      const response = await axios.post(`${AI_SERVICE_URL}/chat`, {
        patient_id: patientId,
        message: message,
        context: context
      });
      
      return response.data;
    } catch (error) {
      console.error('AI service error:', error);
      throw new Error('Failed to get AI response');
    }
  }
  
  async predictCravings(patientId: string) {
    const response = await axios.post(`${AI_SERVICE_URL}/predict/cravings`, {
      patient_id: patientId
    });
    
    return response.data;
  }
  
  async analyzeTriggers(patientId: string, triggerLogs: any[]) {
    const response = await axios.post(`${AI_SERVICE_URL}/analyze/triggers`, {
      patient_id: patientId,
      trigger_logs: triggerLogs
    });
    
    return response.data;
  }
  
  async generateWeeklySummary(patientId: string, weekData: any) {
    const response = await axios.post(`${AI_SERVICE_URL}/summary/weekly`, {
      patient_id: patientId,
      week_data: weekData
    });
    
    return response.data;
  }
}
```

---

## Deployment Strategy

### Development Environment Setup

#### Docker Compose for Local Development
```yaml
# docker-compose.dev.yml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    container_name: tcc_postgres_dev
    environment:
      POSTGRES_DB: tcc_db
      POSTGRES_USER: tcc_user
      POSTGRES_PASSWORD: dev_password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    container_name: tcc_redis_dev
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

  minio:
    image: minio/minio:latest
    container_name: tcc_minio_dev
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    ports:
      - "9000:9000"
      - "9001:9001"
    volumes:
      - minio_data:/data

  ollama:
    image: ollama/ollama:latest
    container_name: tcc_ollama_dev
    ports:
      - "11434:11434"
    volumes:
      - ollama_data:/root/.ollama

  api:
    build: ./backend
    container_name: tcc_api_dev
    environment:
      NODE_ENV: development
      DATABASE_URL: postgresql://tcc_user:dev_password@postgres:5432/tcc_db
      REDIS_URL: redis://redis:6379
    ports:
      - "3000:3000"
    volumes:
      - ./backend:/app
      - /app/node_modules
    depends_on:
      - postgres
      - redis

volumes:
  postgres_data:
  redis_data:
  minio_data:
  ollama_data:
```

### Production Deployment (VPS)

**Server Specs (MVP)**:
- Provider: Hetzner CPX41
- RAM: 16 GB, vCPU: 8, Storage: 320 GB SSD
- Cost: ~$200/month

**Setup Script**:
```bash
#!/bin/bash
# Update system
apt update && apt upgrade -y

# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh
apt install docker-compose -y

# Setup SSL
apt install nginx certbot python3-certbot-nginx -y
certbot --nginx -d api.revoral.com

# Clone and deploy
cd /opt
git clone https://github.com/revoral/tcc-app.git
cd tcc-app
cp .env.example .env.production
docker-compose -f docker-compose.prod.yml up -d
```

---

## Monitoring & Observability

### Prometheus + Grafana Stack

**Key Metrics**:
- API response times (p50, p95, p99)
- Request rate per endpoint
- Error rates (4xx, 5xx)
- WebSocket connections
- Database query performance
- AI service response time
- Daily active users
- Session booking rate
- SOS alert count

**Alerting Rules**:
- High error rate (>5% for 5 min)
- Slow API response (>2s p95)
- Database connection high (>80)
- High memory usage (>90%)
- SOS not acknowledged (>10 min)

---

## Development Roadmap

### Phase 1: MVP (Months 1-3)

#### Month 1: Foundation
**Week 1-2: Backend Setup**
- ✓ Setup development environment
- ✓ Database schema implementation
- ✓ Authentication & authorization
- ✓ User management APIs
- ✓ Session management APIs

**Week 3-4: Core Features**
- ✓ Prescription management
- ✓ Module content APIs
- ✓ Calendar & slot booking
- ✓ File upload (MinIO integration)
- ✓ Basic notifications

**Deliverables**: Backend APIs 60% complete

#### Month 2: Frontend & AI
**Week 5-6: Flutter App Foundation**
- ✓ Project setup (Flutter 3.x)
- ✓ Authentication screens
- ✓ Admin dashboard
- ✓ Counsellor dashboard
- ✓ State management (Riverpod)

**Week 7-8: AI Integration**
- ✓ Ollama setup with Llama 3.1
- ✓ AI chat service
- ✓ Craving prediction model
- ✓ Trigger analysis
- ✓ Backend-AI integration

**Deliverables**: Frontend 50% complete, AI service operational

#### Month 3: Integration & Launch
**Week 9-10: Complete Features**
- ✓ Tobacco tracker implementation
- ✓ Craving & trigger logs
- ✓ Real-time chat (Socket.io)
- ✓ SOS alerts
- ✓ Streak & rewards system

**Week 11: Testing & Polish**
- ✓ End-to-end testing
- ✓ Security audit
- ✓ Performance optimization
- ✓ Bug fixes
- ✓ UI/UX refinements

**Week 12: Deployment**
- ✓ Production server setup
- ✓ SSL configuration
- ✓ Monitoring setup
- ✓ App store submissions
- ✓ Soft launch

**Deliverables**: MVP launched on iOS & Android

---

### Phase 2: Enhancement (Months 4-6)

**Month 4: Patient Panel**
- Patient mobile app (full features)
- Enhanced AI chatbot
- Offline mode
- Push notifications optimization

**Month 5: Analytics & Insights**
- Advanced admin analytics
- Counsellor performance dashboard
- Patient engagement metrics
- Predictive relapse indicators

**Month 6: Advanced Features**
- Video consultations
- Group therapy sessions
- Community features (optional)
- Gamification enhancements

---

### Phase 3: Scale (Months 7-12)

**Month 7-8: Infrastructure Scaling**
- Migrate to distributed architecture
- Redis cluster setup
- Database replication
- Load balancer implementation
- CDN integration

**Month 9-10: Advanced AI**
- Custom ML model training
- Personalized intervention engine
- Voice-based AI assistant
- Image recognition for products

**Month 11-12: Geographic Expansion**
- Multi-language support
- Regional customization
- Partner integrations
- Corporate wellness programs

---

## Team Structure & Responsibilities

### Development Team (3-Month MVP)

**Backend Team (2 developers)**
- Node.js/TypeScript development
- Database design & optimization
- API development
- Security implementation
- 40 hours/week each

**Frontend Team (2 developers)**
- Flutter development (iOS & Android)
- UI/UX implementation
- State management
- Offline functionality
- 40 hours/week each

**AI/ML Engineer (1 developer)**
- AI service development (Python)
- Model training & deployment
- Ollama integration
- Analytics implementation
- 40 hours/week

**DevOps Engineer (1 part-time)**
- Infrastructure setup
- CI/CD pipelines
- Monitoring & logging
- Security hardening
- 20 hours/week

**QA Engineer (1 part-time)**
- Testing strategy
- Manual & automated testing
- Security testing
- Performance testing
- 20 hours/week

**UI/UX Designer (1 part-time)**
- App design
- User flows
- Prototyping
- Design system
- 20 hours/week

**Total Team**: 6-7 people

---

## Technology Decision Summary

### Why This Architecture?

**1. Flutter vs Native**
- ✓ 40% faster development
- ✓ Single codebase maintenance
- ✓ Native performance
- ✓ Cost-effective for budget
- ✗ Slightly larger app size

**2. Self-Hosted AI vs Cloud AI**
- ✓ Zero per-API costs
- ✓ Complete data privacy
- ✓ Predictable expenses
- ✓ Customizable models
- ✗ Initial setup complexity

**3. Monolithic Start vs Microservices**
- ✓ Faster MVP development
- ✓ Simpler deployment
- ✓ Lower initial costs
- ✓ Clear service boundaries for future split
- ✗ Requires refactoring for massive scale

**4. PostgreSQL vs NoSQL**
- ✓ ACID compliance (critical for healthcare)
- ✓ Strong data integrity
- ✓ Complex queries support
- ✓ Mature ecosystem
- ✗ Vertical scaling limits (not an issue for 10K users)

---

## Risk Mitigation

### Technical Risks

| Risk | Impact | Mitigation |
|------|--------|------------|
| AI model performance issues | Medium | Start with proven Llama 3.1, fallback to rule-based |
| Database bottleneck | Medium | Implement caching, read replicas, query optimization |
| Real-time chat scaling | Low | Socket.io clustering, Redis pub/sub |
| File storage costs | Low | Self-hosted MinIO, compression, lifecycle policies |
| Security breach | High | Multi-layer security, regular audits, encryption |

### Business Risks

| Risk | Impact | Mitigation |
|------|--------|------------|
| Low user adoption | High | User onboarding program, counsellor training |
| Counsellor resistance | Medium | Easy-to-use interface, training sessions |
| Compliance issues | High | Legal review, HIPAA/DISHA consultant |
| Budget overrun | Medium | Monthly cost monitoring, optimization alerts |

---

## Cost Projections

### Year 1 Breakdown

| Category | Month 1-3 (MVP) | Month 4-12 (Scale) | Annual Total |
|----------|-----------------|---------------------|--------------|
| Infrastructure | $250/mo | $450/mo | $4,300 |
| Development Team | $30,000 | $90,000 | $120,000 |
| Design | $3,000 | $6,000 | $9,000 |
| DevOps | $3,000 | $9,000 | $12,000 |
| Testing/QA | $2,000 | $6,000 | $8,000 |
| Legal/Compliance | $2,000 | $3,000 | $5,000 |
| Marketing | - | $5,000 | $5,000 |
| Contingency (15%) | $6,000 | $18,000 | $24,000 |
| **TOTAL** | **$46,250** | **$137,450** | **$187,300** |

**Per User Cost (1000 users)**: ~$187/user in Year 1

---

## Success Metrics

### Technical KPIs
- API uptime: >99.5%
- Response time p95: <500ms
- Error rate: <0.5%
- App crash rate: <0.1%

### Business KPIs
- User onboarding: 80+ patients/month
- Session completion: >70%
- Module engagement: >60%
- Daily active users: >40%
- Patient retention (3 months): >75%
- Counsellor satisfaction: >4.5/5

---

## Next Steps

### Immediate Actions (Week 1)

1. **Finalize Requirements**
   - Review this architecture with stakeholders
   - Confirm budget and timeline
   - Get legal/compliance review

2. **Team Assembly**
   - Hire/contract developers
   - Onboard team members
   - Setup communication channels

3. **Infrastructure Setup**
   - Purchase domain names
   - Setup VPS accounts
   - Create GitHub organization
   - Setup project management tools

4. **Design Phase**
   - Create wireframes
   - Design system creation
   - User flow documentation
   - Design approval

5. **Development Kickoff**
   - Sprint planning
   - Setup development environment
   - Create project structure
   - First sprint begins

---

## Conclusion

This architecture provides:

✅ **Scalability**: From 100 to 10,000+ users without major changes  
✅ **Security**: Healthcare-grade encryption and compliance  
✅ **Cost-Efficiency**: <$500/month infrastructure budget  
✅ **Performance**: Sub-second response times, real-time features  
✅ **Maintainability**: Clean architecture, well-documented  
✅ **Future-Proof**: Easy migration to microservices when needed  

**Estimated Timeline**: 3 months to MVP, 12 months to full platform  
**Total Year 1 Investment**: ~$187,000  
**Break-even Point**: ~250 patients at $750/program  

---

**Document Version**: 1.0  
**Last Updated**: December 4, 2025  
**Prepared By**: Senior Software Architect (20+ years experience)  
**For**: Revoral - TCC App Project

---

