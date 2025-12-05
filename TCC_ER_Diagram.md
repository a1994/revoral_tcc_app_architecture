# TCC App - Entity Relationship Diagram

## Database ER Diagram (Mermaid)

```mermaid
erDiagram
    USERS ||--o{ ADMIN_PROFILES : has
    USERS ||--o{ COUNSELLOR_PROFILES : has
    USERS ||--o{ PATIENT_PROFILES : has
    USERS ||--o{ COUNSELLING_SESSIONS : "patient"
    USERS ||--o{ COUNSELLING_SESSIONS : "counsellor"
    USERS ||--o{ PRESCRIPTIONS : "patient"
    USERS ||--o{ PRESCRIPTIONS : "counsellor"
    USERS ||--o{ TOBACCO_LOGS : creates
    USERS ||--o{ CRAVING_LOGS : creates
    USERS ||--o{ TRIGGER_LOGS : creates
    USERS ||--o{ AI_CHAT_SESSIONS : has
    USERS ||--o{ SOS_ALERTS : "patient"
    USERS ||--o{ SOS_ALERTS : "counsellor"
    USERS ||--o{ NOTIFICATIONS : receives
    USERS ||--o{ PATIENT_STREAKS : has
    USERS ||--o{ PATIENT_BADGES : earns
    USERS ||--o{ AUDIT_LOGS : creates
    
    COUNSELLING_SESSIONS ||--o{ PRESCRIPTIONS : generates
    
    EDUCATIONAL_MODULES ||--o{ PATIENT_MODULE_PROGRESS : tracks
    USERS ||--o{ PATIENT_MODULE_PROGRESS : completes
    
    PRESCRIPTIONS ||--o{ PRESCRIPTION_EDIT_HISTORY : has
    
    AI_CHAT_SESSIONS ||--o{ AI_CHAT_MESSAGES : contains
    
    BADGES ||--o{ PATIENT_BADGES : awarded
    
    USERS {
        uuid id PK
        string email UK
        string password_hash
        string role
        string status
        timestamp created_at
        timestamp updated_at
        timestamp last_login
        boolean mfa_enabled
        string mfa_secret
    }
    
    ADMIN_PROFILES {
        uuid id PK
        uuid user_id FK
        string full_name
        string phone
        timestamp created_at
    }
    
    COUNSELLOR_PROFILES {
        uuid id PK
        uuid user_id FK
        string full_name
        string photo_url
        array qualifications
        string specialization
        int years_experience
        array languages_spoken
        text bio
        decimal rating
        int total_patients
        timestamp created_at
    }
    
    PATIENT_PROFILES {
        uuid id PK
        uuid user_id FK
        uuid counsellor_id FK
        string full_name
        date date_of_birth
        string phone
        string emergency_contact
        string tobacco_type
        int usage_years
        int daily_consumption
        date package_start_date
        date package_end_date
        boolean onboarding_completed
        timestamp created_at
    }
    
    COUNSELLING_SESSIONS {
        uuid id PK
        uuid patient_id FK
        uuid counsellor_id FK
        timestamp scheduled_at
        int duration_minutes
        string status
        text meeting_link
        text notes
        boolean attended
        timestamp attended_at
        int reschedule_count
        text reschedule_reason
        timestamp created_at
        timestamp updated_at
    }
    
    PRESCRIPTIONS {
        uuid id PK
        uuid patient_id FK
        uuid counsellor_id FK
        uuid session_id FK
        text file_url
        string file_hash
        text content_encrypted
        int version
        string status
        timestamp viewed_at
        int view_count
        timestamp created_at
        timestamp updated_at
    }
    
    PRESCRIPTION_EDIT_HISTORY {
        uuid id PK
        uuid prescription_id FK
        uuid edited_by FK
        int previous_version
        jsonb changes
        text reason
        timestamp edited_at
    }
    
    EDUCATIONAL_MODULES {
        uuid id PK
        string title
        text description
        int week_number
        string content_type
        text content_url
        int duration_minutes
        int order_index
        boolean is_active
        timestamp created_at
    }
    
    PATIENT_MODULE_PROGRESS {
        uuid id PK
        uuid patient_id FK
        uuid module_id FK
        string status
        timestamp started_at
        timestamp completed_at
        int time_spent_seconds
        decimal quiz_score
        boolean assignment_submitted
        timestamp created_at
    }
    
    TOBACCO_LOGS {
        uuid id PK
        uuid patient_id FK
        string log_type
        int quantity
        timestamp timestamp
        decimal location_lat
        decimal location_lng
        string mood
        decimal cost_per_unit
        text notes
        timestamp created_at
    }
    
    CRAVING_LOGS {
        uuid id PK
        uuid patient_id FK
        int intensity
        timestamp timestamp
        string mood
        string trigger_type
        string location
        string activity
        text coping_strategy_used
        boolean urge_passed
        int duration_minutes
        timestamp created_at
    }
    
    TRIGGER_LOGS {
        uuid id PK
        uuid patient_id FK
        string trigger_category
        string emotion
        int intensity
        text coping_strategy
        int success_rating
        timestamp timestamp
        timestamp created_at
    }
    
    AI_CHAT_SESSIONS {
        uuid id PK
        uuid patient_id FK
        timestamp started_at
        timestamp ended_at
        int total_messages
        string outcome
        timestamp created_at
    }
    
    AI_CHAT_MESSAGES {
        uuid id PK
        uuid session_id FK
        string role
        text content_encrypted
        string sentiment
        array risk_keywords
        timestamp timestamp
    }
    
    SOS_ALERTS {
        uuid id PK
        uuid patient_id FK
        uuid counsellor_id FK
        string severity
        text reason
        decimal location_lat
        decimal location_lng
        string status
        uuid acknowledged_by FK
        timestamp acknowledged_at
        timestamp resolved_at
        text followup_notes
        timestamp created_at
    }
    
    NOTIFICATIONS {
        uuid id PK
        uuid user_id FK
        string type
        string title
        text message
        jsonb data
        boolean read
        timestamp read_at
        timestamp sent_at
        timestamp created_at
    }
    
    PATIENT_STREAKS {
        uuid id PK
        uuid patient_id FK
        string streak_type
        int current_streak
        int longest_streak
        date last_activity_date
        timestamp created_at
        timestamp updated_at
    }
    
    BADGES {
        uuid id PK
        string name
        text description
        text icon_url
        jsonb criteria
        timestamp created_at
    }
    
    PATIENT_BADGES {
        uuid id PK
        uuid patient_id FK
        uuid badge_id FK
        timestamp earned_at
    }
    
    AUDIT_LOGS {
        uuid id PK
        uuid user_id FK
        string action
        string resource_type
        uuid resource_id
        inet ip_address
        text user_agent
        jsonb changes
        timestamp timestamp
    }
```

## Database Relationships Summary

### Core Relationships

1. **Users → Profiles (1:1)**
   - One user has exactly one profile based on role
   - Polymorphic relationship: admin_profiles, counsellor_profiles, patient_profiles

2. **Users ↔ Sessions (M:M via counselling_sessions)**
   - Patients book sessions
   - Counsellors conduct sessions
   - Self-referencing through patient_id and counsellor_id

3. **Sessions → Prescriptions (1:M)**
   - One session can generate multiple prescriptions
   - Prescriptions track version history

4. **Patients → Tracking Data (1:M)**
   - tobacco_logs: Daily consumption tracking
   - craving_logs: Craving intensity and patterns
   - trigger_logs: Trigger identification

5. **Patients → AI Interactions (1:M)**
   - ai_chat_sessions: Chat conversation sessions
   - ai_chat_messages: Individual messages within sessions

6. **Patients → Learning (M:M via patient_module_progress)**
   - educational_modules: Course content
   - patient_module_progress: Completion tracking

7. **Patients → Gamification (1:M)**
   - patient_streaks: Daily/weekly streak tracking
   - patient_badges: Achievement badges earned

### Security & Audit

8. **All Actions → Audit Logs (1:M)**
   - Every critical action logged
   - Full change tracking with IP and user agent

9. **Users → Notifications (1:M)**
   - Real-time and scheduled notifications
   - Read/unread status tracking

### Emergency Features

10. **Patients → SOS Alerts (1:M)**
    - Crisis intervention tracking
    - Counsellor acknowledgment workflow

---

## Key Indexes for Performance

```sql
-- User lookups
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);
CREATE INDEX idx_users_status ON users(status);

-- Session queries
CREATE INDEX idx_session_patient ON counselling_sessions(patient_id);
CREATE INDEX idx_session_counsellor ON counselling_sessions(counsellor_id);
CREATE INDEX idx_session_scheduled ON counselling_sessions(scheduled_at);
CREATE INDEX idx_session_status ON counselling_sessions(status);
CREATE INDEX idx_session_composite ON counselling_sessions(counsellor_id, scheduled_at, status);

-- Prescription tracking
CREATE INDEX idx_prescription_patient ON prescriptions(patient_id);
CREATE INDEX idx_prescription_session ON prescriptions(session_id);
CREATE INDEX idx_prescription_status ON prescriptions(status);
CREATE INDEX idx_prescription_viewed ON prescriptions(patient_id, viewed_at);

-- Logs and analytics
CREATE INDEX idx_tobacco_patient_time ON tobacco_logs(patient_id, timestamp DESC);
CREATE INDEX idx_craving_patient_time ON craving_logs(patient_id, timestamp DESC);
CREATE INDEX idx_trigger_patient ON trigger_logs(patient_id);
CREATE INDEX idx_trigger_category ON trigger_logs(trigger_category, timestamp);

-- Module progress
CREATE INDEX idx_module_progress ON patient_module_progress(patient_id, module_id);
CREATE INDEX idx_module_status ON patient_module_progress(status);

-- SOS alerts
CREATE INDEX idx_sos_patient ON sos_alerts(patient_id);
CREATE INDEX idx_sos_status ON sos_alerts(status);
CREATE INDEX idx_sos_created ON sos_alerts(created_at DESC);

-- Notifications
CREATE INDEX idx_notification_user ON notifications(user_id, read);
CREATE INDEX idx_notification_type ON notifications(type, sent_at);

-- Audit trail
CREATE INDEX idx_audit_user ON audit_logs(user_id);
CREATE INDEX idx_audit_time ON audit_logs(timestamp DESC);
CREATE INDEX idx_audit_resource ON audit_logs(resource_type, resource_id);
CREATE INDEX idx_audit_action ON audit_logs(action);

-- Streaks and badges
CREATE INDEX idx_streak_patient ON patient_streaks(patient_id);
CREATE INDEX idx_streak_type ON patient_streaks(streak_type);
CREATE INDEX idx_badge_patient ON patient_badges(patient_id);
```

---

## Data Integrity Constraints

### Foreign Key Cascade Rules

```sql
-- User deletion cascades
ALTER TABLE admin_profiles 
    ADD CONSTRAINT fk_admin_user 
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE;

ALTER TABLE counsellor_profiles 
    ADD CONSTRAINT fk_counsellor_user 
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE;

ALTER TABLE patient_profiles 
    ADD CONSTRAINT fk_patient_user 
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE;

-- Session integrity
ALTER TABLE counselling_sessions 
    ADD CONSTRAINT fk_session_patient 
    FOREIGN KEY (patient_id) REFERENCES users(id) ON DELETE CASCADE;

ALTER TABLE counselling_sessions 
    ADD CONSTRAINT fk_session_counsellor 
    FOREIGN KEY (counsellor_id) REFERENCES users(id) ON DELETE SET NULL;

-- Prescription integrity
ALTER TABLE prescriptions 
    ADD CONSTRAINT fk_prescription_patient 
    FOREIGN KEY (patient_id) REFERENCES users(id) ON DELETE CASCADE;

ALTER TABLE prescriptions 
    ADD CONSTRAINT fk_prescription_session 
    FOREIGN KEY (session_id) REFERENCES counselling_sessions(id) ON DELETE SET NULL;

-- Tracking data retention
ALTER TABLE tobacco_logs 
    ADD CONSTRAINT fk_tobacco_patient 
    FOREIGN KEY (patient_id) REFERENCES users(id) ON DELETE CASCADE;

ALTER TABLE craving_logs 
    ADD CONSTRAINT fk_craving_patient 
    FOREIGN KEY (patient_id) REFERENCES users(id) ON DELETE CASCADE;

ALTER TABLE trigger_logs 
    ADD CONSTRAINT fk_trigger_patient 
    FOREIGN KEY (patient_id) REFERENCES users(id) ON DELETE CASCADE;
```

### Unique Constraints

```sql
-- Prevent duplicate enrollments
ALTER TABLE patient_module_progress 
    ADD CONSTRAINT uk_patient_module 
    UNIQUE (patient_id, module_id);

-- Prevent duplicate badges
ALTER TABLE patient_badges 
    ADD CONSTRAINT uk_patient_badge 
    UNIQUE (patient_id, badge_id);

-- Prevent duplicate streaks
ALTER TABLE patient_streaks 
    ADD CONSTRAINT uk_patient_streak_type 
    UNIQUE (patient_id, streak_type);

-- Email uniqueness
ALTER TABLE users 
    ADD CONSTRAINT uk_users_email 
    UNIQUE (email);
```

---

## Data Volume Estimates (Year 1)

| Table | Records | Growth Rate | Storage |
|-------|---------|-------------|---------|
| users | 1,020 | 85/month | 500 KB |
| patient_profiles | 1,000 | 80/month | 2 MB |
| counsellor_profiles | 10 | 1/month | 50 KB |
| counselling_sessions | 12,000 | 1,000/month | 15 MB |
| prescriptions | 12,000 | 1,000/month | 5 MB |
| tobacco_logs | 365,000 | 30,000/month | 50 MB |
| craving_logs | 120,000 | 10,000/month | 30 MB |
| trigger_logs | 60,000 | 5,000/month | 20 MB |
| ai_chat_messages | 500,000 | 40,000/month | 200 MB |
| notifications | 180,000 | 15,000/month | 25 MB |
| audit_logs | 1,000,000 | 80,000/month | 300 MB |
| **TOTAL** | **~2.3M** | **~180K/month** | **~650 MB** |

**Projected 3-Year Storage**: ~8 GB (well within budget)

---

## Backup Strategy

### Automated Backups

```bash
#!/bin/bash
# Daily backup script

# Full database backup
docker-compose exec -T postgres pg_dump -U tcc_user tcc_db | \
  gzip > /backups/tcc_db_$(date +%Y%m%d_%H%M%S).sql.gz

# Keep last 7 daily backups
find /backups -name "tcc_db_*.sql.gz" -mtime +7 -delete

# Weekly full backup to remote
if [ $(date +%u) -eq 7 ]; then
  rsync -avz /backups/ backup-server:/tcc-backups/
fi
```

### Retention Policy

- **Daily backups**: 7 days
- **Weekly backups**: 4 weeks
- **Monthly backups**: 12 months
- **Yearly backups**: 3 years

---

