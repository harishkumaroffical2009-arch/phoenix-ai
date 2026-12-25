

# PHOENIX AI
### Master Project Notes — Version 1.0

**Project Identity:** Phoenix AI  
**Tagline:** Your Smart AI Learning Companion  
**Core Principle:** Language should never be a barrier to learning.  
**Development Direction:** Native Android First  
**Project Status:** Planning and architecture definition

---

## 1. Vision

Create an accessible, affordable, multilingual AI learning companion that helps students understand concepts, learn at their own pace, identify knowledge gaps and improve through evidence-based learning.

## 2. Mission

- Make quality learning support accessible to more students.
- Reduce language barriers in education.
- Help students understand instead of simply memorising.
- Adapt explanations to individual learning needs.
- Build a reliable learning system rather than just another chatbot.

## 3. Core Problems

1. Students struggle to understand lessons in unfamiliar languages.
2. Generic explanations do not suit every learner.
3. Students may not know which concepts they have misunderstood.
4. Learning progress is often measured without sufficient evidence.
5. Affordable, personalised learning support is not equally accessible.

These problems must be validated through research before making strong product claims.

## 4. Core Product Philosophy

- Understanding over memorisation.
- Personalisation over generic responses.
- Evidence over assumptions.
- Accessibility over unnecessary complexity.
- Learning progress over engagement metrics.
- Privacy and safety by design.
- Completion over endless expansion.

## 5. Target Users

- School students
- College students
- Self-learners
- Students from regional-language backgrounds
- Learners who need step-by-step explanations

## 6. Main Features

### A. AI Teacher
- Beginner-to-advanced explanations
- Step-by-step teaching
- Examples and analogies
- Concept checking
- Misconception identification
- Re-explanation when needed

### B. AI Assistant
- Multilingual doubt clarification
- Contextual conversations
- Study assistance
- Document-based questions in later phases

### C. Courses
- Education level
- Subject
- Chapter
- Topic and subtopic
- Learning objectives
- Lessons, examples and practice

### D. Adaptive Quiz
- MCQ and conceptual questions
- Difficulty adaptation
- Answer explanations
- Weak-topic identification
- Revision recommendations

### E. Language Intelligence
Initial language direction:
- English
- Tamil
- Hindi

Additional requirements:
- Tanglish understanding
- Code-switching
- Technical terminology consistency
- Language-aware explanations

### F. Learning Progress
- Subject-wise progress
- Topic-wise progress
- Assessment history
- Knowledge gaps
- Revision recommendations
- Evidence-based mastery estimates

### G. Phoenix Guardian
- Armored Phoenix Guardian identity
- Learning milestones
- Achievements
- Diamonds reward system
- No XP or Phoenix Points

Progress must be based on actual learning activity, not idle time or fabricated activity.

## 7. Technology Architecture

### Android Application
- Kotlin
- Jetpack Compose
- MVVM
- Clean Architecture principles
- Hilt
- Room
- DataStore
- Retrofit
- OkHttp

### Backend
- Python 3.13
- FastAPI
- REST API
- Server-Sent Events (SSE)
- Modular monolith architecture initially

### Database
- PostgreSQL
- Alembic migrations

### Testing
- pytest
- Android unit tests
- Integration tests
- UI tests
- Security and recovery tests

### Deployment
- Docker-based development and deployment
- Environment-based configuration
- Independent backups

**Status:** Selected architectural direction; implementation not yet verified.

## 8. AI Learning Intelligence

This is the central intelligence layer of Phoenix AI.

It should include:

1. Student Learning Profile
2. Knowledge Map
3. Adaptive Teaching Engine
4. Assessment Intelligence
5. Learning Recommendations
6. Progress Evaluation

The system should distinguish between:
- What the student has studied
- What the student has understood
- What the student can apply
- What remains uncertain

## 9. Main User Journey

Welcome → Registration/Login → Onboarding → Initial Assessment → Personalised Home

Learning journey:

Select Course → Select Topic → Learn → Concept Check → Practice → Feedback → Revision or Next Topic

Assistant journey:

Ask Question → Receive Explanation → Check Understanding → Follow-up Guidance

## 10. Development Roadmap

### Phase 0 — Foundation
- Finalise requirements
- Complete architecture documentation
- Define database design
- Define API contracts
- Create risk register

### Phase 1 — Technical Foundation
- Android project setup
- Backend setup
- Database connection
- Authentication foundation
- Basic testing infrastructure

### Phase 2 — Student Experience
- Onboarding
- Home dashboard
- Student profile
- Navigation

### Phase 3 — AI Learning
- AI Assistant
- AI Teacher
- Language handling
- Streaming responses

### Phase 4 — Academic System
- Courses
- Lessons
- Quiz
- Assessment feedback

### Phase 5 — Adaptive Intelligence
- Learning profile
- Knowledge map
- Mastery estimation
- Personalised revision

### Phase 6 — Production Readiness
- Security audit
- Performance testing
- Privacy review
- Backup and restoration testing
- Release preparation

## 11. Future Features

Not part of the initial MVP:
- Voice learning
- Camera-based learning
- PDF and handwriting understanding
- Advanced 3D Learning Lab
- Advanced multimodal learning

These features should be introduced only after the core learning system is reliable.

## 12. Security & Privacy

- Secure authentication
- Role-based authorisation
- Input validation
- API rate limiting
- Protected database access
- Secure file handling
- Privacy-conscious logging
- Backup and restoration
- Student data protection

## 13. Risk & Recovery Planning

| Risk | Preparation |
|---|---|
| AI provider failure | Provider-independent abstraction |
| Incorrect AI answers | Verification and uncertainty handling |
| Data loss | Independent backups |
| Database failure | Restoration testing |
| Cost increases | Usage monitoring |
| Feature expansion | Strict MVP scope |
| Language errors | Multilingual evaluation |
| Project access loss | Git and independent backups |

## 14. Required Documentation

1. Phoenix AI Product Requirements Document
2. System Architecture Document
3. Database Schema
4. API Documentation
5. Research Register
6. Testing Strategy
7. Risk Register
8. Decision Register
9. Recovery Plan
10. Release Checklist

## 15. Definition of Success

Phoenix AI should demonstrate:

- Reliable learning assistance
- Meaningful multilingual support
- Accurate and useful explanations
- Measurable learning outcomes
- Transparent progress tracking
- Secure handling of student information
- Reliable operation and recovery

A working UI alone does not establish product success.

## 16. Non-Negotiable Principles

1. Evidence Before Claims.
2. Research Before Major Decisions.
3. Safety Before Performance.
4. Understanding Before Memorisation.
5. Test Before Release.
6. Prepare for Downfall and Recovery.
7. No fake progress.
8. No unnecessary complexity.

**Final Vision:** Phoenix AI should not simply provide answers. It should help learners understand how to learn.

