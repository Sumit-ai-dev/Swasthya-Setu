# Swasthya-Setu: Design Document

## Executive Summary

This document outlines the technical architecture, system design, and implementation strategy for Swasthya-Setu, an offline-first AI-powered rural health platform. The design prioritizes on-device processing, zero internet dependency, and seamless integration with India's government health infrastructure.

---

## 1. System Architecture Overview

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    SWASTHYA-SETU PLATFORM                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              OFFLINE LAYER (On-Device)                   │   │
│  ├──────────────────────────────────────────────────────────┤   │
│  │                                                            │   │
│  │  ┌─────────────────┐  ┌──────────────────┐              │   │
│  │  │  Symptom NLP    │  │  ISL Recognition │              │   │
│  │  │  (DistilBERT)   │  │  (MediaPipe +    │              │   │
│  │  │                 │  │   Transformer)   │              │   │
│  │  └────────┬────────┘  └────────┬─────────┘              │   │
│  │           │                    │                         │   │
│  │           └────────┬───────────┘                         │   │
│  │                    ▼                                      │   │
│  │           ┌─────────────────┐                            │   │
│  │           │  Triage Engine  │                            │   │
│  │           │ (Green/Yellow/  │                            │   │
│  │           │     Red)        │                            │   │
│  │           └────────┬────────┘                            │   │
│  │                    │                                      │   │
│  │           ┌────────┴────────┐                            │   │
│  │           ▼                 ▼                            │   │
│  │    ┌────────────┐    ┌──────────────┐                   │   │
│  │    │ RAG Chatbot│    │ ISL Video    │                   │   │
│  │    │(Llama 3)   │    │ Generation   │                   │   │
│  │    └────────────┘    └──────────────┘                   │   │
│  │                                                            │   │
│  │  ┌──────────────────────────────────────────────────┐   │   │
│  │  │  Local Database (SQLite + pgvector)              │   │   │
│  │  │  - Patient records                               │   │   │
│  │  │  - Consultation history                          │   │   │
│  │  │  - Medical guidelines (500+ docs)                │   │   │
│  │  │  - ISL sign vocabulary                           │   │   │
│  │  └──────────────────────────────────────────────────┘   │   │
│  │                                                            │   │
│  └──────────────────────────────────────────────────────────┘   │
│                           │                                      │
│                           │ (Sync when online)                   │
│                           ▼                                      │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              ONLINE LAYER (Cloud)                        │   │
│  ├──────────────────────────────────────────────────────────┤   │
│  │                                                            │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │   │
│  │  │ eSanjeevani  │  │    ABDM      │  │  Bhashini    │   │   │
│  │  │ Integration  │  │ Integration  │  │ Integration  │   │   │
│  │  └──────────────┘  └──────────────┘  └──────────────┘   │   │
│  │                                                            │   │
│  │  ┌──────────────────────────────────────────────────┐   │   │
│  │  │  Admin Dashboard                                 │   │   │
│  │  │  - Vacancy tracking                              │   │   │
│  │  │  - Outbreak detection                            │   │   │
│  │  │  - Bed availability                              │   │   │
│  │  │  - ASHA activity monitoring                       │   │   │
│  │  └──────────────────────────────────────────────────┘   │   │
│  │                                                            │   │
│  │  ┌──────────────────────────────────────────────────┐   │   │
│  │  │  Cloud Database (PostgreSQL)                     │   │   │
│  │  │  - Aggregated health data                        │   │   │
│  │  │  - District-level analytics                      │   │   │
│  │  │  - Audit logs                                    │   │   │
│  │  └──────────────────────────────────────────────────┘   │   │
│  │                                                            │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 Deployment Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    DEPLOYMENT CHANNELS                       │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Mobile App  │  │ WhatsApp Bot │  │     IVR      │      │
│  │  (Android)   │  │              │  │  (Voice)     │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│                                                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │     SMS      │  │  Web Portal  │  │  Dashboard   │      │
│  │  (Basic)     │  │  (Patients)  │  │  (Admin)     │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│                                                               │
│  All channels powered by same core AI engine                │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Component Design

### 2.1 Symptom Understanding Engine (NLP)

#### 2.1.1 Architecture

**Model**: DistilBERT (fine-tuned on 10,000 Indian medical conversations)

**Input Processing**:
```
Raw Input (Hindi/Tamil/Bengali/etc.)
    ↓
Tokenization (WordPiece)
    ↓
DistilBERT Encoder (6 layers, 768 hidden units)
    ↓
Named Entity Recognition (NER) Head
    ↓
Structured Symptoms (JSON)
```

**Model Specifications**:
- **Base Model**: DistilBERT (40% smaller than BERT)
- **Fine-tuning Data**: 10,000 Indian medical conversations
- **Languages**: Hindi, Tamil, Bengali, Marathi, Gujarati, Kannada, Telugu, Malayalam, Punjabi, Urdu, Odia, Assamese, Maithili, Santali, Kashmiri, Konkani, Manipuri, Nepali, Sindhi, Dogri, Bodo, Santhali
- **Performance**: F1 score 0.91
- **Deployment**: TensorFlow Lite (quantized to int8)
- **Model Size**: 45 MB
- **Inference Time**: <5 seconds on ₹8,000 phone

**Training Pipeline**:
1. Data collection from government health records
2. Annotation by medical professionals
3. Augmentation using back-translation
4. Fine-tuning with LoRA (Low-Rank Adaptation)
5. Quantization for mobile deployment
6. Continuous retraining with new data

#### 2.1.2 Entity Extraction
- **Primary Symptoms**: Main complaint (e.g., fever, cough)
- **Secondary Symptoms**: Associated symptoms (e.g., body ache with fever)
- **Severity Indicators**: Mild/moderate/severe
- **Duration**: How long symptoms present
- **Comorbidities**: Existing conditions
- **Medications**: Current medications

#### 2.1.3 Offline Operation
- All processing on-device
- No API calls to cloud
- Local model weights stored in app
- Periodic model updates via app store

### 2.2 Indian Sign Language Recognition (CV + DL)

#### 2.2.1 Architecture

```
Video Input (30 FPS)
    ↓
MediaPipe Holistic
(Detects 543 keypoints: hands, face, body)
    ↓
Keypoint Sequence (30 frames)
    ↓
Transformer Encoder
(12 layers, 8 attention heads)
    ↓
ISL Sign Classification
(50+ health signs)
    ↓
Confidence Score
```

#### 2.2.2 MediaPipe Holistic
- **Hand Keypoints**: 21 per hand (42 total)
- **Face Keypoints**: 468 points
- **Body Keypoints**: 33 points
- **Total**: 543 keypoints per frame
- **Frame Rate**: 30 FPS
- **Latency**: <100ms per frame

#### 2.2.3 Transformer Model
- **Architecture**: Temporal Transformer
- **Input**: Sequence of 30 keypoint frames
- **Layers**: 12 encoder layers
- **Attention Heads**: 8
- **Hidden Dimension**: 512
- **Output**: Sign classification (50+ health signs)
- **Accuracy**: 85% on health signs
- **Model Size**: 15 MB
- **Inference Time**: <100ms

#### 2.2.4 ISL Sign Vocabulary (Health Domain)
- **Phase 1** (MVP): 50 signs (fever, cough, pain, etc.)
- **Phase 2**: 100 signs (body parts, symptoms, actions)
- **Phase 3**: 200+ signs (comprehensive medical vocabulary)

#### 2.2.5 ISL Video Response Generation
- **Method**: Pre-recorded ISL vocabulary + composition
- **Storage**: 500 MB of ISL video clips
- **Generation**: Real-time video composition
- **Response Time**: <5 seconds
- **Quality**: 720p, 30 FPS

### 2.3 Health Chatbot (RAG + LLM)

#### 2.3.1 Architecture

```
User Question
    ↓
Embedding (all-MiniLM)
    ↓
Vector Search (pgvector)
    ↓
Retrieve Top-3 Documents
    ↓
Prompt Construction
    ↓
Llama 3 (4-bit quantized)
    ↓
Response Generation
    ↓
Multi-language Output
```

#### 2.3.2 Knowledge Base
- **Source**: 500+ government medical guidelines
  - Ayushman Bharat protocols
  - WHO recommendations
  - Indian government health advisories
  - ICMR guidelines
- **Storage**: pgvector (PostgreSQL extension)
- **Embedding Model**: all-MiniLM (384 dimensions)
- **Update Frequency**: Weekly

#### 2.3.3 LLM Specifications
- **Model**: Llama 3 (8B parameters)
- **Quantization**: 4-bit (GPTQ)
- **Model Size**: 2.5 GB
- **Inference Time**: <1.2 seconds
- **Deployment**: On-device (TensorFlow Lite or ONNX)
- **Languages**: 22+ Indian languages

#### 2.3.4 RAG Pipeline
1. **Retrieval**: Semantic search using embeddings
2. **Ranking**: BM25 + semantic similarity
3. **Prompt Construction**: Few-shot examples + retrieved context
4. **Generation**: Llama 3 with temperature=0.3 (deterministic)
5. **Post-processing**: Language-specific formatting

### 2.4 Triage Engine

#### 2.4.1 Triage Logic

```
Symptoms + Severity + Duration
    ↓
Rule-based Classification
    ↓
ML-based Confidence Scoring
    ↓
Green/Yellow/Red Output
```

#### 2.4.2 Classification Rules

**Green (Home Care)**:
- Common cold, mild cough
- Minor cuts, bruises
- Mild headache
- Indigestion
- Fatigue

**Yellow (Pharmacy)**:
- Moderate fever (38-39°C)
- Persistent cough (>1 week)
- Mild diarrhea
- Skin rashes
- Mild joint pain

**Red (Specialist)**:
- High fever (>39°C) + confusion
- Severe cough + difficulty breathing
- Chest pain
- Severe abdominal pain
- Pregnancy complications
- Severe allergic reactions
- Suspected fractures

#### 2.4.3 Confidence Scoring
- **Symptom Confidence**: 0-1 (from NLP model)
- **Triage Confidence**: 0-1 (from rule engine)
- **Overall Confidence**: Weighted average
- **Threshold**: >0.7 for confident classification

### 2.5 Government Integration Layer

#### 2.5.1 eSanjeevani Integration

**API Endpoints**:
- `POST /api/v2/teleconsultation/book` - Book consultation
- `GET /api/v2/specialists/availability` - Check specialist availability
- `POST /api/v2/prescription/push` - Push prescription

**Data Flow**:
```
Red Triage Result
    ↓
Extract Patient Details
    ↓
Call eSanjeevani API
    ↓
Auto-book Consultation
    ↓
Get Booking Confirmation
    ↓
Display to Patient
```

#### 2.5.2 ABDM Integration

**API Endpoints**:
- `POST /api/v1/health-id/create` - Create Health ID
- `POST /api/v1/health-records/store` - Store records
- `GET /api/v1/health-records/retrieve` - Retrieve records

**Data Stored**:
- Triage results
- Doctor consultations
- Prescriptions
- Lab reports
- Vaccination records

#### 2.5.3 Bhashini Integration

**API Endpoints**:
- `POST /api/v1/translate` - Translate text
- `POST /api/v1/tts` - Text-to-speech
- `POST /api/v1/asr` - Automatic speech recognition

**Languages**: 22 official Indian languages

### 2.6 Admin Dashboard

#### 2.6.1 Vacancy Tracking
- Real-time specialist vacancies
- Duration of vacancy
- PHC-wise breakdown
- Trend analysis

#### 2.6.2 Outbreak Detection
- Symptom cluster analysis
- Geographic heat maps
- Severity scoring
- Alert generation

#### 2.6.3 Bed Availability
- Real-time occupancy
- Bed type breakdown
- Referral routing
- Capacity planning

#### 2.6.4 ASHA Activity
- Daily consultations
- Triage distribution
- Patient outcomes
- Performance metrics

---

## 3. Data Model

### 3.1 Patient Record

```json
{
  "patient_id": "uuid",
  "health_id": "ABDM_ID",
  "name": "string",
  "age": "integer",
  "gender": "string",
  "phone": "string",
  "village": "string",
  "district": "string",
  "is_deaf": "boolean",
  "language_preference": "string",
  "created_at": "timestamp",
  "updated_at": "timestamp"
}
```

### 3.2 Consultation Record

```json
{
  "consultation_id": "uuid",
  "patient_id": "uuid",
  "asha_id": "uuid",
  "symptoms": ["string"],
  "symptom_confidence": "float",
  "triage_result": "enum(GREEN, YELLOW, RED)",
  "triage_confidence": "float",
  "advice": "string",
  "created_at": "timestamp",
  "synced_at": "timestamp"
}
```

### 3.3 Telemedicine Booking

```json
{
  "booking_id": "uuid",
  "consultation_id": "uuid",
  "esanjeevani_booking_id": "string",
  "specialist_type": "string",
  "scheduled_time": "timestamp",
  "status": "enum(PENDING, CONFIRMED, COMPLETED, CANCELLED)",
  "prescription": "string",
  "created_at": "timestamp"
}
```

---

## 4. Technology Stack

### 4.1 On-Device (Mobile)

| Component | Technology | Version |
|-----------|-----------|---------|
| Platform | Android | 8.0+ |
| Language | Kotlin | 1.9+ |
| UI Framework | Jetpack Compose | 1.5+ |
| ML Framework | TensorFlow Lite | 2.13+ |
| Database | SQLite | 3.40+ |
| Vector DB | pgvector (local) | 0.5+ |
| NLP | DistilBERT (TFLite) | - |
| CV | MediaPipe | 0.8.11+ |
| LLM | Llama 3 (4-bit) | - |

### 4.2 Cloud (Backend)

| Component | Technology | Version |
|-----------|-----------|---------|
| Runtime | Python | 3.11+ |
| Framework | FastAPI | 0.104+ |
| Database | PostgreSQL | 15+ |
| Vector DB | pgvector | 0.5+ |
| Cache | Redis | 7.0+ |
| Message Queue | RabbitMQ | 3.12+ |
| Container | Docker | 24.0+ |
| Orchestration | Kubernetes | 1.28+ |

### 4.3 Infrastructure

| Component | Service |
|-----------|---------|
| Cloud Provider | AWS / GCP / Azure |
| CDN | CloudFront / Cloudflare |
| Monitoring | Datadog / New Relic |
| Logging | ELK Stack / Splunk |
| CI/CD | GitHub Actions / GitLab CI |

---

## 5. Security Architecture

### 5.1 Data Privacy
- **Encryption at Rest**: AES-256
- **Encryption in Transit**: TLS 1.3
- **Patient Data**: Never leaves device unless explicitly synced
- **Compliance**: HIPAA-equivalent, Indian Data Protection Act

### 5.2 Authentication
- **ASHA**: Phone number + OTP
- **Doctor**: Email + password + 2FA
- **Admin**: Email + password + 2FA
- **Patient**: Optional (anonymous consultations supported)

### 5.3 Authorization
- **Role-Based Access Control (RBAC)**
  - ASHA: Can create consultations, view own data
  - Doctor: Can view assigned consultations, provide advice
  - Admin: Can view district-level data, manage users
  - Patient: Can view own health records

### 5.4 Audit & Compliance
- All operations logged with timestamp and user ID
- Audit trail for data access
- Compliance with Indian healthcare regulations

---

## 6. Scalability Design

### 6.1 Geographic Scale
- One ISL model works pan-India
- New district = add language pack (Bhashini)
- Cost per new village: ₹0

### 6.2 Technical Scale
- On-device AI = zero server cost per user
- Horizontal scaling for cloud components
- Database sharding by district
- CDN for content delivery

### 6.3 Channel Scale
- Same AI engine powers: app, WhatsApp, IVR, SMS
- Multi-channel deployment
- Zero additional engineering per channel

### 6.4 User Scale
- 1 million ASHA users by Month 24
- 10 million patient consultations by Month 36
- 100 districts by Month 36
- Zero performance degradation

---

## 7. Deployment Strategy

### 7.1 Phase 1: MVP (Months 1-6)
- Core symptom triage
- ISL recognition (50 signs)
- RAG chatbot
- Pharma CSR pilots (MSD, Sanofi)

### 7.2 Phase 2: Government Integration (Months 6-12)
- eSanjeevani integration
- ABDM integration
- Admin dashboard
- First 5 district pilots

### 7.3 Phase 3: Scale (Months 12-24)
- 20 districts operational
- Multi-language expansion
- Data monetization layer
- ₹2 Cr ARR achieved

### 7.4 Phase 4: National Scale (Months 24-36)
- 100 districts operational
- State-level partnerships
- ₹10 Cr ARR achieved
- Profitability milestone

---

## 8. Performance Targets

| Metric | Target |
|--------|--------|
| Symptom Triage Time | <30 seconds |
| ISL Recognition Latency | <100ms |
| Chatbot Response Time | <1.2 seconds |
| Dashboard Load Time | <2 seconds |
| App Startup Time | <3 seconds |
| Concurrent Users | 1 million |
| Daily Consultations | 100,000 |
| System Uptime | 99.9% |
| Data Sync Latency | <5 minutes |

---

## 9. Monitoring & Observability

### 9.1 Metrics
- Model accuracy (F1 score, precision, recall)
- API response times
- Error rates
- User engagement
- Data sync success rate

### 9.2 Logging
- Structured logging (JSON format)
- Centralized log aggregation
- Real-time alerting
- Audit trail for compliance

### 9.3 Tracing
- Distributed tracing for API calls
- Performance profiling
- Bottleneck identification

---

## 10. Testing Strategy

### 10.1 Unit Testing
- Model inference tests
- API endpoint tests
- Database query tests
- Coverage target: >80%

### 10.2 Integration Testing
- End-to-end consultation flow
- Government API integration
- Data sync verification
- Multi-language support

### 10.3 Performance Testing
- Load testing (1 million concurrent users)
- Stress testing (peak load scenarios)
- Latency profiling
- Memory profiling

### 10.4 Security Testing
- Penetration testing
- Data privacy audit
- Encryption verification
- Access control testing

---

## 11. Disaster Recovery

### 11.1 Backup Strategy
- Daily database backups
- Geo-redundant storage
- Point-in-time recovery
- RTO: 1 hour, RPO: 15 minutes

### 11.2 Failover
- Multi-region deployment
- Automatic failover
- Health checks every 30 seconds
- Zero data loss

---

## 12. Future Enhancements

### 12.1 Phase 2 Features
- Predictive health analytics
- Chronic disease management
- Maternal health tracking
- Vaccination reminders

### 12.2 Phase 3 Features
- Wearable device integration
- Genomic data analysis
- Drug interaction checking
- Clinical trial matching

### 12.3 Phase 4 Features
- Federated learning for privacy
- Blockchain for data integrity
- Advanced analytics dashboard
- AI-powered research platform

---

## Document Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-02-15 | Kiro | Initial design document |
