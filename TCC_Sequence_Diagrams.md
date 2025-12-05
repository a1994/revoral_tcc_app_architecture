# TCC App - Sequence Diagrams

## 1. User Authentication Flow

```mermaid
sequenceDiagram
    participant Client as Flutter App
    participant Gateway as API Gateway (Nginx)
    participant Auth as Auth Service
    participant DB as PostgreSQL
    participant Redis as Redis Cache
    
    Client->>Gateway: POST /v1/auth/login<br/>{email, password}
    Gateway->>Auth: Forward request
    Auth->>DB: SELECT user WHERE email=?
    DB-->>Auth: User data
    
    alt Password Valid
        Auth->>Auth: bcrypt.compare(password)
        Auth->>Auth: Generate JWT + Refresh Token
        Auth->>Redis: Store refresh token<br/>TTL: 7 days
        Redis-->>Auth: OK
        Auth->>DB: UPDATE last_login
        Auth-->>Gateway: 200 OK<br/>{accessToken, refreshToken, user}
        Gateway-->>Client: Success response
        Client->>Client: Store tokens in<br/>flutter_secure_storage
    else Password Invalid
        Auth-->>Gateway: 401 Unauthorized
        Gateway-->>Client: Invalid credentials
    end
    
    Note over Client,Redis: MFA Flow (if enabled)
    
    Client->>Gateway: POST /v1/auth/mfa/verify<br/>{token, mfaCode}
    Gateway->>Auth: Verify MFA code
    Auth->>Auth: TOTP validation
    alt MFA Valid
        Auth-->>Client: Full access granted
    else MFA Invalid
        Auth-->>Client: 401 MFA failed
    end
```

---

## 2. Session Booking Flow

```mermaid
sequenceDiagram
    participant Patient as Patient App
    participant API as API Server
    participant DB as PostgreSQL
    participant Counsellor as Counsellor App
    participant Socket as Socket.io Server
    participant Queue as BullMQ (Redis)
    
    Patient->>API: GET /v1/patient/counsellor
    API->>DB: Fetch assigned counsellor
    DB-->>API: Counsellor profile
    API-->>Patient: Counsellor details
    
    Patient->>API: GET /v1/counsellor/{id}/available-slots
    API->>DB: SELECT sessions<br/>WHERE counsellor_id AND status='available'
    DB-->>API: Available slots
    API-->>Patient: Display calendar
    
    Patient->>API: POST /v1/patient/sessions/book<br/>{counsellorId, slotTime}
    API->>DB: BEGIN TRANSACTION
    API->>DB: Check slot still available
    
    alt Slot Available
        API->>DB: INSERT into counselling_sessions
        API->>DB: UPDATE slot status
        API->>DB: COMMIT
        DB-->>API: Session created
        
        API->>Queue: Add job: send_notifications
        Queue->>Queue: Schedule reminders<br/>24h before, 60min before
        
        API->>Socket: Emit to counsellor<br/>event: 'session:booked'
        Socket-->>Counsellor: New session notification
        
        API->>DB: INSERT notification
        API-->>Patient: 201 Created<br/>{sessionDetails}
    else Slot Taken
        API->>DB: ROLLBACK
        API-->>Patient: 409 Conflict<br/>Slot already booked
    end
```

---

## 3. Prescription Creation & Viewing Flow

```mermaid
sequenceDiagram
    participant Counsellor as Counsellor App
    participant API as API Server
    participant MinIO as MinIO Storage
    participant DB as PostgreSQL
    participant Socket as Socket.io
    participant Patient as Patient App
    participant Encrypt as Encryption Service
    
    Note over Counsellor: After session completes
    
    Counsellor->>API: POST /v1/counsellor/prescriptions<br/>{patientId, sessionId, file}
    API->>API: Validate JWT & permissions
    API->>Encrypt: Encrypt prescription content
    Encrypt-->>API: Encrypted data
    
    API->>MinIO: PUT /prescriptions/{uuid}.pdf
    MinIO-->>API: File URL
    
    API->>DB: INSERT prescription<br/>status='published'
    DB-->>API: Prescription ID
    
    API->>Socket: Emit to patient<br/>event: 'prescription:new'
    Socket-->>Patient: Push notification
    
    API->>DB: INSERT notification
    API-->>Counsellor: 201 Created
    
    Note over Patient: Patient opens app
    
    Patient->>API: GET /v1/patient/prescriptions
    API->>DB: SELECT prescriptions<br/>WHERE patient_id
    DB-->>API: Prescription list
    API-->>Patient: Display prescriptions
    
    Patient->>API: GET /v1/patient/prescriptions/{id}
    API->>DB: UPDATE viewed_at, view_count
    API->>MinIO: GET /prescriptions/{uuid}.pdf
    MinIO-->>API: Encrypted file
    API->>Encrypt: Decrypt content
    Encrypt-->>API: Decrypted PDF
    API-->>Patient: Display prescription
    
    Note over Counsellor: Counsellor cannot edit<br/>after patient views
    
    alt Admin needs to edit
        Admin->>API: PUT /v1/admin/prescriptions/{id}
        API->>DB: INSERT prescription_edit_history
        API->>DB: UPDATE prescription<br/>version++
        API->>MinIO: Upload new version
        API->>Socket: Notify patient of update
        API-->>Admin: Success
    end
```

---

## 4. Real-time Chat Flow (AI Urge Assistant)

```mermaid
sequenceDiagram
    participant Patient as Patient App
    participant Socket as Socket.io Server
    participant API as API Server
    participant DB as PostgreSQL
    participant AI as AI Service (FastAPI)
    participant Ollama as Ollama (Llama 3.1)
    participant Qdrant as Qdrant Vector DB
    
    Patient->>Socket: Connect WebSocket<br/>auth: JWT token
    Socket->>Socket: Authenticate user
    Socket-->>Patient: Connected
    
    Patient->>Socket: emit('chat:start')
    Socket->>DB: INSERT ai_chat_session
    DB-->>Socket: Session ID
    Socket-->>Patient: emit('chat:session', {sessionId})
    
    Patient->>Socket: emit('chat:message', {<br/>  sessionId, message: "I'm craving"<br/>})
    
    Socket->>DB: INSERT ai_chat_message<br/>role='user'
    Socket->>AI: POST /chat<br/>{patientId, message, context}
    
    AI->>Qdrant: Search patient context<br/>recent cravings, triggers
    Qdrant-->>AI: Context vectors
    
    AI->>AI: Build system prompt<br/>with patient context
    AI->>Ollama: Generate response<br/>model: llama3.1:8b
    Ollama-->>AI: Streaming response
    
    loop Stream chunks
        AI-->>Socket: Response chunk
        Socket-->>Patient: emit('chat:stream', {chunk})
    end
    
    AI->>AI: Analyze sentiment & risk
    AI-->>Socket: Complete response<br/>{text, sentiment, risk}
    
    Socket->>DB: INSERT ai_chat_message<br/>role='assistant'
    
    alt Risk Level: HIGH
        Socket->>API: Trigger risk alert
        API->>DB: INSERT notification<br/>for counsellor
        API->>Socket: emit to counsellor<br/>event: 'patient:high_risk'
    end
    
    Socket-->>Patient: emit('chat:complete')
    
    Note over Patient: Patient feels better
    Patient->>Socket: emit('chat:end', {outcome: 'urge_passed'})
    Socket->>DB: UPDATE ai_chat_session<br/>outcome, ended_at
```

---

## 5. Craving Prediction & Alert Flow

```mermaid
sequenceDiagram
    participant Cron as Scheduled Job
    participant API as API Server
    participant DB as PostgreSQL
    participant AI as AI Service
    participant ML as ML Model (sklearn)
    participant Socket as Socket.io
    participant Patient as Patient App
    
    Note over Cron: Runs every hour
    
    Cron->>API: Trigger craving prediction job
    API->>DB: SELECT all active patients
    DB-->>API: Patient list
    
    loop For each patient
        API->>DB: Fetch patient data<br/>logs, cravings, triggers
        DB-->>API: Historical data
        
        API->>AI: POST /predict/cravings<br/>{patientId, currentHour}
        AI->>ML: Load trained model
        AI->>AI: Prepare features:<br/>hour, day, time_since_last,<br/>avg_use, stress, triggers
        AI->>ML: predict_proba(features)
        ML-->>AI: Probability score
        
        alt Probability > 0.7 (High Risk)
            AI-->>API: {risk: 'high', prob: 0.85}
            API->>DB: INSERT notification<br/>type='craving_alert'
            API->>Socket: Emit to patient<br/>event: 'craving:prediction'
            Socket-->>Patient: Push notification:<br/>"You may experience cravings<br/>in the next hour"
            Patient-->>Patient: Show coping tools
        else Probability > 0.4 (Medium)
            AI-->>API: {risk: 'medium', prob: 0.55}
            API->>DB: Log prediction (no alert)
        else Low Risk
            AI-->>API: {risk: 'low', prob: 0.2}
        end
    end
    
    API-->>Cron: Job complete
```

---

## 6. SOS Alert Flow

```mermaid
sequenceDiagram
    participant Patient as Patient App
    participant API as API Server
    participant DB as PostgreSQL
    participant Socket as Socket.io
    participant Counsellor as Counsellor App
    participant Admin as Admin Dashboard
    participant Queue as BullMQ
    
    Note over Patient: Patient in crisis
    
    Patient->>API: POST /v1/patient/sos<br/>{reason, severity, location}
    API->>API: Validate JWT
    
    API->>DB: INSERT sos_alert<br/>status='open'
    DB-->>API: Alert ID
    
    API->>DB: Get assigned counsellor
    DB-->>API: Counsellor ID
    
    par Notify Counsellor
        API->>Socket: Emit to counsellor<br/>event: 'sos:alert'
        Socket-->>Counsellor: HIGH PRIORITY alert<br/>with patient details
        API->>DB: INSERT notification<br/>for counsellor
    and Notify Admin
        API->>Socket: Emit to all admins<br/>event: 'sos:alert'
        Socket-->>Admin: Dashboard alert
        API->>DB: INSERT notification<br/>for admins
    and Schedule Follow-up
        API->>Queue: Add delayed job<br/>check_sos_acknowledgment<br/>delay: 10 minutes
    end
    
    API-->>Patient: 200 OK<br/>"Help is on the way"
    Patient-->>Patient: Show 5-min<br/>interruption protocol
    
    Note over Counsellor: Counsellor responds
    
    Counsellor->>API: PUT /v1/sos/{id}/acknowledge
    API->>DB: UPDATE sos_alert<br/>status='acknowledged',<br/>acknowledged_by, acknowledged_at
    API->>Socket: Emit to patient<br/>event: 'sos:acknowledged'
    Socket-->>Patient: "Your counsellor has been<br/>notified and will contact you"
    
    alt No Acknowledgment in 10min
        Queue->>API: Execute delayed job
        API->>DB: Check alert status
        alt Still 'open'
            API->>Socket: Escalate to admin<br/>event: 'sos:escalated'
            Socket-->>Admin: CRITICAL: Unacknowledged SOS
            API->>DB: UPDATE severity='critical'
        end
    end
    
    Note over Counsellor: After contact
    
    Counsellor->>API: PUT /v1/sos/{id}/resolve<br/>{followupNotes}
    API->>DB: UPDATE sos_alert<br/>status='resolved', resolved_at
    API->>Socket: Emit to patient<br/>event: 'sos:resolved'
    API-->>Counsellor: Success
```

---

## 7. Module Progress Tracking Flow

```mermaid
sequenceDiagram
    participant Patient as Patient App
    participant API as API Server
    participant DB as PostgreSQL
    participant MinIO as MinIO Storage
    participant Socket as Socket.io
    participant Queue as BullMQ
    participant Analytics as Analytics Service
    
    Patient->>API: GET /v1/patient/modules
    API->>DB: SELECT modules<br/>WHERE is_active=true<br/>ORDER BY week_number
    DB-->>API: Module list
    
    API->>DB: LEFT JOIN patient_module_progress
    DB-->>API: Progress data
    API-->>Patient: Modules with progress %
    
    Patient->>API: GET /v1/patient/modules/{id}
    API->>DB: SELECT module details
    DB-->>API: Module data
    
    API->>MinIO: Generate signed URL<br/>for video/document
    MinIO-->>API: Temporary URL (15min)
    
    API->>DB: UPSERT patient_module_progress<br/>status='in_progress',<br/>started_at
    API-->>Patient: Module content + URL
    
    Note over Patient: Watching video
    
    loop Every 30 seconds
        Patient->>API: POST /v1/patient/modules/{id}/progress<br/>{timeSpent}
        API->>DB: UPDATE time_spent_seconds
    end
    
    Note over Patient: Completes module
    
    Patient->>API: POST /v1/patient/modules/{id}/complete
    API->>DB: UPDATE patient_module_progress<br/>status='completed',<br/>completed_at
    
    API->>Analytics: Track completion event
    Analytics->>DB: INSERT into analytics_events
    
    API->>Queue: Add job: check_badges
    Queue->>API: Execute badge check
    
    alt Earned new badge
        API->>DB: SELECT badges<br/>WHERE criteria matched
        API->>DB: INSERT patient_badges
        API->>Socket: Emit to patient<br/>event: 'badge:earned'
        Socket-->>Patient: 🎉 Achievement unlocked!
    end
    
    API->>Queue: Add job: update_streak
    Queue->>API: Update daily streak
    API->>DB: UPDATE patient_streaks<br/>current_streak++
    
    API-->>Patient: Module completed
    
    Note over Admin: Admin monitors
    Admin->>API: GET /v1/admin/analytics/engagement
    API->>DB: Aggregate module completion<br/>GROUP BY week, module
    DB-->>API: Completion stats
    API-->>Admin: Display dashboard
```

---

## 8. File Upload Security Flow

```mermaid
sequenceDiagram
    participant Client as Client App
    participant Gateway as Nginx
    participant API as API Server
    participant Validate as Validation Service
    participant Scan as Antivirus Scanner
    participant MinIO as MinIO Storage
    participant DB as PostgreSQL
    
    Client->>Gateway: POST /v1/upload<br/>Content-Type: multipart/form-data
    Gateway->>Gateway: Check rate limit<br/>(10 uploads/hour)
    Gateway->>Gateway: Check file size<br/>(max 50MB)
    
    Gateway->>API: Forward upload
    API->>API: Validate JWT
    API->>API: Check user permissions
    
    API->>Validate: Validate file type
    Validate->>Validate: Check MIME type
    Validate->>Validate: Check file extension
    Validate->>Validate: Read file magic bytes
    
    alt Invalid file type
        Validate-->>API: Rejected
        API-->>Client: 400 Bad Request<br/>"Invalid file type"
    else Valid
        Validate-->>API: Approved
    end
    
    API->>Scan: Scan for malware
    Scan->>Scan: ClamAV scan
    
    alt Malware detected
        Scan-->>API: INFECTED
        API->>DB: Log security incident
        API-->>Client: 400 Bad Request<br/>"Security threat detected"
    else Clean
        Scan-->>API: CLEAN
    end
    
    API->>API: Generate UUID filename
    API->>API: Calculate SHA-256 hash
    
    API->>MinIO: PUT /bucket/{uuid}<br/>with encryption
    MinIO->>MinIO: Server-side encryption
    MinIO-->>API: Object URL
    
    API->>DB: INSERT file_metadata<br/>{url, hash, user_id, type}
    DB-->>API: Record created
    
    API-->>Client: 201 Created<br/>{fileId, url}
```

---

## 9. Analytics Aggregation Flow (Nightly Job)

```mermaid
sequenceDiagram
    participant Cron as Cron Job (Daily 2 AM)
    participant API as API Server
    participant DB as PostgreSQL
    participant AI as AI Service
    participant Cache as Redis Cache
    
    Note over Cron: Runs at 2 AM daily
    
    Cron->>API: Trigger analytics aggregation
    
    par Patient Analytics
        API->>DB: Aggregate tobacco logs<br/>GROUP BY patient, date
        DB-->>API: Daily consumption data
        API->>DB: INSERT into analytics_tobacco_summary
    and Session Analytics
        API->>DB: Aggregate sessions<br/>attendance, reschedules
        DB-->>API: Session stats
        API->>DB: INSERT into analytics_session_summary
    and Module Analytics
        API->>DB: Aggregate module progress<br/>completion rates
        DB-->>API: Learning stats
        API->>DB: INSERT into analytics_module_summary
    and Craving Analytics
        API->>DB: Aggregate craving logs<br/>patterns, intensity
        DB-->>API: Craving patterns
        API->>DB: INSERT into analytics_craving_summary
    end
    
    Note over API: Generate AI insights
    
    loop For each patient
        API->>AI: POST /insights/weekly<br/>{patientId, weekData}
        AI->>AI: Analyze patterns
        AI->>AI: Calculate relapse risk
        AI->>AI: Generate recommendations
        AI-->>API: Insights report
        
        API->>DB: INSERT patient_insights<br/>{risk_score, recommendations}
        
        alt High risk detected
            API->>DB: INSERT notification<br/>for counsellor + admin
        end
    end
    
    Note over API: Generate counsellor reports
    
    API->>DB: Aggregate per counsellor<br/>patient adherence, outcomes
    DB-->>API: Counsellor performance
    API->>DB: INSERT counsellor_performance_report
    
    Note over API: Cache dashboard data
    
    API->>Cache: SET dashboard:admin<br/>TTL: 1 hour
    API->>Cache: SET dashboard:counsellor:{id}<br/>TTL: 1 hour
    
    API-->>Cron: Job complete
    
    Note over Admin: Admin opens dashboard
    
    Admin->>API: GET /v1/admin/dashboard
    API->>Cache: GET dashboard:admin
    
    alt Cache hit
        Cache-->>API: Cached data
        API-->>Admin: Fast response
    else Cache miss
        API->>DB: Query aggregated data
        DB-->>API: Fresh data
        API->>Cache: SET dashboard:admin
        API-->>Admin: Dashboard data
    end
```

---

## 10. Package Renewal Alert Flow

```mermaid
sequenceDiagram
    participant Cron as Daily Cron Job
    participant API as API Server
    participant DB as PostgreSQL
    participant Queue as BullMQ
    participant Email as Email Service
    participant Socket as Socket.io
    participant Patient as Patient App
    participant Admin as Admin Dashboard
    
    Note over Cron: Runs daily at 9 AM
    
    Cron->>API: Check package renewals
    API->>DB: SELECT patients<br/>WHERE package_end_date<br/>BETWEEN NOW() AND NOW() + 7 days
    DB-->>API: Patients list
    
    loop For each patient
        API->>API: Calculate days remaining
        
        alt 7 days before expiry
            API->>Queue: Add job: send_renewal_alert<br/>{patientId, daysLeft: 7}
            Queue->>Email: Send email reminder
            Email-->>Patient: Email: "Package expires in 7 days"
            Queue->>Socket: Emit notification
            Socket-->>Patient: App notification
            API->>DB: INSERT notification
        else 3 days before expiry
            API->>Queue: Send urgent reminder
            Queue->>Email: Send email (urgent)
            Queue->>Socket: High priority notification
            Socket-->>Patient: "Package expires soon!"
        else 1 day before expiry
            API->>Queue: Send critical reminder
            Queue->>Email: Send email (critical)
            Queue->>Socket: Critical notification
            Socket-->>Patient: "Package expires tomorrow!"
        else Expired
            API->>DB: UPDATE patient_profiles<br/>package_active=false
            API->>Queue: Notify all parties
            Queue->>Email: Send to patient + counsellor
            Queue->>Socket: Emit to admin dashboard
            Socket-->>Admin: Patient package expired
        end
        
        alt Admin view
            Admin->>API: GET /v1/admin/dashboard
            API->>DB: SELECT patients<br/>WHERE package_end_date < NOW() + 14
            DB-->>API: Renewal candidates
            API-->>Admin: Display renewal flags
        end
    end
    
    API-->>Cron: Job complete
```

---

## Sequence Diagram Legend

### Participants
- **Client/App**: Mobile applications (Flutter)
- **Gateway**: Nginx reverse proxy
- **API Server**: Node.js backend
- **DB**: PostgreSQL database
- **Redis**: Cache and queue
- **Socket.io**: Real-time WebSocket server
- **AI Service**: FastAPI Python service
- **MinIO**: Object storage
- **Queue**: BullMQ background jobs

### Common Patterns
- **Solid arrows (→)**: Synchronous requests
- **Dashed arrows (--→)**: Responses
- **alt/else**: Conditional logic
- **par**: Parallel execution
- **loop**: Iterative operations
- **Note**: Contextual information

---

