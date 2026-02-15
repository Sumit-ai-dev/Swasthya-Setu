# Swasthya-Setu: Requirements Document

## Executive Summary

Swasthya-Setu is an offline-first, AI-powered health platform designed to eliminate geographic barriers to healthcare in rural India. By transforming every ASHA's phone into a virtual specialist, the platform delivers 30-second symptom triage, one-tap telemedicine, and real-time Indian Sign Language translation—all on an ₹8,000 device with zero internet dependency.

**Target Impact**: Reduce preventable rural mortality by 4.4x, provide specialist access to 900 million citizens, and enable healthcare for 16 crore deaf Indians.

---

## 1. Problem Statement

### 1.1 The Distance Penalty
- **Current Reality**: A 50km distance from healthcare increases mortality risk by 4.4x; 100km increases it to 16.1x
- **Annual Impact**: Over 50,000 preventable deaths annually due to geographic barriers
- **Root Cause**: Lack of accessible specialist care in rural areas

### 1.2 The Specialist Drought
- **Vacancy Rate**: 66-87% of specialist posts in rural healthcare are vacant
- **Examples**:
  - Melghat: 1 pediatrician serving 3 lakh population
  - Kangra: 1 hospital for 7 lakh patients; 12 PHCs are defunct
- **Impact**: Rural patients cannot access specialist consultation

### 1.3 Systemic Invisibility
- **Current State**: No central database exists to track vacancies, available beds, or functional medical equipment
- **Consequence**: Health crises are impossible to manage effectively
- **Gap**: District administrators operate blind to real-time health data

### 1.4 The Communication Barrier
- **Affected Population**: 16 crore deaf Indians
- **Current Access**: Total absence of ISL (Indian Sign Language) interpreters in healthcare
- **Research Gap**: Standardized medical datasets confined to labs, not deployed clinically
- **Result**: Deaf patients are completely excluded from healthcare access

---

## 2. Solution Overview

### 2.1 Core Value Proposition
Swasthya-Setu eliminates four barriers simultaneously:
1. **Distance**: Specialist triage in 30 seconds, offline
2. **Specialist Shortage**: AI-powered decision support for every ASHA
3. **Invisibility**: Real-time health dashboard for administrators
4. **Communication**: First-ever on-device ISL recognition for healthcare

### 2.2 Four Pillars of the Solution

#### Pillar 1: Symptom Triage (30 seconds, offline)
- **User**: ASHA worker or patient
- **Input**: Spoken or typed symptoms in local language
- **Process**: On-device AI processes input in 30 seconds
- **Output**: Color-coded triage (Green/Yellow/Red)
  - **Green**: Home care advice
  - **Yellow**: Pharmacy recommendation
  - **Red**: Specialist consultation required
- **Outcome**: Eliminates 4.4x mortality risk from distance

#### Pillar 2: Indian Sign Language Recognition (Real-time, on-device)
- **User**: Deaf patient
- **Input**: Hand signs and gestures
- **Process**: 
  - MediaPipe detects 543 keypoints per frame
  - Transformer AI recognizes sign sequence
  - Converts to medical symptoms
- **Output**: 
  - Triage result (Green/Yellow/Red)
  - Doctor's advice rendered in ISL video
- **Outcome**: First-ever healthcare ISL model; zero exclusion

#### Pillar 3: Telemedicine Integration (One-tap, eSanjeevani)
- **User**: Patient with Red triage result
- **Process**:
  - One-tap auto-booking of eSanjeevani teleconsultation
  - Patient stays in village
  - Specialist appears on screen
  - Prescription pushed to ABDM Health ID
- **Outcome**: Amplifies government infrastructure; no replacement needed

#### Pillar 4: Real-time Dashboard (Transparency)
- **User**: District health administrators
- **Data Visible**:
  - Live specialist vacancies
  - Real-time outbreak tracking
  - Bed availability across PHCs
  - ASHA activity and triage patterns
- **Outcome**: First-ever visibility into rural health crisis; data-driven decisions

---

## 3. Functional Requirements

### 3.1 Symptom Triage Engine

#### FR-3.1.1: Multi-language Symptom Input
- **Requirement**: Accept symptom input in Hindi, Tamil, Bengali, and 19+ Indian languages
- **Input Methods**: 
  - Text input (colloquial, unstructured)
  - Voice input (with automatic transcription)
- **Acceptance Criteria**:
  - Support at least 22 Indian languages
  - Handle colloquial phrasing (e.g., "pet kharab" instead of "abdominal pain")
  - Process input in <5 seconds

#### FR-3.1.2: Medical Entity Extraction
- **Requirement**: Extract structured medical symptoms from unstructured input
- **Model**: DistilBERT fine-tuned on 10,000 Indian medical conversations
- **Acceptance Criteria**:
  - F1 score ≥ 0.91
  - Identify primary and secondary symptoms
  - Recognize symptom severity indicators
  - Zero cloud dependency

#### FR-3.1.3: Triage Classification
- **Requirement**: Classify symptoms into Green/Yellow/Red categories
- **Logic**:
  - **Green**: Self-limiting conditions, home care sufficient
  - **Yellow**: Pharmacy-level intervention needed
  - **Red**: Specialist consultation required
- **Acceptance Criteria**:
  - Classification in <30 seconds
  - Confidence score for each classification
  - Explainable reasoning (why this category)

#### FR-3.1.4: Offline Operation
- **Requirement**: All triage operations run on-device without internet
- **Acceptance Criteria**:
  - Zero API calls to cloud services
  - Works on ₹8,000 budget phones
  - TensorFlow Lite deployment
  - Model size <50 MB

### 3.2 Indian Sign Language Recognition

#### FR-3.2.1: Real-time Hand Gesture Detection
- **Requirement**: Detect and track hand movements in real-time
- **Technology**: MediaPipe Holistic (543 keypoints per frame)
- **Acceptance Criteria**:
  - 30 FPS processing on budget phones
  - Detect hands in various lighting conditions
  - Track both hands simultaneously
  - Latency <100ms

#### FR-3.2.2: ISL Sign Recognition
- **Requirement**: Recognize health-related ISL signs and convert to medical symptoms
- **Model**: Transformer neural network for sequence prediction
- **Acceptance Criteria**:
  - 85% accuracy on 50+ health signs
  - Expandable to 200+ signs
  - On-device deployment (15 MB model)
  - Real-time processing

#### FR-3.2.3: ISL Video Response Generation
- **Requirement**: Generate ISL video responses to triage results and doctor advice
- **Process**:
  - Text-to-ISL video synthesis
  - Pre-recorded ISL vocabulary
  - Real-time video composition
- **Acceptance Criteria**:
  - Generate response video in <5 seconds
  - Natural, fluent ISL presentation
  - Synchronized with audio (if available)

#### FR-3.2.4: Accessibility Compliance
- **Requirement**: Ensure full healthcare access for deaf patients
- **Acceptance Criteria**:
  - All triage outputs available in ISL
  - All doctor advice available in ISL
  - No reliance on audio-only content
  - Compliance with Rights of Persons with Disabilities Act, 2016

### 3.3 Health Chatbot (RAG + LLM)

#### FR-3.3.1: Knowledge Base Integration
- **Requirement**: Access 500+ government medical guidelines for accurate responses
- **Sources**:
  - Ayushman Bharat guidelines
  - WHO recommendations
  - Indian government health protocols
- **Acceptance Criteria**:
  - pgvector database with 500+ documents
  - Semantic search capability
  - Document versioning and updates

#### FR-3.3.2: Question Answering
- **Requirement**: Answer follow-up health questions with accurate, locally relevant information
- **Process**:
  - Embedding-based retrieval (all-MiniLM)
  - LLM generation (Llama 3, 4-bit quantized)
  - Multi-language support
- **Acceptance Criteria**:
  - Response time <1.2 seconds
  - Grounded in official guidelines (no hallucinations)
  - Available in 22+ Indian languages
  - On-device operation (zero API costs)

#### FR-3.3.3: Context Awareness
- **Requirement**: Maintain conversation context across multiple questions
- **Acceptance Criteria**:
  - Remember patient's symptoms and triage result
  - Provide contextually relevant follow-up advice
  - Handle multi-turn conversations

### 3.4 Government Infrastructure Integration

#### FR-3.4.1: eSanjeevani Integration
- **Requirement**: Auto-book telemedicine consultations on eSanjeevani platform
- **Process**:
  - Red triage cases trigger auto-booking
  - Patient details pre-filled
  - Specialist assignment automated
- **Acceptance Criteria**:
  - One-tap booking for patients
  - Integration with eSanjeevani API
  - Real-time availability checking
  - Booking confirmation within 2 minutes

#### FR-3.4.2: ABDM Health ID Integration
- **Requirement**: Push patient records and prescriptions to ABDM Health ID
- **Process**:
  - Create/link ABDM Health ID
  - Store triage results
  - Store doctor prescriptions
  - Enable interoperability
- **Acceptance Criteria**:
  - ABDM API compliance
  - Secure data transmission
  - Patient consent management
  - Data encryption in transit and at rest

#### FR-3.4.3: Bhashini Integration
- **Requirement**: Leverage government AI translation service for 22+ languages
- **Acceptance Criteria**:
  - Support all 22 official Indian languages
  - Real-time translation
  - Medical terminology accuracy
  - Fallback to on-device translation if needed

### 3.5 Real-time Dashboard

#### FR-3.5.1: Vacancy Tracking
- **Requirement**: Display live specialist vacancies across district
- **Data Points**:
  - Vacant positions by specialty
  - Duration of vacancy
  - PHC-wise vacancy status
- **Acceptance Criteria**:
  - Real-time updates (refresh every 5 minutes)
  - Drill-down to PHC level
  - Historical trend analysis

#### FR-3.5.2: Outbreak Detection
- **Requirement**: Identify disease outbreaks in real-time
- **Process**:
  - Aggregate symptom data from ASHAs
  - Detect unusual symptom clusters
  - Alert administrators
- **Acceptance Criteria**:
  - Detect outbreaks within 24 hours
  - Geographic heat map visualization
  - Severity scoring

#### FR-3.5.3: Bed Availability
- **Requirement**: Display real-time bed availability across PHCs
- **Data Points**:
  - Total beds per PHC
  - Occupied beds
  - Available beds by type (general, ICU, maternity)
- **Acceptance Criteria**:
  - Real-time updates
  - Accurate occupancy tracking
  - Referral routing based on availability

#### FR-3.5.4: ASHA Activity Monitoring
- **Requirement**: Track ASHA activity and triage patterns
- **Metrics**:
  - Daily consultations per ASHA
  - Triage distribution (Green/Yellow/Red)
  - Patient outcomes
- **Acceptance Criteria**:
  - Real-time activity tracking
  - Performance analytics
  - Anomaly detection

---

## 4. Non-Functional Requirements

### 4.1 Performance

#### NFR-4.1.1: Response Time
- Symptom triage: <30 seconds
- ISL recognition: <100ms latency
- Chatbot response: <1.2 seconds
- Dashboard load: <2 seconds

#### NFR-4.1.2: Throughput
- Support 1 million concurrent ASHA users
- Handle 100,000 daily consultations
- Process 10,000 ISL sign recognitions per hour

#### NFR-4.1.3: Scalability
- Horizontal scaling for cloud components
- Vertical scaling for on-device components
- Zero performance degradation with 10x user growth

### 4.2 Reliability

#### NFR-4.2.1: Availability
- 99.9% uptime for cloud services
- 100% availability for on-device features (offline-first)
- Graceful degradation when internet unavailable

#### NFR-4.2.2: Data Consistency
- Eventual consistency for synced data
- Conflict resolution for offline edits
- Data integrity validation

#### NFR-4.2.3: Error Handling
- Graceful failure modes
- User-friendly error messages
- Automatic retry with exponential backoff

### 4.3 Security

#### NFR-4.3.1: Data Privacy
- HIPAA-equivalent privacy standards
- Patient data never leaves device unless explicitly synced
- Encryption at rest and in transit
- Compliance with Indian Data Protection Act

#### NFR-4.3.2: Authentication
- Multi-factor authentication for administrators
- ASHA authentication via phone number + OTP
- Patient consent management

#### NFR-4.3.3: Authorization
- Role-based access control (ASHA, Doctor, Administrator)
- Data access logging
- Audit trails for all operations

### 4.4 Usability

#### NFR-4.4.1: User Interface
- Simple, intuitive design for low-literacy users
- Large touch targets (minimum 48px)
- High contrast for visibility
- Support for screen readers

#### NFR-4.4.2: Accessibility
- WCAG 2.1 AA compliance
- ISL video support for deaf users
- Text alternatives for all audio
- Keyboard navigation support

#### NFR-4.4.3: Localization
- Support 22+ Indian languages
- Culturally appropriate content
- Local currency and units

### 4.5 Compatibility

#### NFR-4.5.1: Device Support
- Minimum: ₹8,000 budget phones (2GB RAM, Android 8+)
- Target: 95% of Indian smartphones
- iOS support (secondary priority)

#### NFR-4.5.2: Network Compatibility
- Works on 2G networks
- Optimized for 3G/4G
- Offline-first architecture

#### NFR-4.5.3: Integration Compatibility
- eSanjeevani API v2.0+
- ABDM API v1.0+
- Bhashini API v1.0+

### 4.6 Maintainability

#### NFR-4.6.1: Code Quality
- Modular architecture
- Comprehensive documentation
- Unit test coverage >80%
- Automated CI/CD pipeline

#### NFR-4.6.2: Monitoring
- Real-time error tracking
- Performance monitoring
- User analytics
- Health check dashboards

---

## 5. Data Requirements

### 5.1 Patient Data
- Symptoms (structured and unstructured)
- Triage results
- Doctor consultations
- Prescriptions
- Health outcomes

### 5.2 ASHA Data
- Activity logs
- Consultation history
- Performance metrics
- Training records

### 5.3 Administrative Data
- Vacancy information
- Bed availability
- Equipment status
- Outbreak alerts

### 5.4 System Data
- Model performance metrics
- API usage logs
- Error logs
- User feedback

---

## 6. Deployment Requirements

### 6.1 Target Users
- **Primary**: 1 million ASHA workers across rural India
- **Secondary**: 900 million rural citizens
- **Tertiary**: 16 crore deaf Indians
- **Quaternary**: District health administrators

### 6.2 Deployment Channels
- **Mobile App**: Android (primary), iOS (secondary)
- **WhatsApp Bot**: For users without app access
- **IVR**: For voice-only access
- **SMS**: For basic triage queries
- **Web Dashboard**: For administrators

### 6.3 Geographic Scope
- **Phase 1**: 5 pilot districts
- **Phase 2**: 20 districts by Month 24
- **Phase 3**: 100 districts by Month 36
- **Phase 4**: Pan-India coverage

---

## 7. Success Metrics

### 7.1 Clinical Impact
- Reduce mortality from distance by 4.4x
- Provide specialist access to 900 million rural citizens
- Enable healthcare for 16 crore deaf Indians
- Achieve 90% disability compliance across districts

### 7.2 Operational Impact
- Fill specialist vacancy gap in 20+ districts
- Reduce average triage time from 2 hours to 30 seconds
- Increase PHC functionality from 13% to 95%
- Enable real-time health visibility

### 7.3 Business Impact
- ₹2 Cr ARR by Month 24 (20 districts)
- ₹10 Cr ARR by Month 36 (100 districts)
- 90% gross margins
- Profitability in 18 months
- ₹15+ Cr ARR by Year 3

### 7.4 User Adoption
- 1 million ASHA users by Month 24
- 10 million patient consultations by Month 36
- 95% user retention rate
- 4.5+ app rating

---

## 8. Constraints and Assumptions

### 8.1 Constraints
- Must work on ₹8,000 budget phones
- Must work offline (zero internet dependency)
- Must support 22+ Indian languages
- Must comply with Indian healthcare regulations
- Must integrate with existing government infrastructure

### 8.2 Assumptions
- Government will provide ABDM and eSanjeevani API access
- ASHAs have basic smartphone literacy
- District health societies will allocate budget
- Pharma CSR programs will participate
- Internet connectivity will improve over time (for sync)

---

## 9. Out of Scope

- Hospital management system (ERP)
- Pharmacy inventory management
- Medical imaging analysis
- Surgical planning
- Inpatient care management
- Billing and insurance processing

---

## 10. Glossary

- **ASHA**: Accredited Social Health Activist (frontline health worker)
- **PHC**: Primary Health Centre
- **ISL**: Indian Sign Language
- **ABDM**: Ayushman Bharat Digital Mission
- **eSanjeevani**: National telemedicine platform
- **Bhashini**: Government AI translation service
- **RAG**: Retrieval-Augmented Generation
- **LLM**: Large Language Model
- **NLP**: Natural Language Processing
- **CV**: Computer Vision
- **DL**: Deep Learning
- **ARR**: Annual Recurring Revenue

---

## Document Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-02-15 | Kiro | Initial requirements document |

