secure_chat/
│
├── 📄 manage.py                      # Django management script
├── 📄 requirements.txt                # Python dependencies
├── 📄 .env.example                    # Environment variables template
├── 📄 README.md                       # Project README
│
├── 📁 secure_chat/                    # Project configuration (settings, URLs, WSGI/ASGI)
│   ├── __init__.py
│   ├── settings.py                    # Security-hardened Django settings
│   ├── urls.py                        # Root URL routing
│   ├── asgi.py                        # ASGI for WebSockets (real-time chat)
│   └── wsgi.py                        # WSGI for deployment
│
├── 📁 apps/                           # Custom Django apps
│   ├── 📁 accounts/                   # Authentication & user management
│   │   ├── __init__.py
│   │   ├── models.py                  # User model (custom, with MFA fields)
│   │   ├── views.py                   # Register, login, logout, password reset
│   │   ├── urls.py                    # Routes for accounts
│   │   ├── forms.py                   # Secure forms (CSRF, validation)
│   │   ├── tokens.py                  # Email verification & reset tokens
│   │   └── tests.py                   # Unit tests for auth
│   │
│   ├── 📁 chat/                       # Messaging system
│   │   ├── __init__.py
│   │   ├── models.py                  # Conversation, Message models
│   │   ├── views.py                   # Chat views (WebSocket endpoints)
│   │   ├── urls.py                    # Routes for chat
│   │   ├── consumers.py               # Django Channels consumers (real-time)
│   │   ├── crypto.py                  # AES-GCM encryption, key rotation
│   │   └── tests.py                   # Unit tests for chat & crypto
│   │
│   ├── 📁 audit/                      # Security logging & monitoring
│   │   ├── __init__.py
│   │   ├── models.py                  # Audit log model
│   │   ├── middleware.py              # Middleware for logging auth events
│   │   └── views.py                   # Admin audit dashboard
│   │
│   └── 📁 utils/                      # Shared utilities
│       ├── __init__.py
│       ├── security.py                # Rate limiting, input validation helpers
│       ├── email.py                   # Secure email sending (verification, reset)
│       └── tests.py
│
├── 📁 templates/                      # HTML templates (with CSRF tokens)
│   ├── base.html                      # Base layout with Bootstrap & CSP
│   ├── accounts/                      # Auth templates
│   │   ├── login.html
│   │   ├── register.html
│   │   ├── reset_password.html
│   │   └── verify_email.html
│   └── chat/                          # Chat templates
│       ├── chat.html
│       └── chat_list.html
│
├── 📁 static/                         # Static assets
│   ├── css/
│   │   └── main.css                   # Custom styles
│   └── js/
│       └── chat.js                    # WebSocket handling & encryption client-side
│
├── 📁 docs/                           # Documentation
│   └── architecture.md                # Architecture & security overview
│
└── 📁 tests/                          # Global test suite
    ├── test_auth.py                   # Authentication tests
    ├── test_chat.py                   # Chat encryption tests
    └── test_audit.py                  # Audit logging tests
