# TCC App - Visual Architecture Summary

## Quick Reference Guide

This document provides visual representations of the TCC app architecture for quick reference and stakeholder presentations.

---

## 1. High-Level System Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        A1[Admin App<br/>Flutter]
        A2[Counsellor App<br/>Flutter]
        A3[Patient App<br/>Flutter]
    end
    
    subgraph "API Gateway"
        B[Nginx<br/>Load Balancer<br/>SSL/TLS]
    end
    
    subgraph "Application Layer"
        C1[Node.js API<br/>Express/Fastify]
        C2[Socket.io<br/>Real-time]
        C3[BullMQ<br/>Background Jobs]
    end
    
    subgraph "AI/ML Layer"
        D1[FastAPI<br/>AI Service]
        D2[Ollama<br/>Llama 3.1]
        D3[Qdrant<br/>Vector DB]
    end
    
    subgraph "Data Layer"
        E1[(PostgreSQL<br/>Primary DB)]
        E2[(Redis<br/>Cache/Queue)]
        E3[MinIO<br/>Object Storage]
    end
    
    A1 --> B
    A2 --> B
    A3 --> B
    B --> C1
    B --> C2
    C1 --> C3
    C1 --> D1
    C1 --> E1
    C1 --> E2
    C1 --> E3
    D1 --> D2
    D1 --> D3
    C2 --> E2
    
    style A1 fill:#e3f2fd
    style A2 fill:#e3f2fd
    style A3 fill:#e3f2fd
    style B fill:#fff3e0
    style C1 fill:#e8f5e9
    style C2 fill:#e8f5e9
    style C3 fill:#e8f5e9
    style D1 fill:#f3e5f5
    style D2 fill:#f3e5f5
    style D3 fill:#f3e5f5
    style E1 fill:#fce4ec
    style E2 fill:#fce4ec
    style E3 fill:#fce4ec
```

---

## 2. Data Flow Architecture

```mermaid
flowchart LR
    subgraph "Input"
        U[Users]
    end
    
    subgraph "Processing"
        API[API Server]
        AI[AI Service]
        Q[Queue]
    end
    
    subgraph "Storage"
        DB[(Database)]
        Cache[(Cache)]
        Files[File Storage]
    end
    
    subgraph "Output"
        N[Notifications]
        A[Analytics]
        R[Reports]
    end
    
    U -->|Requests| API
    API -->|Read/Write| DB
    API -->|Cache| Cache
    API -->|Store| Files
    API -->|Analyze| AI
    AI -->|Context| Cache
    API -->|Jobs| Q
    Q -->|Process| N
    Q -->|Generate| A
    Q -->|Create| R
    DB -->|Data| A
    
    style U fill:#81c784
    style API fill:#64b5f6
    style AI fill:#ba68c8
    style Q fill:#ffb74d
    style DB fill:#e57373
    style Cache fill:#f06292
    style Files fill:#ff8a65
    style N fill:#4dd0e1
    style A fill:#aed581
    style R fill:#dce775
```

---

## 3. User Journey Map

```mermaid
journey
    title Patient Journey - First Week
    section Day 1
      Sign up: 5: Patient
      Complete profile: 4: Patient
      Meet counsellor: 5: Patient, Counsellor
      Book first session: 5: Patient
    section Day 2-3
      Log tobacco use: 4: Patient
      Receive reminder: 5: System
      Attend session: 5: Patient, Counsellor
      Receive prescription: 5: Counsellor
    section Day 4-5
      View prescription: 5: Patient
      Experience craving: 2: Patient
      Use AI assistant: 4: Patient, AI
      Log craving: 4: Patient
    section Day 6-7
      Complete module: 5: Patient
      Track progress: 5: Patient
      Earn first badge: 5: System
      Feel motivated: 5: Patient
```

---

## 4. Technology Stack Overview

```mermaid
graph TD
    subgraph "Mobile Apps"
        M1[Flutter 3.x]
        M2[Riverpod]
        M3[Hive DB]
    end
    
    subgraph "Backend"
        B1[Node.js 20+]
        B2[TypeScript]
        B3[Express.js]
        B4[Socket.io]
    end
    
    subgraph "Database"
        D1[PostgreSQL 15]
        D2[Redis 7]
        D3[MinIO]
    end
    
    subgraph "AI/ML"
        A1[Python 3.11]
        A2[FastAPI]
        A3[Ollama]
        A4[Llama 3.1]
        A5[scikit-learn]
    end
    
    subgraph "DevOps"
        O1[Docker]
        O2[Nginx]
        O3[Prometheus]
        O4[Grafana]
    end
    
    M1 --> B3
    B1 --> B2
    B2 --> B3
    B3 --> B4
    B3 --> D1
    B3 --> D2
    B3 --> D3
    A1 --> A2
    A2 --> A3
    A3 --> A4
    A2 --> A5
    O1 --> B3
    O1 --> A2
    O2 --> O1
    O3 --> O4
    
    style M1 fill:#42a5f5
    style B1 fill:#66bb6a
    style D1 fill:#ef5350
    style A1 fill:#ab47bc
    style O1 fill:#ff7043
```

---

## 5. Security Layers

```mermaid
graph TB
    subgraph "Layer 1: Network"
        L1[SSL/TLS 1.3]
        L2[DDoS Protection]
        L3[Firewall]
    end
    
    subgraph "Layer 2: Application"
        L4[JWT Authentication]
        L5[RBAC Authorization]
        L6[Rate Limiting]
        L7[Input Validation]
    end
    
    subgraph "Layer 3: Data"
        L8[AES-256 Encryption]
        L9[Hashed Passwords]
        L10[Encrypted Storage]
    end
    
    subgraph "Layer 4: Client"
        L11[Certificate Pinning]
        L12[Screenshot Prevention]
        L13[Biometric Auth]
    end
    
    subgraph "Layer 5: Monitoring"
        L14[Audit Logs]
        L15[Intrusion Detection]
        L16[Security Alerts]
    end
    
    L1 --> L4
    L2 --> L4
    L3 --> L4
    L4 --> L8
    L5 --> L8
    L6 --> L8
    L7 --> L8
    L8 --> L11
    L9 --> L11
    L10 --> L11
    L11 --> L14
    L12 --> L14
    L13 --> L14
    
    style L1 fill:#e3f2fd
    style L4 fill:#e8f5e9
    style L8 fill:#fff3e0
    style L11 fill:#fce4ec
    style L14 fill:#f3e5f5
```

---

## 6. Deployment Architecture

```mermaid
graph TB
    subgraph "Users"
        U1[iOS Devices]
        U2[Android Devices]
    end
    
    subgraph "CDN/Edge"
        CDN[Cloudflare<br/>DNS + DDoS]
    end
    
    subgraph "Load Balancer"
        LB[Nginx<br/>SSL Termination]
    end
    
    subgraph "Application Servers"
        APP1[API Server 1]
        APP2[API Server 2]
        WS[Socket.io Server]
    end
    
    subgraph "Data Services"
        DB[(PostgreSQL<br/>Primary)]
        DBR[(PostgreSQL<br/>Replica)]
        REDIS[(Redis<br/>Cluster)]
    end
    
    subgraph "Storage"
        S3[MinIO<br/>Object Storage]
    end
    
    subgraph "AI Services"
        AI[AI Service]
        OLLAMA[Ollama GPU]
    end
    
    subgraph "Monitoring"
        PROM[Prometheus]
        GRAF[Grafana]
    end
    
    U1 --> CDN
    U2 --> CDN
    CDN --> LB
    LB --> APP1
    LB --> APP2
    LB --> WS
    APP1 --> DB
    APP2 --> DB
    DB --> DBR
    APP1 --> REDIS
    APP2 --> REDIS
    WS --> REDIS
    APP1 --> S3
    APP2 --> S3
    APP1 --> AI
    APP2 --> AI
    AI --> OLLAMA
    APP1 --> PROM
    APP2 --> PROM
    PROM --> GRAF
    
    style U1 fill:#90caf9
    style U2 fill:#a5d6a7
    style CDN fill:#fff59d
    style LB fill:#ffcc80
    style APP1 fill:#ce93d8
    style APP2 fill:#ce93d8
    style DB fill:#ef9a9a
    style AI fill:#b39ddb
```

---

## 7. Cost Optimization Strategy

```mermaid
graph LR
    subgraph "MVP Phase <$500/mo"
        MVP1[Single VPS<br/>$200/mo]
        MVP2[GPU Instance<br/>$50/mo]
        MVP3[Backups<br/>$50/mo]
    end
    
    subgraph "Scale Phase <$500/mo"
        S1[API Servers<br/>$150/mo]
        S2[Database<br/>$120/mo]
        S3[AI Server<br/>$80/mo]
        S4[Redis<br/>$50/mo]
    end
    
    subgraph "Optimization"
        O1[Self-hosted AI<br/>Save $200/mo]
        O2[MinIO vs S3<br/>Save $100/mo]
        O3[VPS vs Cloud<br/>Save $1500/mo]
    end
    
    MVP1 --> S1
    MVP2 --> S3
    MVP1 --> S2
    MVP1 --> S4
    
    O1 -.Saves.-> S3
    O2 -.Saves.-> MVP1
    O3 -.Saves.-> S1
    
    style MVP1 fill:#a5d6a7
    style S1 fill:#90caf9
    style O1 fill:#fff59d
```

---

## 8. Development Workflow

```mermaid
graph LR
    subgraph "Development"
        D1[Local Dev<br/>Docker Compose]
        D2[Feature Branch<br/>Git]
        D3[Unit Tests<br/>Jest/Flutter Test]
    end
    
    subgraph "Integration"
        I1[Pull Request<br/>GitHub]
        I2[Code Review<br/>Team]
        I3[CI Pipeline<br/>GitHub Actions]
    end
    
    subgraph "Testing"
        T1[Integration Tests<br/>Automated]
        T2[E2E Tests<br/>Cypress]
        T3[Security Scan<br/>Snyk]
    end
    
    subgraph "Deployment"
        P1[Staging<br/>Auto Deploy]
        P2[Manual QA<br/>Team]
        P3[Production<br/>Blue-Green]
    end
    
    D1 --> D2 --> D3 --> I1
    I1 --> I2 --> I3
    I3 --> T1 --> T2 --> T3
    T3 --> P1 --> P2 --> P3
    
    style D1 fill:#e1f5fe
    style I1 fill:#f3e5f5
    style T1 fill:#fff9c4
    style P1 fill:#c8e6c9
    style P3 fill:#4caf50
```

---

## 9. AI/ML Pipeline

```mermaid
graph TB
    subgraph "Data Collection"
        DC1[Patient Logs]
        DC2[Craving Data]
        DC3[Trigger Events]
        DC4[Chat History]
    end
    
    subgraph "Feature Engineering"
        FE1[Time Features]
        FE2[Behavioral Features]
        FE3[Context Features]
    end
    
    subgraph "Model Training"
        MT1[Random Forest<br/>Craving Prediction]
        MT2[K-Means<br/>Trigger Clustering]
        MT3[Llama 3.1<br/>Chat Responses]
    end
    
    subgraph "Inference"
        INF1[Real-time Prediction]
        INF2[Pattern Analysis]
        INF3[Recommendations]
    end
    
    subgraph "Feedback Loop"
        FB1[User Actions]
        FB2[Model Retraining]
        FB3[A/B Testing]
    end
    
    DC1 --> FE1
    DC2 --> FE2
    DC3 --> FE3
    DC4 --> FE3
    
    FE1 --> MT1
    FE2 --> MT2
    FE3 --> MT3
    
    MT1 --> INF1
    MT2 --> INF2
    MT3 --> INF3
    
    INF1 --> FB1
    INF2 --> FB1
    INF3 --> FB1
    
    FB1 --> FB2
    FB2 --> FB3
    FB3 --> MT1
    
    style DC1 fill:#b3e5fc
    style FE1 fill:#c5cae9
    style MT1 fill:#f8bbd0
    style INF1 fill:#c8e6c9
    style FB1 fill:#fff9c4
```

---

## 10. Scalability Path

```mermaid
graph LR
    subgraph "Stage 1: 0-1K Users"
        S1[Single Server<br/>All-in-one]
    end
    
    subgraph "Stage 2: 1K-5K Users"
        S2A[API Servers x2]
        S2B[Database<br/>Separate]
        S2C[Redis Cluster]
    end
    
    subgraph "Stage 3: 5K-10K Users"
        S3A[Load Balancer]
        S3B[API Servers x3+]
        S3C[Read Replicas]
        S3D[CDN]
    end
    
    subgraph "Stage 4: 10K+ Users"
        S4A[Microservices]
        S4B[Kubernetes]
        S4C[Multi-region]
        S4D[Auto-scaling]
    end
    
    S1 --> S2A
    S1 --> S2B
    S2A --> S3A
    S2B --> S3C
    S2C --> S3A
    S3A --> S4A
    S3B --> S4B
    S3C --> S4C
    S3D --> S4D
    
    style S1 fill:#aed581
    style S2A fill:#fff59d
    style S3A fill:#ffcc80
    style S4A fill:#ef9a9a
```

---

## 11. Monitoring Dashboard Layout

```mermaid
graph TB
    subgraph "Grafana Dashboard"
        subgraph "Row 1: Overview"
            G1[Total Users]
            G2[Active Sessions]
            G3[API Response Time]
            G4[Error Rate]
        end
        
        subgraph "Row 2: Business Metrics"
            G5[Daily Signups]
            G6[Session Completion]
            G7[Module Engagement]
            G8[SOS Alerts]
        end
        
        subgraph "Row 3: Infrastructure"
            G9[CPU Usage]
            G10[Memory Usage]
            G11[Database Connections]
            G12[Queue Length]
        end
        
        subgraph "Row 4: AI/ML"
            G13[AI Response Time]
            G14[Model Accuracy]
            G15[Prediction Confidence]
            G16[Chat Volume]
        end
    end
    
    style G1 fill:#4caf50
    style G2 fill:#4caf50
    style G3 fill:#2196f3
    style G4 fill:#f44336
    style G5 fill:#ff9800
    style G8 fill:#e91e63
    style G11 fill:#9c27b0
    style G13 fill:#00bcd4
```

---

## 12. Timeline Visualization

```mermaid
timeline
    title TCC App Development Timeline
    section Month 1
        Week 1 : Setup & Foundation
               : Team Assembly
               : Database Design
        Week 2 : Core Backend APIs
               : Auth System
               : User Management
        Week 3 : Features & AI
               : Prescriptions
               : AI Chatbot
        Week 4 : Real-time & Tracking
               : Notifications
               : Logging APIs
    section Month 2
        Week 5 : Patient Tracking
               : Craving Logs
               : AI Integration
        Week 6 : Chat Features
               : Real-time Chat
               : Analytics Dashboard
        Week 7 : Patient Features
               : SOS System
               : Gamification
        Week 8 : Integration
               : Bug Fixes
               : Security Testing
    section Month 3
        Week 9 : Completion
               : Patient App Complete
               : Module Viewing
        Week 10 : Testing
                : E2E Testing
                : Performance Optimization
        Week 11 : Deployment Prep
                : Security Audit
                : App Store Submission
        Week 12 : Launch
                : Production Deploy
                : Soft Launch
```

---

## Key Metrics Summary

### Technical Metrics
- **Response Time**: <500ms (p95)
- **Uptime**: >99.5%
- **Error Rate**: <0.5%
- **Database Connections**: <100
- **Cache Hit Rate**: >80%

### Business Metrics
- **Daily Active Users**: >40%
- **Session Completion**: >70%
- **Module Engagement**: >60%
- **Patient Retention (3mo)**: >75%
- **Counsellor Satisfaction**: >4.5/5

### Cost Metrics
- **Infrastructure**: <$500/month
- **Per-User Cost**: ~$0.50/month
- **Development**: $120K (Year 1)
- **Total Year 1**: ~$187K

---

## Technology Decisions Summary

| Decision | Choice | Alternative | Reason |
|----------|--------|-------------|---------|
| Mobile | Flutter | React Native | Better performance, growing ecosystem |
| Backend | Node.js | Python/Go | Real-time capabilities, ecosystem |
| Database | PostgreSQL | MongoDB | ACID compliance for healthcare |
| AI | Self-hosted Llama | OpenAI | Cost & privacy |
| Cache | Redis | Memcached | Pub/sub for real-time |
| Storage | MinIO | AWS S3 | Cost savings |
| Deployment | VPS | Kubernetes | Budget constraints |

---

**Document Purpose**: Visual reference for architecture, workflows, and technical decisions  
**Intended Audience**: Developers, stakeholders, investors  
**Last Updated**: December 4, 2025  

---
