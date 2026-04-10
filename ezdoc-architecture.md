# EzDoc — Production SaaS Architecture Blueprint

## Table of Contents
1. System Architecture
2. Database Schema
3. API Endpoints
4. Folder Structure
5. Development Roadmap
6. AI Integration
7. Security Practices
8. Deployment Strategy

---

## 1. SYSTEM ARCHITECTURE

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                             │
│   React + TailwindCSS   │   PWA Support   │   WebSocket Client  │
└──────────────┬──────────────────────────────────────────────────┘
               │ HTTPS / WSS
┌──────────────▼──────────────────────────────────────────────────┐
│                       API GATEWAY (Nginx)                        │
│   Rate Limiting │ SSL Termination │ Load Balancing │ CORS        │
└──────────────┬──────────────────────────────────────────────────┘
               │
┌──────────────▼──────────────────────────────────────────────────┐
│                    DJANGO REST BACKEND                           │
│                                                                  │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────────────────┐ │
│  │  Auth Layer │  │ Document API │  │   AI Pipeline Service  │ │
│  │  JWT + RBAC │  │  CRUD + File │  │  Extract│Validate│Query │ │
│  └─────────────┘  └──────────────┘  └────────────────────────┘ │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────────────────┐ │
│  │Template Eng.│  │ Report Gen.  │  │  Notification Service  │ │
│  │  Jinja2     │  │  Celery Task │  │  Email + WebSocket     │ │
│  └─────────────┘  └──────────────┘  └────────────────────────┘ │
└──────────────┬──────────────────────────────────────────────────┘
               │
┌──────────────▼──────────────────────────────────────────────────┐
│                      DATA & AI LAYER                             │
│                                                                  │
│  ┌───────────┐  ┌──────────────┐  ┌──────────────────────────┐ │
│  │  SQLite   │  │  Redis Cache │  │   Hugging Face API       │ │
│  │  (prod:   │  │  + Task Queue│  │   Mistral / BERT / T5    │ │
│  │ Postgres) │  │              │  │   NER │ QA │ Summarize    │ │
│  └───────────┘  └──────────────┘  └──────────────────────────┘ │
│  ┌───────────┐  ┌──────────────┐                               │
│  │  MinIO /  │  │   Celery     │                               │
│  │ Local FS  │  │   Workers    │                               │
│  └───────────┘  └──────────────┘                               │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. DATABASE SCHEMA

### users
```sql
CREATE TABLE users (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    email         VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    full_name     VARCHAR(255) NOT NULL,
    role          VARCHAR(20) CHECK(role IN ('admin','mentor','startup')),
    status        VARCHAR(20) DEFAULT 'pending' CHECK(status IN ('pending','active','inactive')),
    avatar_url    VARCHAR(500),
    created_at    DATETIME DEFAULT CURRENT_TIMESTAMP,
    last_login    DATETIME,
    approved_by   INTEGER REFERENCES users(id),
    approved_at   DATETIME
);
```

### startups
```sql
CREATE TABLE startups (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id       INTEGER UNIQUE REFERENCES users(id) ON DELETE CASCADE,
    company_name  VARCHAR(255) NOT NULL,
    industry      VARCHAR(100),
    founded_year  INTEGER,
    registration  VARCHAR(100),
    address       TEXT,
    mentor_id     INTEGER REFERENCES users(id),
    folder_id     VARCHAR(50) UNIQUE,  -- secure folder identifier
    created_at    DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### document_requirements
```sql
CREATE TABLE document_requirements (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    name          VARCHAR(255) NOT NULL,
    description   TEXT,
    category      VARCHAR(100),
    is_mandatory  BOOLEAN DEFAULT TRUE,
    file_types    VARCHAR(200),  -- json array: ["pdf","docx"]
    created_by    INTEGER REFERENCES users(id),
    created_at    DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### documents
```sql
CREATE TABLE documents (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    doc_uid       VARCHAR(50) UNIQUE NOT NULL,  -- EZD-2024-XXXXX
    startup_id    INTEGER REFERENCES startups(id) ON DELETE CASCADE,
    requirement_id INTEGER REFERENCES document_requirements(id),
    uploaded_by   INTEGER REFERENCES users(id),
    filename      VARCHAR(500) NOT NULL,
    file_path     VARCHAR(1000) NOT NULL,
    file_type     VARCHAR(20),
    file_size     INTEGER,
    status        VARCHAR(20) DEFAULT 'pending'
                  CHECK(status IN ('pending','processing','verified','rejected','archived')),
    version       INTEGER DEFAULT 1,
    parent_doc_id INTEGER REFERENCES documents(id),
    created_at    DATETIME DEFAULT CURRENT_TIMESTAMP,
    verified_at   DATETIME,
    verified_by   INTEGER REFERENCES users(id),
    checksum      VARCHAR(64)  -- SHA256 for integrity
);
```

### extracted_data
```sql
CREATE TABLE extracted_data (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    document_id   INTEGER REFERENCES documents(id) ON DELETE CASCADE,
    field_name    VARCHAR(255) NOT NULL,
    field_value   TEXT,
    confidence    FLOAT,
    ai_model      VARCHAR(100),
    extracted_at  DATETIME DEFAULT CURRENT_TIMESTAMP,
    is_verified   BOOLEAN DEFAULT FALSE,
    verified_value TEXT
);
```

### conflicts
```sql
CREATE TABLE conflicts (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    startup_id    INTEGER REFERENCES startups(id),
    doc_a_id      INTEGER REFERENCES documents(id),
    doc_b_id      INTEGER REFERENCES documents(id),
    field_name    VARCHAR(255),
    value_a       TEXT,
    value_b       TEXT,
    conflict_type VARCHAR(50),  -- 'mismatch' | 'red_flag'
    severity      VARCHAR(20) CHECK(severity IN ('low','medium','high','critical')),
    status        VARCHAR(20) DEFAULT 'open' CHECK(status IN ('open','resolved','dismissed')),
    resolved_by   INTEGER REFERENCES users(id),
    created_at    DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### templates
```sql
CREATE TABLE templates (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    name          VARCHAR(255) NOT NULL,
    description   TEXT,
    file_path     VARCHAR(1000),
    placeholders  TEXT,  -- json: {"{{startupname}}": "company_name"}
    category      VARCHAR(100),
    created_by    INTEGER REFERENCES users(id),
    version       INTEGER DEFAULT 1,
    is_active     BOOLEAN DEFAULT TRUE,
    created_at    DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### reports
```sql
CREATE TABLE reports (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    title         VARCHAR(255) NOT NULL,
    report_type   VARCHAR(50),  -- 'monthly','quarterly','custom'
    startup_id    INTEGER REFERENCES startups(id),
    generated_by  INTEGER REFERENCES users(id),
    file_path     VARCHAR(1000),
    period_start  DATE,
    period_end    DATE,
    status        VARCHAR(20) DEFAULT 'draft',
    sent_at       DATETIME,
    created_at    DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### notifications
```sql
CREATE TABLE notifications (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id       INTEGER REFERENCES users(id) ON DELETE CASCADE,
    title         VARCHAR(255),
    message       TEXT,
    type          VARCHAR(50),  -- 'alert','info','warning','success'
    is_read       BOOLEAN DEFAULT FALSE,
    action_url    VARCHAR(500),
    created_at    DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### audit_log
```sql
CREATE TABLE audit_log (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id       INTEGER REFERENCES users(id),
    action        VARCHAR(100),
    resource_type VARCHAR(100),
    resource_id   INTEGER,
    ip_address    VARCHAR(45),
    user_agent    TEXT,
    details       TEXT,  -- json
    created_at    DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

---

## 3. API ENDPOINTS

### Authentication
```
POST   /api/auth/register/          → Register (returns pending status)
POST   /api/auth/login/             → Login (returns JWT pair)
POST   /api/auth/token/refresh/     → Refresh access token
POST   /api/auth/logout/            → Blacklist token
GET    /api/auth/me/                → Current user profile
PATCH  /api/auth/me/                → Update profile
```

### Admin — User Management
```
GET    /api/admin/users/            → List all users (paginated)
PATCH  /api/admin/users/{id}/approve/   → Approve/activate user
PATCH  /api/admin/users/{id}/deactivate/ → Deactivate user
DELETE /api/admin/users/{id}/       → Delete user
GET    /api/admin/analytics/        → Platform analytics
POST   /api/admin/requirements/     → Create doc requirement
PUT    /api/admin/requirements/{id}/
DELETE /api/admin/requirements/{id}/
```

### Documents
```
GET    /api/documents/              → List (filtered by role)
POST   /api/documents/upload/       → Upload document
GET    /api/documents/{uid}/        → Get document details
DELETE /api/documents/{uid}/        → Delete document
PATCH  /api/documents/{uid}/status/ → Update status
GET    /api/documents/{uid}/extracted/ → Get AI extracted data
POST   /api/documents/{uid}/verify/ → Manually verify
GET    /api/documents/{uid}/download/ → Secure download
POST   /api/documents/{uid}/reprocess/ → Re-run AI extraction
```

### Folder / Checklist
```
GET    /api/startups/{id}/checklist/    → Requirement checklist + status
GET    /api/startups/{id}/folder/       → Folder contents
GET    /api/startups/{id}/conflicts/    → All conflicts
PATCH  /api/conflicts/{id}/resolve/     → Resolve conflict
```

### AI & Search
```
POST   /api/search/                 → Natural language search
POST   /api/ai/query/               → Conversational query
GET    /api/ai/suggestions/         → Proactive insights
```

### Templates & Reports
```
GET    /api/templates/              → List templates
POST   /api/templates/              → Upload template
POST   /api/templates/{id}/generate/ → Generate filled document
GET    /api/reports/                → List reports
POST   /api/reports/generate/       → Generate report
GET    /api/reports/{id}/download/
```

### Notifications
```
GET    /api/notifications/          → List (unread first)
PATCH  /api/notifications/{id}/read/ → Mark read
POST   /api/notifications/read-all/ → Mark all read
```

---

## 4. FOLDER STRUCTURE

### Backend (Django)
```
ezdoc_backend/
├── manage.py
├── requirements.txt
├── .env
├── ezdoc/                          # Django project config
│   ├── settings/
│   │   ├── base.py
│   │   ├── development.py
│   │   └── production.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py                     # WebSocket support
│
├── apps/
│   ├── authentication/             # Phase 1
│   │   ├── models.py               # CustomUser model
│   │   ├── serializers.py
│   │   ├── views.py
│   │   ├── permissions.py          # IsAdmin, IsMentor, IsStartup
│   │   ├── urls.py
│   │   └── utils.py                # JWT helpers
│   │
│   ├── documents/                  # Phase 2
│   │   ├── models.py
│   │   ├── serializers.py
│   │   ├── views.py
│   │   ├── urls.py
│   │   ├── storage.py              # Secure file handling
│   │   ├── validators.py           # File type/size validation
│   │   └── signals.py              # Post-upload triggers
│   │
│   ├── ai_engine/                  # Phase 3 & 4
│   │   ├── extractor.py            # HuggingFace NER/extraction
│   │   ├── validator.py            # Cross-doc conflict detection
│   │   ├── red_flags.py            # Keyword detection
│   │   ├── search.py               # NL search engine
│   │   ├── query_engine.py         # NL to DB query
│   │   └── tasks.py                # Celery async tasks
│   │
│   ├── templates_engine/           # Phase 5
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── generator.py            # Template filling logic
│   │   ├── diff.py                 # Version diff utility
│   │   └── urls.py
│   │
│   ├── reports/                    # Phase 6
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── generator.py
│   │   ├── scheduler.py            # Monthly auto-reports
│   │   └── mailer.py
│   │
│   └── notifications/
│       ├── models.py
│       ├── views.py
│       ├── consumers.py            # WebSocket consumer
│       └── urls.py
│
├── media/                          # Uploaded files (gitignored)
│   └── uploads/
│       └── {startup_folder_id}/
│           ├── documents/
│           ├── generated/
│           └── reports/
│
└── tests/
    ├── test_auth.py
    ├── test_documents.py
    └── test_ai_engine.py
```

### Frontend (React)
```
ezdoc_frontend/
├── package.json
├── tailwind.config.js
├── vite.config.js
├── .env
│
├── public/
│   └── assets/
│
└── src/
    ├── main.jsx
    ├── App.jsx
    │
    ├── api/                        # Axios instances + interceptors
    │   ├── client.js               # Base axios with JWT refresh
    │   ├── auth.api.js
    │   ├── documents.api.js
    │   ├── ai.api.js
    │   └── reports.api.js
    │
    ├── store/                      # Zustand state management
    │   ├── authStore.js
    │   ├── documentStore.js
    │   └── notificationStore.js
    │
    ├── hooks/                      # Custom React hooks
    │   ├── useAuth.js
    │   ├── useDocuments.js
    │   ├── useWebSocket.js
    │   └── useAIQuery.js
    │
    ├── components/
    │   ├── ui/                     # Base components
    │   │   ├── Button.jsx
    │   │   ├── Card.jsx
    │   │   ├── Modal.jsx
    │   │   ├── Badge.jsx
    │   │   ├── Spinner.jsx
    │   │   └── Toast.jsx
    │   │
    │   ├── layout/
    │   │   ├── Sidebar.jsx
    │   │   ├── TopBar.jsx
    │   │   ├── DashboardLayout.jsx
    │   │   └── AuthLayout.jsx
    │   │
    │   ├── documents/
    │   │   ├── DocumentCard.jsx
    │   │   ├── UploadZone.jsx
    │   │   ├── ChecklistPanel.jsx
    │   │   ├── ExtractedDataView.jsx
    │   │   ├── ConflictAlert.jsx
    │   │   └── DocumentViewer.jsx
    │   │
    │   ├── ai/
    │   │   ├── AIQueryBar.jsx
    │   │   ├── ChatAssistant.jsx
    │   │   └── InsightCard.jsx
    │   │
    │   └── admin/
    │       ├── UserApprovalCard.jsx
    │       ├── AnalyticsChart.jsx
    │       └── TemplateUploader.jsx
    │
    └── pages/
        ├── auth/
        │   ├── Login.jsx
        │   └── Register.jsx
        ├── startup/
        │   ├── Dashboard.jsx
        │   ├── MyDocuments.jsx
        │   └── Checklist.jsx
        ├── mentor/
        │   ├── Dashboard.jsx
        │   └── StartupMonitor.jsx
        └── admin/
            ├── Dashboard.jsx
            ├── UserManagement.jsx
            ├── Templates.jsx
            └── Analytics.jsx
```

---

## 5. DEVELOPMENT ROADMAP

### Week 1–2: Foundation (Phase 1)
- Django project setup with custom User model
- JWT auth with simplejwt (access 15min, refresh 7days)
- Role-based permissions middleware
- React app scaffold + Tailwind dark theme
- Login/Register/Pending-approval pages

### Week 3–4: Document Core (Phase 2)
- File upload API with virus scanning hook
- Secure folder isolation per startup
- Requirement checklist system
- Real-time checklist status (complete/incomplete)
- WebSocket notification when doc uploaded

### Week 5–6: AI Engine (Phase 3)
- Celery + Redis for async processing
- HuggingFace API integration (see below)
- Extracted data storage + display
- Conflict detection algorithm
- Red flag keyword scanner with alerts

### Week 7: Smart Search (Phase 4)
- Elasticsearch or SQLite FTS5 for fast search
- NL search using sentence-transformers
- Conversational query (NL → SQL via LLM)

### Week 8–9: Templates + Reports (Phase 5 & 6)
- Template upload + placeholder parsing
- Jinja2-based document generation
- python-docx for DOCX output
- Diff view for version comparison
- Monthly report scheduler with Celery Beat

### Week 10: Polish + Deploy
- E2E testing (Playwright)
- Docker compose setup
- CI/CD pipeline (GitHub Actions)
- Production hardening

---

## 6. AI INTEGRATION (Free APIs)

### Hugging Face Models Used
```python
# apps/ai_engine/extractor.py

import requests
import os

HF_API_KEY = os.environ.get("HF_API_KEY")
HF_BASE = "https://api-inference.huggingface.co/models"

MODELS = {
    "ner":         f"{HF_BASE}/dslim/bert-base-NER",
    "summarize":   f"{HF_BASE}/facebook/bart-large-cnn",
    "qa":          f"{HF_BASE}/deepset/roberta-base-squad2",
    "classify":    f"{HF_BASE}/facebook/bart-large-mnli",
    "text2sql":    f"{HF_BASE}/cssupport/t5-small-awesome-text-to-sql",
}

def extract_entities(text: str) -> list[dict]:
    """Extract named entities: ORG, DATE, MONEY, PERSON etc."""
    headers = {"Authorization": f"Bearer {HF_API_KEY}"}
    payload = {"inputs": text[:512]}  # HF token limit
    response = requests.post(MODELS["ner"], headers=headers, json=payload)
    return response.json()

def summarize_document(text: str) -> str:
    headers = {"Authorization": f"Bearer {HF_API_KEY}"}
    payload = {"inputs": text[:1024], "parameters": {"max_length": 200}}
    response = requests.post(MODELS["summarize"], headers=headers, json=payload)
    return response.json()[0]["summary_text"]

def answer_question(context: str, question: str) -> dict:
    headers = {"Authorization": f"Bearer {HF_API_KEY}"}
    payload = {"inputs": {"question": question, "context": context[:2000]}}
    response = requests.post(MODELS["qa"], headers=headers, json=payload)
    return response.json()  # {answer, score, start, end}

def detect_red_flags(text: str) -> list[str]:
    RED_FLAG_KEYWORDS = [
        "late payment", "legal dispute", "breach of contract",
        "insolvency", "fraud", "misrepresentation", "default",
        "penalty", "arbitration", "lawsuit", "overdue",
    ]
    text_lower = text.lower()
    return [kw for kw in RED_FLAG_KEYWORDS if kw in text_lower]
```

### Celery Task Pipeline
```python
# apps/ai_engine/tasks.py
from celery import chain, shared_task

@shared_task
def process_document_pipeline(document_id: int):
    """Async pipeline: extract → validate → flag → notify"""
    chain(
        extract_document_data.s(document_id),
        cross_validate_documents.s(document_id),
        scan_red_flags.s(document_id),
        send_processing_notification.s(document_id),
    )()

@shared_task
def extract_document_data(document_id: int):
    from apps.documents.models import Document
    from apps.ai_engine.extractor import extract_entities
    doc = Document.objects.get(id=document_id)
    text = extract_text_from_file(doc.file_path)
    entities = extract_entities(text)
    # Save to ExtractedData model
    save_extracted_entities(doc, entities)
    return document_id
```

---

## 7. SECURITY BEST PRACTICES

### File Security
- All uploads stored outside web root
- Filenames sanitized (uuid-based storage names)
- File type validated by magic bytes, not extension
- Virus scan hook (ClamAV in production)
- SHA256 checksum stored for integrity
- Download via signed temporary URLs (30min expiry)

### Auth Security
```python
# settings/base.py
SIMPLE_JWT = {
    "ACCESS_TOKEN_LIFETIME": timedelta(minutes=15),
    "REFRESH_TOKEN_LIFETIME": timedelta(days=7),
    "ROTATE_REFRESH_TOKENS": True,
    "BLACKLIST_AFTER_ROTATION": True,
    "ALGORITHM": "HS256",
}

# Rate limiting
REST_FRAMEWORK = {
    "DEFAULT_THROTTLE_CLASSES": [
        "rest_framework.throttling.AnonRateThrottle",
        "rest_framework.throttling.UserRateThrottle",
    ],
    "DEFAULT_THROTTLE_RATES": {
        "anon": "10/minute",
        "user": "100/minute",
    }
}
```

### Multi-tenant Isolation
```python
# apps/documents/views.py
class DocumentViewSet(viewsets.ModelViewSet):
    def get_queryset(self):
        user = self.request.user
        if user.role == 'startup':
            return Document.objects.filter(startup__user=user)
        elif user.role == 'mentor':
            return Document.objects.filter(
                startup__mentor=user, startup__is_active=True
            )
        elif user.role == 'admin':
            return Document.objects.all()
        return Document.objects.none()
```

---

## 8. KEY CODE SNIPPETS

### Django Custom User Model
```python
# apps/authentication/models.py
from django.contrib.auth.models import AbstractBaseUser, PermissionsMixin
from django.db import models

class User(AbstractBaseUser, PermissionsMixin):
    ROLE_CHOICES = [('admin','Admin'),('mentor','Mentor'),('startup','Startup')]
    STATUS_CHOICES = [('pending','Pending'),('active','Active'),('inactive','Inactive')]

    email      = models.EmailField(unique=True)
    full_name  = models.CharField(max_length=255)
    role       = models.CharField(max_length=20, choices=ROLE_CHOICES)
    status     = models.CharField(max_length=20, choices=STATUS_CHOICES, default='pending')
    avatar_url = models.URLField(blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    last_login = models.DateTimeField(null=True, blank=True)

    USERNAME_FIELD = 'email'
    REQUIRED_FIELDS = ['full_name', 'role']

    def is_active_user(self): return self.status == 'active'
    def __str__(self): return f"{self.full_name} ({self.role})"
```

### React Auth Store (Zustand)
```javascript
// src/store/authStore.js
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

export const useAuthStore = create(persist((set, get) => ({
  user: null,
  accessToken: null,
  refreshToken: null,

  login: (userData, tokens) => set({
    user: userData,
    accessToken: tokens.access,
    refreshToken: tokens.refresh,
  }),

  logout: () => set({ user: null, accessToken: null, refreshToken: null }),

  updateTokens: (tokens) => set({ accessToken: tokens.access }),

  isAuthenticated: () => !!get().accessToken,
  isAdmin:   () => get().user?.role === 'admin',
  isMentor:  () => get().user?.role === 'mentor',
  isStartup: () => get().user?.role === 'startup',
}), { name: 'ezdoc-auth' }))
```

### Axios with JWT Auto-Refresh
```javascript
// src/api/client.js
import axios from 'axios'
import { useAuthStore } from '../store/authStore'

const client = axios.create({ baseURL: import.meta.env.VITE_API_URL })

client.interceptors.request.use(config => {
  const token = useAuthStore.getState().accessToken
  if (token) config.headers.Authorization = `Bearer ${token}`
  return config
})

client.interceptors.response.use(
  res => res,
  async err => {
    const orig = err.config
    if (err.response?.status === 401 && !orig._retry) {
      orig._retry = true
      const { refreshToken, updateTokens, logout } = useAuthStore.getState()
      try {
        const { data } = await axios.post('/api/auth/token/refresh/', { refresh: refreshToken })
        updateTokens(data)
        orig.headers.Authorization = `Bearer ${data.access}`
        return client(orig)
      } catch { logout(); window.location = '/login' }
    }
    return Promise.reject(err)
  }
)

export default client
```

---

## 9. DEPLOYMENT STRATEGY

### Docker Compose (Development)
```yaml
version: '3.9'
services:
  backend:
    build: ./ezdoc_backend
    ports: ["8000:8000"]
    environment:
      - DEBUG=True
      - DATABASE_URL=sqlite:///db.sqlite3
      - HF_API_KEY=${HF_API_KEY}
    volumes:
      - ./ezdoc_backend:/app
      - media_volume:/app/media

  frontend:
    build: ./ezdoc_frontend
    ports: ["5173:5173"]
    environment:
      - VITE_API_URL=http://localhost:8000

  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]

  celery:
    build: ./ezdoc_backend
    command: celery -A ezdoc worker -l info
    depends_on: [redis, backend]

  celery-beat:
    build: ./ezdoc_backend
    command: celery -A ezdoc beat -l info
    depends_on: [redis, backend]

volumes:
  media_volume:
```

### Production Stack
- **VPS**: Hetzner CX31 (~€10/mo) or AWS EC2 t3.medium
- **Web Server**: Nginx + Gunicorn (4 workers)
- **HTTPS**: Let's Encrypt (Certbot)
- **DB**: PostgreSQL (upgrade from SQLite)
- **Storage**: MinIO (self-hosted S3) or AWS S3
- **CI/CD**: GitHub Actions → Docker Hub → VPS deploy
- **Monitoring**: Sentry (errors) + Prometheus + Grafana

