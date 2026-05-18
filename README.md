# TalentFlow AI — Architecture Plan

## Hack Cx Together Hackathon — AI-powered Recruitment & Training

**Project**: AI Interview & Training Simulator  
**Team size**: 3–4 people  
**Timeline**: 2–3 weeks  
**Approach**: Hackathon-pragmatic MVP with production roadmap for post-hackathon development.

---

## Table of Contents

- [Part A: Hackathon MVP Architecture](#part-a-hackathon-mvp-architecture)
  - [1. Product Scope](#1-product-scope)
  - [2. System Overview](#2-system-overview)
  - [3. User Flow](#3-user-flow)
  - [4. API Specification](#4-api-specification)
  - [5. Database Schema](#5-database-schema)
  - [6. Backend Structure](#6-backend-structure)
  - [7. Frontend Structure](#7-frontend-structure)
  - [8. AI Service Design](#8-ai-service-design)
  - [9. LLM Output Reliability Strategy](#9-llm-output-reliability-strategy)
  - [10. Role-play Evaluation Rubric](#10-role-play-evaluation-rubric)
  - [11. Demo Dataset Strategy](#11-demo-dataset-strategy)
  - [12. Implementation Timeline](#12-implementation-timeline)
  - [13. Team Split](#13-team-split)
  - [14. Risk Handling](#14-risk-handling)
  - [15. Demo Script](#15-demo-script)
- [Part B: Production Roadmap Architecture](#part-b-production-roadmap-architecture)

---

# Part A: Hackathon MVP Architecture

## 1. Product Scope

### AI Interview & Training Simulator

Core flow:

```
CV + JD
→ AI extracts candidate profile + job requirements
→ AI generates interview plan (questions + rubric)
→ Candidate completes virtual interview (text-based)
→ AI evaluates answers with evidence
→ AI detects skill gaps
→ AI generates personalized training plan
→ Candidate practices via role-play simulation
→ AI evaluates role-play performance
```

This scope covers all 5 elements from the hackathon brief:

| Requirement         | How MVP addresses it                       |
| ------------------- | ------------------------------------------ |
| CV screening        | AI parses CV + extracts skills/experience  |
| Virtual interview   | Text-based interview with AI-generated Qs  |
| Skill-gap analysis  | Competency scoring + gap detection         |
| Training plan       | AI-generated learning path from gaps       |
| Role-play practice  | AI-simulated scenario + scoring            |

---

## 2. System Overview

```
┌─────────────────────────────────────────────────────┐
│                  Frontend (Next.js)                  │
│  Upload │ Interview │ Report │ Training │ Role-play │
└────────────────────────┬────────────────────────────┘
                         │ HTTP/REST
                         ▼
┌─────────────────────────────────────────────────────┐
│                Backend API (FastAPI)                 │
│                                                     │
│  ┌──────────────┐  ┌────────────────────────────┐   │
│  │ Document     │  │ AI Services                │   │
│  │ Parser       │  │  • Interview Plan          │   │
│  │  • CV parse  │  │  • Answer Evaluation       │   │
│  │  • JD parse  │  │  • Skill Gap Analysis      │   │
│  └──────────────┘  │  • Training Plan           │   │
│                     │  • Role-play Engine        │   │
│                     └────────────────────────────┘   │
│                                                     │
│  ┌──────────────┐  ┌────────────────────────────┐   │
│  │ Database     │  │ File Storage               │   │
│  │ (PostgreSQL) │  │ (Local / Supabase)         │   │
│  └──────────────┘  └────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────┐
│           LLM Provider (via LiteLLM)                │
│  GPT-4o / GPT-4o-mini / Gemini Flash / Gemini Pro  │
└─────────────────────────────────────────────────────┘
```

---

## 3. User Flow

### Step 1: Upload CV + JD

**Input:**
- Candidate CV (PDF / DOCX / plain text)
- Job Description (text / PDF)
- Target role name (optional)

**Output — Parsed candidate profile:**

```json
{
  "candidate_name": "Nguyen Van A",
  "email": "nguyen.a@example.com",
  "skills": ["Python", "FastAPI", "SQL", "LLM", "RAG"],
  "experience_years": 2,
  "current_role": "Junior Software Engineer",
  "projects": [
    {"name": "RAG Chatbot", "description": "...", "technologies": ["LangChain", "OpenAI"]},
    {"name": "CV Parser", "description": "...", "technologies": ["Python", "spaCy"]}
  ],
  "education": "BSc Computer Science, HCMUT",
  "certifications": [],
  "summary": "..."
}
```

**Output — Parsed JD requirements:**

```json
{
  "role": "AI Engineer",
  "department": "Digital Banking",
  "required_skills": ["Python", "LLM", "RAG", "Vector DB", "API Design"],
  "nice_to_have": ["LangGraph", "MLOps", "Banking domain knowledge"],
  "responsibilities": ["Build AI agents", "Deploy production APIs", "Evaluate model quality"],
  "seniority": "Junior/Mid",
  "competencies": [
    {"name": "LLM Application Development", "required_level": 4},
    {"name": "System Design", "required_level": 3},
    {"name": "Communication", "required_level": 3}
  ]
}
```

---

### Step 2: Generate Interview Plan

AI creates a question set based on CV-JD gap analysis.

**Output:**

```json
{
  "interview_plan": {
    "total_duration_minutes": 45,
    "sections": [
      {
        "section": "Technical",
        "questions": [
          {
            "id": "q1",
            "competency": "LLM Application Development",
            "question": "Describe how you would build a RAG system for internal document search in a bank.",
            "expected_signals": [
              "Understands chunking strategies",
              "Mentions embedding models",
              "Discusses retrieval quality metrics",
              "Addresses data security/access control"
            ],
            "difficulty": "medium",
            "max_score": 10,
            "time_limit_seconds": 300
          }
        ]
      },
      {
        "section": "Behavioral",
        "questions": [
          {
            "id": "q6",
            "competency": "Communication",
            "question": "Tell me about a time you had to explain a technical concept to a non-technical stakeholder.",
            "expected_signals": [
              "Uses analogies",
              "Adapts to audience",
              "Confirms understanding"
            ],
            "difficulty": "medium",
            "max_score": 10,
            "time_limit_seconds": 240
          }
        ]
      },
      {
        "section": "Situational",
        "questions": [
          {
            "id": "q9",
            "competency": "Problem Solving",
            "question": "Your RAG system returns incorrect answers 30% of the time in production. Walk me through your debugging approach.",
            "expected_signals": [
              "Systematic debugging",
              "Mentions evaluation metrics",
              "Considers retrieval vs generation issues"
            ],
            "difficulty": "hard",
            "max_score": 10,
            "time_limit_seconds": 300
          }
        ]
      }
    ]
  }
}
```

Target: 5–7 technical, 2–3 behavioral, 1–2 situational questions.

---

### Step 3: Virtual Interview

**MVP mode: text-based interview.**

- System presents one question at a time.
- Candidate types answer in text box.
- Optional: timer per question.
- Answers stored immediately in database.

**Stretch goal (if time allows): voice mode.**

```
Audio answer → Whisper STT → transcript → LLM evaluation
```

Voice mode is a demo bonus, not a requirement.

---

### Step 4: Evaluate Answers

Each answer is scored against its rubric.

**Output per answer:**

```json
{
  "question_id": "q1",
  "scores": {
    "technical_accuracy": 7,
    "communication_clarity": 6,
    "problem_solving": 7,
    "job_relevance": 8
  },
  "overall_score": 7.0,
  "strengths": [
    "Understands basic RAG pipeline",
    "Mentions vector database for embeddings"
  ],
  "weaknesses": [
    "Did not discuss evaluation metrics for retrieval quality",
    "Did not address data security or access control"
  ],
  "evidence": [
    {
      "quote": "I would chunk documents into 500-token segments and store embeddings in a vector database.",
      "signal_matched": "Understands chunking strategies",
      "assessment": "Shows understanding of basic retrieval pipeline"
    }
  ],
  "follow_up_suggestion": "How would you evaluate retrieval quality before deploying to production?"
}
```

**Critical principle: evidence-based evaluation.** Every score must be backed by a specific quote or observation from the candidate's answer.

---

### Step 5: Skill Gap Analysis

After all answers are evaluated:

```
Per-question scores → aggregate by competency → compare with JD requirements → detect gaps
```

**Output:**

```json
{
  "candidate_name": "Nguyen Van A",
  "overall_fit_score": 72,
  "fit_level": "Partially Qualified",
  "recommended_decision": "Conditional hire — requires upskilling",
  "competency_summary": [
    {
      "competency": "LLM Application Development",
      "required_level": 4,
      "observed_level": 3,
      "gap": 1,
      "gap_severity": "moderate"
    },
    {
      "competency": "RAG Evaluation & Quality",
      "required_level": 4,
      "observed_level": 1,
      "gap": 3,
      "gap_severity": "critical"
    }
  ],
  "top_skill_gaps": [
    {
      "skill": "RAG Evaluation",
      "gap_severity": "critical",
      "evidence": "Candidate did not mention retrieval metrics, test sets, or evaluation strategies in any answer."
    },
    {
      "skill": "Data Security in AI Systems",
      "gap_severity": "high",
      "evidence": "No mention of access control, PII handling, or data governance."
    }
  ]
}
```

---

### Step 6: Training Plan Generation

From skill gaps, AI generates a personalized learning path.

**Output:**

```json
{
  "training_plan": {
    "candidate_name": "Nguyen Van A",
    "total_estimated_days": 10,
    "modules": [
      {
        "priority": 1,
        "skill_gap": "RAG Evaluation",
        "learning_goal": "Understand how to evaluate retrieval quality and answer faithfulness in production RAG systems.",
        "activities": [
          {
            "type": "reading",
            "title": "RAG Evaluation Metrics: Recall@K, MRR, nDCG",
            "estimated_hours": 2
          },
          {
            "type": "hands-on",
            "title": "Build evaluation dataset for a sample RAG system",
            "estimated_hours": 4
          },
          {
            "type": "role-play",
            "title": "Explain RAG evaluation strategy to a product manager",
            "estimated_hours": 1
          }
        ],
        "success_criteria": "Can design a RAG evaluation pipeline with appropriate metrics.",
        "estimated_days": 3
      }
    ]
  }
}
```

---

### Step 7: Role-play Practice

Candidate practices scenarios related to their skill gaps.

**Setup:**

```json
{
  "scenario": {
    "title": "Explaining RAG Evaluation to Product Manager",
    "context": "You are an AI Engineer at a digital bank. Your team deployed a RAG system for internal policy search. The Product Manager asks why you need to spend time on evaluation before the next release.",
    "ai_role": "Product Manager (skeptical, time-pressured, non-technical)",
    "user_role": "AI Engineer",
    "objective": "Convince the PM that RAG evaluation is necessary and propose a timeline.",
    "evaluation_criteria": [
      "Situation understanding",
      "Communication clarity",
      "Problem-solving quality",
      "Domain competency",
      "Professional behavior"
    ]
  }
}
```

Conversation is multi-turn. AI responds in character. After 5–8 turns (or user ends), AI evaluates.

---

## 4. API Specification

### Jobs & Candidates

```
POST   /api/jobs                              Create job description
GET    /api/jobs                              List jobs
GET    /api/jobs/{id}                         Get job details

POST   /api/candidates                        Create candidate
GET    /api/candidates                        List candidates
GET    /api/candidates/{id}                   Get candidate profile
POST   /api/candidates/{id}/upload-cv         Upload CV file
```

### Document Parsing

```
POST   /api/parse/cv                          Parse CV → structured profile
POST   /api/parse/jd                          Parse JD → structured requirements
```

### Interview

```
POST   /api/interview-plans                   Generate interview plan from CV + JD
GET    /api/interview-plans/{id}              Get interview plan

POST   /api/interview-sessions                Start interview session
GET    /api/interview-sessions/{id}           Get session status
POST   /api/interview-sessions/{id}/answers   Submit answer to question
GET    /api/interview-sessions/{id}/answers   Get all answers
```

### Evaluation

```
POST   /api/interview-sessions/{id}/evaluate  Evaluate all answers
GET    /api/interview-sessions/{id}/report    Get evaluation report
```

### Skill Gap & Training

```
GET    /api/interview-sessions/{id}/skill-gaps    Get skill gap analysis
POST   /api/training-plans                        Generate training plan
GET    /api/training-plans/{id}                   Get training plan
```

### Role-play

```
POST   /api/roleplay/sessions                     Start role-play session
GET    /api/roleplay/sessions/{id}                Get session details
POST   /api/roleplay/sessions/{id}/messages       Send message (user turn)
POST   /api/roleplay/sessions/{id}/evaluate       End & evaluate role-play
GET    /api/roleplay/sessions/{id}/evaluation     Get role-play evaluation
```

---

## 5. Database Schema

### Core Tables

```sql
-- Job descriptions
CREATE TABLE jobs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title VARCHAR(255) NOT NULL,
    department VARCHAR(255),
    raw_text TEXT,
    parsed_requirements JSONB,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Candidates
CREATE TABLE candidates (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255),
    parsed_profile JSONB,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Uploaded documents
CREATE TABLE candidate_documents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    candidate_id UUID REFERENCES candidates(id),
    file_name VARCHAR(255),
    file_type VARCHAR(50),
    file_path VARCHAR(500),
    raw_text TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Interview plans
CREATE TABLE interview_plans (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    job_id UUID REFERENCES jobs(id),
    candidate_id UUID REFERENCES candidates(id),
    plan_data JSONB NOT NULL,
    prompt_version VARCHAR(50),
    created_at TIMESTAMP DEFAULT NOW()
);

-- Interview sessions
CREATE TABLE interview_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    plan_id UUID REFERENCES interview_plans(id),
    candidate_id UUID REFERENCES candidates(id),
    status VARCHAR(50) DEFAULT 'in_progress',
    started_at TIMESTAMP DEFAULT NOW(),
    completed_at TIMESTAMP
);

-- Candidate answers
CREATE TABLE interview_answers (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id UUID REFERENCES interview_sessions(id),
    question_id VARCHAR(50) NOT NULL,
    answer_text TEXT NOT NULL,
    answer_audio_path VARCHAR(500),
    submitted_at TIMESTAMP DEFAULT NOW()
);

-- Answer evaluations
CREATE TABLE answer_evaluations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    answer_id UUID REFERENCES interview_answers(id),
    session_id UUID REFERENCES interview_sessions(id),
    scores JSONB NOT NULL,
    strengths JSONB,
    weaknesses JSONB,
    evidence JSONB,
    raw_llm_response TEXT,
    prompt_version VARCHAR(50),
    model_used VARCHAR(100),
    created_at TIMESTAMP DEFAULT NOW()
);

-- Skill gap reports
CREATE TABLE skill_gap_reports (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id UUID REFERENCES interview_sessions(id),
    candidate_id UUID REFERENCES candidates(id),
    overall_fit_score NUMERIC,
    recommended_decision VARCHAR(100),
    gaps JSONB NOT NULL,
    raw_llm_response TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Training plans
CREATE TABLE training_plans (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    skill_gap_report_id UUID REFERENCES skill_gap_reports(id),
    candidate_id UUID REFERENCES candidates(id),
    plan_data JSONB NOT NULL,
    raw_llm_response TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Role-play sessions
CREATE TABLE roleplay_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    candidate_id UUID REFERENCES candidates(id),
    training_plan_id UUID REFERENCES training_plans(id),
    scenario JSONB NOT NULL,
    status VARCHAR(50) DEFAULT 'active',
    evaluation JSONB,
    raw_llm_response TEXT,
    started_at TIMESTAMP DEFAULT NOW(),
    completed_at TIMESTAMP
);

-- Role-play messages
CREATE TABLE roleplay_messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id UUID REFERENCES roleplay_sessions(id),
    role VARCHAR(20) NOT NULL,  -- 'user' or 'ai'
    content TEXT NOT NULL,
    sent_at TIMESTAMP DEFAULT NOW()
);
```

---

## 6. Backend Structure

```
apps/api/
├── app/
│   ├── main.py                    # FastAPI app entry
│   ├── core/
│   │   ├── config.py              # Environment config
│   │   ├── llm.py                 # LiteLLM wrapper + retry logic
│   │   ├── storage.py             # File storage abstraction
│   │   └── reliability.py         # LLM output validation + retry
│   ├── modules/
│   │   ├── documents/
│   │   │   ├── parser.py          # PDF/DOCX text extraction
│   │   │   ├── schemas.py         # Pydantic models for parsed data
│   │   │   └── service.py         # LLM extraction logic
│   │   ├── jobs/
│   │   │   ├── models.py          # SQLAlchemy models
│   │   │   ├── schemas.py         # Pydantic request/response
│   │   │   ├── routes.py          # API endpoints
│   │   │   └── service.py         # Business logic
│   │   ├── candidates/
│   │   │   ├── models.py
│   │   │   ├── schemas.py
│   │   │   ├── routes.py
│   │   │   └── service.py
│   │   ├── interviews/
│   │   │   ├── models.py
│   │   │   ├── schemas.py
│   │   │   ├── routes.py
│   │   │   ├── service.py
│   │   │   └── prompts/
│   │   │       ├── v1_plan_generation.py
│   │   │       └── v1_answer_evaluation.py
│   │   ├── evaluation/
│   │   │   ├── schemas.py
│   │   │   ├── service.py
│   │   │   └── prompts/
│   │   │       ├── v1_skill_gap.py
│   │   │       └── v1_training_plan.py
│   │   ├── training/
│   │   │   ├── schemas.py
│   │   │   ├── routes.py
│   │   │   └── service.py
│   │   └── roleplay/
│   │       ├── schemas.py
│   │       ├── routes.py
│   │       ├── service.py
│   │       └── prompts/
│   │           ├── v1_scenario_generation.py
│   │           └── v1_roleplay_evaluation.py
│   └── db/
│       ├── session.py             # Database session factory
│       ├── base.py                # SQLAlchemy base
│       └── migrations/            # Alembic migrations
├── tests/
│   ├── conftest.py
│   ├── test_documents.py
│   ├── test_interviews.py
│   └── test_evaluation.py
├── demo_data/
│   ├── cv_strong_candidate.pdf
│   ├── cv_medium_candidate.pdf
│   ├── cv_weak_candidate.pdf
│   ├── jd_ai_engineer.pdf
│   ├── jd_data_analyst.pdf
│   └── expected_outputs/
│       ├── strong_candidate_gaps.json
│       ├── medium_candidate_gaps.json
│       └── weak_candidate_gaps.json
├── pyproject.toml
├── Dockerfile
└── .env.example
```

---

## 7. Frontend Structure

```
apps/web/
├── app/
│   ├── layout.tsx                 # Root layout
│   ├── page.tsx                   # Dashboard / landing
│   ├── jobs/
│   │   ├── page.tsx               # Job list
│   │   ├── new/page.tsx           # Create JD
│   │   └── [id]/page.tsx          # Job detail
│   ├── candidates/
│   │   ├── page.tsx               # Candidate list
│   │   ├── new/page.tsx           # Upload CV
│   │   └── [id]/page.tsx          # Candidate profile
│   ├── interview/
│   │   ├── page.tsx               # Interview sessions list
│   │   ├── plan/[id]/page.tsx     # View interview plan
│   │   └── session/[id]/page.tsx  # Take interview
│   ├── reports/
│   │   └── [id]/page.tsx          # Evaluation report + skill gaps
│   ├── training/
│   │   └── [id]/page.tsx          # Training plan view
│   └── roleplay/
│       ├── page.tsx               # Role-play sessions list
│       └── [id]/page.tsx          # Active role-play chat
├── components/
│   ├── upload/
│   │   ├── FileUploader.tsx       # Drag-drop file upload
│   │   └── ParsedPreview.tsx      # Show parsed CV/JD
│   ├── interview/
│   │   ├── QuestionCard.tsx       # Single question display
│   │   ├── AnswerInput.tsx        # Text answer input
│   │   ├── Timer.tsx              # Optional countdown
│   │   └── InterviewProgress.tsx  # Progress indicator
│   ├── report/
│   │   ├── ScoreCard.tsx          # Score visualization
│   │   ├── EvidenceList.tsx       # Evidence quotes
│   │   ├── SkillGapChart.tsx      # Gap radar/bar chart
│   │   └── DecisionBadge.tsx      # Hire/no-hire recommendation
│   ├── training/
│   │   ├── ModuleCard.tsx         # Training module card
│   │   ├── ActivityList.tsx       # Learning activities
│   │   └── ProgressTracker.tsx    # Completion status
│   ├── roleplay/
│   │   ├── ChatBubble.tsx         # Message bubble
│   │   ├── ScenarioHeader.tsx     # Scenario description
│   │   ├── ChatInput.tsx          # Message input
│   │   └── EvaluationPanel.tsx    # Post role-play scores
│   └── ui/
│       ├── Button.tsx
│       ├── Card.tsx
│       ├── Input.tsx
│       ├── Badge.tsx
│       ├── Loading.tsx
│       └── ErrorState.tsx         # Clear error display
├── lib/
│   ├── api.ts                     # API client (fetch wrapper)
│   ├── types.ts                   # Shared TypeScript types
│   └── utils.ts                   # Helpers (formatters, etc.)
├── package.json
├── tailwind.config.ts
├── tsconfig.json
└── next.config.js
```

---

## 8. AI Service Design

### Service classes (not autonomous agents)

Each service is a focused class that calls LLM with structured prompts and validates output.

| Service                    | Input                          | Output                       | Model             |
| -------------------------- | ------------------------------ | ---------------------------- | ----------------- |
| `DocumentExtractionService` | Raw CV/JD text                 | Structured profile JSON      | GPT-4o-mini / Gemini Flash |
| `InterviewPlanService`     | Candidate profile + JD         | Interview plan JSON          | GPT-4o-mini       |
| `AnswerEvaluationService`  | Question + answer + rubric     | Score + evidence JSON        | GPT-4o / GPT-4.1  |
| `SkillGapService`          | All evaluations + JD           | Gap analysis JSON            | GPT-4o            |
| `TrainingPlanService`      | Skill gaps                     | Training plan JSON           | GPT-4o-mini       |
| `RolePlayService`          | Scenario + conversation        | AI response / evaluation     | GPT-4o-mini       |

### Model selection rationale

- **Extraction / generation** (cheap, high volume): GPT-4o-mini or Gemini Flash
- **Evaluation / scoring** (needs accuracy): GPT-4o or GPT-4.1
- **Role-play conversation** (speed matters): GPT-4o-mini or Gemini Flash

---

## 9. LLM Output Reliability Strategy

### Problem

LLM outputs can be malformed JSON, missing fields, or hallucinated content. For a hackathon demo, a failure mid-flow is catastrophic.

### Strategy layers

```
Layer 1: Structured Output Mode
Layer 2: Pydantic Validation
Layer 3: Retry with Error Context
Layer 4: Fallback Prompt
Layer 5: Raw Output Storage
Layer 6: Prompt Versioning
Layer 7: Clear UI Error State
```

### Layer 1: Structured Output / JSON Schema

Use provider-native structured output when available:

```python
# OpenAI structured output
response = client.chat.completions.create(
    model="gpt-4o",
    response_format={
        "type": "json_schema",
        "json_schema": {
            "name": "answer_evaluation",
            "strict": True,
            "schema": AnswerEvaluationSchema.model_json_schema()
        }
    },
    messages=[...]
)
```

For providers without native JSON schema support, wrap prompt with explicit JSON instructions and `json_object` mode.

### Layer 2: Pydantic Validation

Every LLM output is validated against a Pydantic model before use:

```python
from pydantic import BaseModel, Field, validator
from typing import List

class AnswerEvaluation(BaseModel):
    question_id: str
    scores: dict[str, int] = Field(..., description="Score per criterion (1-10)")
    strengths: List[str] = Field(min_length=1)
    weaknesses: List[str] = Field(min_length=1)
    evidence: List[Evidence] = Field(min_length=1)
    
    @validator("scores")
    def validate_scores(cls, v):
        for key, score in v.items():
            if not 1 <= score <= 10:
                raise ValueError(f"Score {key} must be 1-10, got {score}")
        return v
```

### Layer 3: Retry with Error Context

If validation fails, retry up to 2 times with the error message included:

```python
async def call_llm_with_retry(
    prompt: str,
    schema: type[BaseModel],
    max_retries: int = 2
) -> BaseModel:
    last_error = None
    for attempt in range(max_retries + 1):
        raw_response = await call_llm(prompt if attempt == 0 
            else f"{prompt}\n\nPrevious attempt failed: {last_error}. Fix the JSON.")
        try:
            parsed = schema.model_validate_json(raw_response)
            return parsed
        except ValidationError as e:
            last_error = str(e)
            log_failed_attempt(prompt, raw_response, e, attempt)
    
    # All retries exhausted
    raise LLMOutputError(prompt=prompt, raw=raw_response, error=last_error)
```

### Layer 4: Fallback Prompt

If primary prompt + retries fail, use a simpler fallback prompt with fewer constraints:

```python
FALLBACK_EVALUATION_PROMPT = """
Rate this answer from 1-10 on: technical_accuracy, communication, problem_solving.
List 1-2 strengths and 1-2 weaknesses.
Return valid JSON only.
"""
```

### Layer 5: Raw Output Storage

Every LLM call stores:

```python
{
    "raw_llm_response": "...",    # Exact text returned
    "model_used": "gpt-4o",
    "prompt_version": "v1.2",
    "latency_ms": 1200,
    "attempt_number": 1,
    "validation_passed": True
}
```

Stored in `raw_llm_response` column on relevant tables. Enables debugging without re-running.

### Layer 6: Prompt Versioning

All prompts live in versioned files:

```
modules/interviews/prompts/
  v1_plan_generation.py
  v1_answer_evaluation.py
```

Each prompt file exports:

```python
PROMPT_VERSION = "v1.0"
SYSTEM_PROMPT = "..."
USER_PROMPT_TEMPLATE = "..."
OUTPUT_SCHEMA = InterviewPlanSchema
```

Database records which version generated each output.

### Layer 7: Clear UI Error State

If LLM fails after all retries:

- Show clear error message: "AI evaluation could not be generated. Please retry."
- Offer "Retry" button.
- Do NOT show broken/partial JSON to user.
- Log error for team debugging.

```typescript
// Frontend error handling
{evaluation.status === 'failed' && (
  <ErrorState
    message="Evaluation could not be generated"
    action={<Button onClick={retry}>Retry Evaluation</Button>}
  />
)}
```

---

## 10. Role-play Evaluation Rubric

### Overview

Role-play is not free-form chat. It is a structured assessment with defined criteria, scoring, evidence, and actionable feedback.

### Evaluation Criteria

| # | Criterion                  | Weight | Description                                                    |
|---|----------------------------|--------|----------------------------------------------------------------|
| 1 | Situation Understanding    | 20%    | Correctly interprets the scenario context and constraints      |
| 2 | Communication Clarity      | 25%    | Explains ideas clearly, uses appropriate language for audience |
| 3 | Problem-solving Quality    | 25%    | Proposes practical solutions, addresses root cause             |
| 4 | Job-specific Competency    | 20%    | Demonstrates domain knowledge relevant to the skill gap        |
| 5 | Professional Behavior      | 10%    | Maintains appropriate tone, handles pushback professionally    |

### Scoring Scale

```
1-2: Inadequate — Major gaps, unable to perform
3-4: Below expectations — Significant weaknesses
5-6: Meets basic expectations — Functional but room for growth
7-8: Good — Solid performance with minor gaps
9-10: Excellent — Exceeds expectations
```

### Evaluation Output Schema

```json
{
  "roleplay_evaluation": {
    "scenario_id": "rp_001",
    "overall_score": 6.8,
    "overall_level": "Meets basic expectations",
    "criteria": [
      {
        "criterion": "Situation Understanding",
        "score": 7,
        "weight": 0.20,
        "evidence": [
          {
            "quote": "I understand you're concerned about the timeline for this release.",
            "assessment": "Correctly identifies PM's concern about time pressure."
          }
        ],
        "feedback": "Good grasp of the scenario. Quickly identified the PM's priorities.",
        "improvement_suggestion": "Could also acknowledge the business impact of delayed release to show deeper understanding."
      },
      {
        "criterion": "Communication Clarity",
        "score": 6,
        "weight": 0.25,
        "evidence": [
          {
            "quote": "We need to check recall at K and also maybe nDCG if we have time.",
            "assessment": "Uses jargon without explanation for non-technical audience."
          }
        ],
        "feedback": "Technical explanation was accurate but used too much jargon for a non-technical audience.",
        "improvement_suggestion": "Replace metric names with analogies. Example: 'Think of it like checking if the right documents appear in the top results, similar to Google search quality.'"
      },
      {
        "criterion": "Problem-solving Quality",
        "score": 7,
        "weight": 0.25,
        "evidence": [
          {
            "quote": "We could run a 2-day evaluation sprint before release.",
            "assessment": "Proposes concrete timeline that addresses PM's time concern."
          }
        ],
        "feedback": "Practical solution proposed with timeline. Good tradeoff thinking.",
        "improvement_suggestion": "Quantify the risk: 'Without evaluation, 30% of answers may be incorrect, which could affect customer trust.'"
      },
      {
        "criterion": "Job-specific Competency",
        "score": 7,
        "weight": 0.20,
        "evidence": [
          {
            "quote": "If retrieval quality is low, the LLM will hallucinate answers.",
            "assessment": "Shows understanding of RAG failure modes."
          }
        ],
        "feedback": "Demonstrates knowledge of RAG quality issues.",
        "improvement_suggestion": "Mention specific evaluation approaches: human annotation, automated metrics, A/B testing."
      },
      {
        "criterion": "Professional Behavior",
        "score": 7,
        "weight": 0.10,
        "evidence": [
          {
            "quote": "That's a great question. Let me explain why this matters.",
            "assessment": "Acknowledges PM's concern before responding."
          }
        ],
        "feedback": "Professional and collaborative tone throughout.",
        "improvement_suggestion": "When PM pushes back, try asking a question to understand their constraint better before proposing solutions."
      }
    ],
    "summary": "Candidate demonstrates solid technical knowledge and proposes practical solutions. Main area for improvement is adapting technical communication for non-technical stakeholders.",
    "recommended_next_practice": "Try the same scenario but focus on using zero jargon. Explain everything in business terms."
  }
}
```

### Role-play Flow in System

```
1. System generates scenario from skill gap
2. System provides scenario context to user
3. User and AI engage in multi-turn conversation (5-8 turns)
4. User ends conversation OR system ends after max turns
5. System evaluates entire conversation against rubric
6. System presents scores + evidence + improvement suggestions
7. Optional: user can retry same scenario or move to next
```

---

## 11. Demo Dataset Strategy

### Purpose

Pre-prepared demo data ensures:
- Consistent, predictable demo flow.
- No risk of LLM generating unexpected/embarrassing content.
- Team can test and rehearse demo before presentation.
- Judges see a clear differentiation between candidates.

### Dataset: Banking/Financial Services Domain

#### Job Description: AI Engineer — Digital Banking Division

```
Role: AI Engineer
Department: Digital Banking Innovation Lab
Seniority: Junior/Mid (1-3 years experience)

Responsibilities:
- Build AI-powered features for internal banking tools
- Design and deploy RAG systems for policy/compliance search
- Develop chatbots for customer service automation
- Implement evaluation and monitoring for AI systems

Required Skills:
- Python (FastAPI/Flask)
- LLM application development (prompting, RAG, agents)
- Vector databases (pgvector, Qdrant)
- SQL and data modeling
- API design and deployment
- Basic understanding of banking operations

Nice to Have:
- MLOps / model deployment
- Banking compliance knowledge
- Vietnamese NLP
```

#### Candidate A: Strong Candidate

```
Name: Tran Minh Khoa
Experience: 2.5 years as AI Engineer
Current: AI Engineer at a fintech startup
Education: MSc AI, HCMUT

Skills: Python, FastAPI, LangChain, RAG, pgvector, Docker, 
       evaluation metrics, prompt engineering, SQL

Projects:
- Built production RAG system for internal document search (10K docs)
- Developed customer service chatbot handling 500 queries/day
- Implemented RAG evaluation pipeline with recall@k and faithfulness metrics

Expected outcome:
- Overall fit score: 85-90
- Minor gaps: MLOps, banking compliance specifics
- Decision: Strong hire
- Training: 2-3 days on banking domain knowledge
```

#### Candidate B: Medium Candidate

```
Name: Le Thi Mai
Experience: 1.5 years as Software Engineer (transitioning to AI)
Current: Backend Developer at a bank
Education: BSc Computer Science, UIT

Skills: Python, Django, SQL, basic ML, some LLM experiments,
       banking domain knowledge, REST APIs

Projects:
- Built internal reporting dashboard
- Experimented with ChatGPT API for document summarization
- Basic RAG prototype (personal project, not production)

Expected outcome:
- Overall fit score: 60-70
- Gaps: RAG evaluation, vector DB, production AI deployment, prompt engineering
- Decision: Conditional hire — requires structured upskilling
- Training: 10-14 days covering RAG depth, evaluation, deployment
```

#### Candidate C: Weak/Gap-heavy Candidate

```
Name: Pham Duc Huy
Experience: 1 year as Junior Developer
Current: Fresh graduate, internship at IT company
Education: BSc IT, Ton Duc Thang University

Skills: Python basics, HTML/CSS, basic SQL, 
       knows what ChatGPT is but no hands-on LLM development

Projects:
- University graduation project (web app)
- Internship: maintained legacy PHP system

Expected outcome:
- Overall fit score: 30-40
- Gaps: Everything AI-related — LLM, RAG, vector DB, evaluation, deployment
- Decision: Not qualified for this role currently
- Training: 30+ days extensive bootcamp program
- Alternative recommendation: Consider for a different junior backend role
```

### Demo Script Data Flow

For demo, use Candidate B (medium) as primary — it shows the full value of the system:
1. Partial qualification detected
2. Meaningful skill gaps identified
3. Non-trivial training plan generated
4. Role-play targets a real gap

Then briefly show Candidate A (strong) and C (weak) to demonstrate system differentiates correctly.

### File Location

```
apps/api/demo_data/
├── jd_ai_engineer_digital_banking.md
├── cv_strong_tran_minh_khoa.pdf
├── cv_medium_le_thi_mai.pdf
├── cv_weak_pham_duc_huy.pdf
└── expected_outputs/
    ├── strong_profile.json
    ├── strong_evaluation.json
    ├── strong_gaps.json
    ├── medium_profile.json
    ├── medium_evaluation.json
    ├── medium_gaps.json
    ├── medium_training_plan.json
    ├── weak_profile.json
    ├── weak_evaluation.json
    └── weak_gaps.json
```

---

## 12. Implementation Timeline

### Week 1: Foundation + Document Intelligence

#### Day 1–2: Repository Setup & Infrastructure

**Backend:**
- [ ] Initialize FastAPI project with project structure
- [ ] Setup PostgreSQL database (local Docker or Supabase)
- [ ] Create SQLAlchemy models + Alembic migrations
- [ ] Setup LiteLLM wrapper with config
- [ ] Create `.env.example` with all required variables
- [ ] Setup basic health check endpoint

**Frontend:**
- [ ] Initialize Next.js project with TypeScript
- [ ] Setup Tailwind CSS + shadcn/ui components
- [ ] Create app layout with navigation
- [ ] Setup API client (`lib/api.ts`)
- [ ] Create placeholder pages for all routes

**DevOps:**
- [ ] Docker Compose for local dev (API + DB)
- [ ] README with setup instructions
- [ ] Git branching strategy (main + feature branches)

**Deliverable:** Both apps running locally, DB migrated, skeleton pages visible.

---

#### Day 3–4: CV/JD Upload + Document Parsing

**Backend:**
- [ ] File upload endpoint (POST /api/candidates/{id}/upload-cv)
- [ ] PDF text extraction (pypdf)
- [ ] DOCX text extraction (python-docx)
- [ ] Plain text fallback
- [ ] Store raw text in `candidate_documents` table
- [ ] Job creation endpoint (POST /api/jobs)

**Frontend:**
- [ ] File upload component with drag-drop
- [ ] Job description input form (text + file upload)
- [ ] Candidate creation form
- [ ] Show uploaded file status

**Deliverable:** User can upload CV and JD files, raw text is extracted and stored.

---

#### Day 5–6: LLM Extraction + Interview Plan Generation

**Backend:**
- [ ] `DocumentExtractionService` — parse CV text → structured profile
- [ ] `DocumentExtractionService` — parse JD text → structured requirements
- [ ] Pydantic schemas for profile + requirements
- [ ] `InterviewPlanService` — generate interview plan from profile + requirements
- [ ] Implement LLM reliability layer (retry + validation)
- [ ] Store extraction results in DB

**Frontend:**
- [ ] Display parsed candidate profile (skills, experience, projects)
- [ ] Display parsed JD requirements
- [ ] "Generate Interview Plan" button
- [ ] Display generated interview plan (questions grouped by section)

**Deliverable:** End-to-end flow: upload CV+JD → see parsed data → generate interview plan.

---

#### Day 7: Integration Testing + Demo Data

- [ ] Prepare demo CV files (3 candidates)
- [ ] Prepare demo JD file
- [ ] Run full flow with each demo candidate
- [ ] Verify LLM outputs are consistent and reasonable
- [ ] Fix any parsing edge cases
- [ ] Create expected output JSONs for comparison
- [ ] Write basic integration tests for parse + plan endpoints

**Deliverable:** Stable Week 1 flow. Demo data produces consistent results. Team aligned on output quality.

---

### Week 2: Interview + Evaluation Engine

#### Day 8–9: Interview Session UI + Answer Collection

**Backend:**
- [ ] Create interview session endpoint
- [ ] Submit answer endpoint (stores answer per question)
- [ ] Get session progress endpoint
- [ ] Session status management (in_progress → completed)

**Frontend:**
- [ ] Interview session page — show one question at a time
- [ ] Text answer input with submit
- [ ] Progress bar (question 3/10)
- [ ] Navigation between questions
- [ ] Optional: timer per question
- [ ] "Complete interview" button

**Deliverable:** Candidate can walk through all questions and submit answers.

---

#### Day 10–11: Answer Evaluation + Evidence Extraction

**Backend:**
- [ ] `AnswerEvaluationService` — evaluate single answer
- [ ] Batch evaluation endpoint (evaluate all answers in session)
- [ ] Score aggregation logic
- [ ] Evidence extraction from answers
- [ ] Store evaluations with raw LLM output

**Frontend:**
- [ ] Evaluation report page
- [ ] Per-question score cards
- [ ] Strengths / weaknesses lists
- [ ] Evidence quotes with highlighting
- [ ] Overall scores visualization (radar chart or bar)

**Deliverable:** After interview, user sees detailed evaluation with scores and evidence.

---

#### Day 12–13: Skill Gap Analysis + Report

**Backend:**
- [ ] `SkillGapService` — aggregate scores by competency
- [ ] Compare observed levels vs. JD requirements
- [ ] Detect and rank gaps by severity
- [ ] Generate overall fit score + hiring recommendation
- [ ] Store skill gap report

**Frontend:**
- [ ] Skill gap visualization (gap chart: required vs observed)
- [ ] Gap severity badges (critical / high / moderate / low)
- [ ] Hiring recommendation display
- [ ] Evidence for each gap

**Deliverable:** Complete evaluation pipeline: answers → scores → gaps → recommendation.

---

#### Day 14: Week 2 Integration + Polish

- [ ] Full flow test: upload → interview → evaluation → gap report
- [ ] Run with all 3 demo candidates
- [ ] Fix evaluation quality issues (tune prompts if needed)
- [ ] UI polish on evaluation report
- [ ] Performance check (timeout handling for LLM calls)

**Deliverable:** Solid interview + evaluation pipeline working end-to-end.

---

### Week 3: Training + Role-play + Demo Polish

#### Day 15–16: Training Plan Generation

**Backend:**
- [ ] `TrainingPlanService` — generate plan from skill gaps
- [ ] Training plan endpoint (POST + GET)
- [ ] Map gaps to learning activities
- [ ] Prioritize modules by gap severity

**Frontend:**
- [ ] Training plan page
- [ ] Module cards with priority indicators
- [ ] Activity list per module
- [ ] Time estimates
- [ ] "Start Role-play Practice" button linking to gap-specific scenario

**Deliverable:** Skill gaps automatically convert into structured training plan.

---

#### Day 17–18: Role-play Chat + Evaluation

**Backend:**
- [ ] `RolePlayService` — generate scenario from skill gap
- [ ] Role-play session management
- [ ] Multi-turn conversation (AI responds in character)
- [ ] Conversation history management
- [ ] Role-play evaluation (apply rubric from Section 10)
- [ ] Store evaluation results

**Frontend:**
- [ ] Role-play chat interface
- [ ] Scenario description header
- [ ] Chat bubbles (user + AI)
- [ ] "End & Get Feedback" button
- [ ] Evaluation panel (scores per criterion + evidence + suggestions)
- [ ] "Practice Again" option

**Deliverable:** Working role-play simulation with structured evaluation.

---

#### Day 19–20: Demo Polish + Presentation

- [ ] Full end-to-end flow with demo data (all 3 candidates)
- [ ] UI polish: loading states, error states, transitions
- [ ] Performance optimization (parallel LLM calls where possible)
- [ ] Prepare demo script (see Section 15)
- [ ] Rehearse demo flow (timing: 8-10 minutes)
- [ ] Prepare pitch deck
- [ ] Optional: deploy to cloud (Vercel + Railway/Render)
- [ ] Optional: add voice input (Whisper) as stretch demo

**Deliverable:** Demo-ready product with polished flow and rehearsed presentation.

---

## 13. Team Split

### Person 1: Backend/API Lead

**Responsibilities:**
- FastAPI project setup and architecture
- Database schema + migrations
- All REST API endpoints
- File upload and storage
- Integration between services
- Docker setup
- Deployment (if applicable)

**Key deliverables by week:**
- W1: Running API + DB + upload endpoints + parse endpoints
- W2: Interview session + evaluation + gap endpoints
- W3: Training + role-play endpoints + deployment

---

### Person 2: AI/LLM Engineer

**Responsibilities:**
- All prompt engineering
- LLM output schemas (Pydantic models)
- `DocumentExtractionService`
- `InterviewPlanService`
- `AnswerEvaluationService`
- `SkillGapService`
- `TrainingPlanService`
- `RolePlayService`
- LLM reliability layer (retry, validation, fallback)
- Prompt versioning
- Demo data preparation

**Key deliverables by week:**
- W1: CV/JD extraction prompts + interview plan generation working
- W2: Evaluation rubric + skill gap prompts tuned and consistent
- W3: Training plan + role-play prompts + evaluation rubric

---

### Person 3: Frontend Developer

**Responsibilities:**
- Next.js project setup
- All UI pages and components
- API integration
- Loading/error states
- Data visualization (charts for scores/gaps)
- Responsive design
- UI polish for demo

**Key deliverables by week:**
- W1: Upload flow + parsed data display + interview plan view
- W2: Interview session UI + evaluation report with charts
- W3: Training plan UI + role-play chat + demo polish

---

### Person 4: Product/Demo/Integration (or split across team)

**Responsibilities:**
- Demo scenario preparation
- Sample CV/JD creation
- Expected output validation
- Testing all flows
- Pitch deck
- Demo script and rehearsal
- UX feedback and polish
- Deployment help

If team is 3 people, merge Person 4 responsibilities:
- Demo data → Person 2 (AI engineer)
- UI polish → Person 3 (Frontend)
- Pitch deck → shared across team

---

## 14. Risk Handling

| Risk | Impact | Mitigation |
|------|--------|------------|
| LLM returns malformed JSON | Demo breaks mid-flow | Reliability layer: structured output + Pydantic + retry + fallback |
| LLM evaluation is inconsistent | Different scores for same answer | Use stronger model (GPT-4o) for eval + provide detailed rubric in prompt + test with demo data |
| LLM is slow (>10s per call) | Bad demo experience | Show loading states + stream responses where possible + cache demo results |
| API rate limit hit during demo | Flow stops | Pre-cache demo candidate results + have backup API key |
| CV parsing fails on complex PDFs | Cannot extract text | Have pre-parsed fallback text for demo candidates |
| Role-play AI goes off-character | Confusing demo | Strong system prompt + limit conversation turns + test scenarios |
| Team member unavailable | Delivery risk | Cross-train on adjacent modules + clear interfaces between services |
| Database migration issues | Setup delays | Use simple schema + provide seed script + Docker Compose for consistent env |

### Demo-specific risk mitigation

1. **Pre-cache demo results**: For the 3 demo candidates, store expected LLM outputs. If live LLM fails during demo, fall back to cached results.
2. **Demo mode flag**: Add `DEMO_MODE=true` env variable that uses cached responses instead of live LLM calls.
3. **Network backup**: Have mobile hotspot if venue WiFi is unreliable.

---

## 15. Demo Script

### Narrative (8-10 minutes)

**Opening (30s):**
> "Banks hire hundreds of people yearly. Current process: HR manually reviews CVs, schedules interviews, and has no structured way to train new hires on identified gaps. We built TalentFlow AI to close this loop."

**Demo flow:**

**Scene 1: Upload (1 min)**
- Show JD for "AI Engineer — Digital Banking"
- Upload CV of medium candidate (Le Thi Mai)
- System extracts and displays parsed profile + requirements
- Highlight: "System identifies she has banking knowledge but lacks AI depth"

**Scene 2: Interview Plan (1 min)**
- Click "Generate Interview Plan"
- Show generated questions targeting her specific gaps
- Highlight: "Questions are personalized — not generic templates"

**Scene 3: Virtual Interview (2 min)**
- Walk through 2-3 questions with pre-typed answers
- Show real-time saving
- Highlight: "Candidate answers at their own pace. Could be voice in production."

**Scene 4: Evaluation Report (2 min)**
- Click "Evaluate"
- Show scores with evidence quotes
- Show strengths (banking domain) and weaknesses (RAG evaluation, deployment)
- Highlight: "Every score is backed by evidence from the actual answer"

**Scene 5: Skill Gap (1 min)**
- Show gap chart: required vs observed levels
- Show "RAG Evaluation" as critical gap
- Show hiring recommendation: "Conditional hire — requires upskilling"
- Highlight: "System doesn't just reject — it identifies what to develop"

**Scene 6: Training Plan (1 min)**
- Show generated training path
- Modules prioritized by gap severity
- Highlight: "Automatically connects assessment to development"

**Scene 7: Role-play (1.5 min)**
- Enter role-play for "Explaining RAG evaluation to PM"
- Show 2-3 message exchanges
- End and show evaluation rubric with scores
- Highlight: "Not just reading materials — active practice with AI feedback"

**Closing (30s):**
> "From CV upload to personalized training — one continuous AI-powered pipeline. For banks hiring at scale, this means faster, fairer, and more effective talent development."

---

## 16. What NOT to Build in MVP

The following are explicitly out of scope for hackathon. Mention as production roadmap only:

- Video analytics / emotion detection
- Real-time voice interview (Whisper STT is stretch goal only)
- Complex LMS integration
- Full knowledge graph (Neo4j)
- Multi-tenant authentication system
- Advanced autonomous agent framework
- Async job queue (Celery/Pub/Sub)
- OCR for scanned documents
- Calendar/email integration
- ATS/HRIS integration

---

# Part B: Production Roadmap Architecture

> This section describes the target architecture for post-hackathon development. It is NOT part of the MVP deliverable.

## 1. Production System Overview

```
┌─────────────────────────────────────────────────────────────┐
│              Web App / Admin Portal / Candidate Portal       │
└────────────────────────────┬────────────────────────────────┘
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                    API Gateway (Auth + Rate Limit)           │
└────────────────────────────┬────────────────────────────────┘
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                    Application Services                      │
│  Candidate │ Job │ Interview │ Evaluation │ Training │ Auth │
└────────────────────────────┬────────────────────────────────┘
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                   AI Orchestration Layer                     │
│  Document Intelligence │ Interview Agent │ Evaluation Agent │
│  Skill Gap Agent │ Training Agent │ Role-play Agent         │
│  Guardrails & Policy Engine │ Bias Monitor                  │
└────────────────────────────┬────────────────────────────────┘
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                        Data Layer                            │
│  PostgreSQL │ Object Storage │ Vector DB │ Redis │ Warehouse│
└────────────────────────────┬────────────────────────────────┘
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                   External Integrations                      │
│  ATS │ HRIS │ LMS │ Email/Calendar │ Video │ SSO           │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Production Services

### Candidate Service
- Candidate profiles + application status
- CV versioning
- Interview history
- Consent and privacy records (PDPA/GDPR)

### Job Service
- JD management + competency frameworks
- Interview templates
- Hiring criteria + approval workflows
- Role-specific rubrics

### Interview Service
- Multi-modal interview (text + voice + video)
- Question delivery + adaptive follow-ups
- Session recording and transcription
- Interviewer collaboration (AI + human)

### Evaluation Service
- Rubric-based scoring with calibration
- Bias detection and fairness monitoring
- Human reviewer override workflow
- Score explanation and audit trail

### Training Service
- LMS integration (course mapping)
- Progress tracking
- Completion verification
- Manager visibility into employee development

### Role-play Service
- Voice/video role-play simulation
- Scenario library management
- Progress tracking across multiple attempts
- Difficulty scaling based on performance

---

## 3. Production AI Architecture

### Workflow orchestration (not free-form agents)

```
Deterministic workflow
+ LLM calls at specific steps
+ Structured outputs with validation
+ Audit logs for every AI decision
+ Human-in-the-loop at decision points
```

### RAG / Knowledge Base

Production adds RAG for:
- Company policies and compliance rules
- Role competency frameworks
- Interview best practices
- Training material metadata
- Internal career path documents

Architecture:
```
Documents → chunking → embeddings → pgvector → retrieval → grounded generation
```

### Knowledge Graph (future)

Useful for:
```
Role → requires → Skill
Skill → covered_by → Course
Candidate → has_level → Skill
InterviewQuestion → evaluates → Skill
TrainingScenario → improves → Skill
```

Implementation: start with relational tables, migrate to Neo4j only if graph queries become complex.

---

## 4. Production Data Architecture

| Store | Purpose |
|-------|---------|
| PostgreSQL | Transactional data (users, candidates, jobs, interviews, scores) |
| Object Storage (GCS/S3) | CV files, audio recordings, video files, generated reports |
| Vector DB (pgvector → Qdrant) | Policy documents, training content, competency frameworks |
| Redis | Session cache, rate limiting, conversation state |
| Analytics Warehouse (BigQuery) | Hiring funnel metrics, training effectiveness, model quality |

---

## 5. Production Async Architecture

```
API → Pub/Sub → Worker → LLM/STT/Document Parser → DB update → WebSocket notification
```

Async for:
- CV parsing (complex documents)
- Audio transcription
- Video processing
- Batch candidate ranking
- Report generation
- Training plan updates

---

## 6. Production Security & Compliance

Required for HR/recruitment systems:

| Area | Requirement |
|------|-------------|
| Authentication | SSO/OAuth2 |
| Authorization | RBAC (Admin, HR, Interviewer, Candidate, Employee) |
| Audit | Every AI decision logged with evidence |
| Privacy | Candidate consent, data retention policy, PII encryption |
| Fairness | Bias monitoring, demographic parity checks |
| Transparency | Explainable scores, human override capability |
| Compliance | PDPA, internal bank audit requirements |

---

## 7. Production Deployment

```
Frontend:        Vercel / Cloud Run static
Backend API:     Cloud Run
Workers:         Cloud Run Jobs
Database:        Cloud SQL (PostgreSQL)
Object Storage:  GCS
Vector DB:       pgvector on Cloud SQL (or Qdrant Cloud)
Queue:           Pub/Sub + Cloud Tasks
Cache:           Memorystore (Redis)
Monitoring:      Cloud Logging + Error Reporting + OpenTelemetry
CI/CD:           GitHub Actions → Cloud Build → Cloud Run
```

---

## 8. MVP → Production Gap Summary

| Area | Hackathon MVP | Production Target |
|------|---------------|-------------------|
| CV parsing | Basic PDF/text extraction | Robust document intelligence + OCR + multi-format |
| Interview | Text-based only | Text + voice + video |
| Evaluation | LLM rubric scoring | Versioned rubric + calibration + human review |
| Skill gap | LLM + simple comparison | Skill taxonomy + historical calibration + benchmarks |
| Training | AI-generated plan | LMS-integrated paths + progress tracking |
| Role-play | Text chat simulation | Voice/video + scenario library + difficulty scaling |
| Data | PostgreSQL only | Full data stack (Postgres + GCS + Vector + Redis + Warehouse) |
| Auth | None or basic | SSO + RBAC + audit logs |
| Orchestration | Direct service calls | Queue-based async workflows |
| AI safety | Prompt constraints | Guardrails + bias monitoring + human override |
| Scale | Single user demo | Multi-tenant, concurrent users |

---

*Document version: 1.0*  
*Last updated: 2026-05-18*  
*Status: Hackathon-pragmatic plan — ready for implementation*
