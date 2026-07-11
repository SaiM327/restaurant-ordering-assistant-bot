# OrderFlow AI

An AI-powered restaurant ordering assistant that allows customers to interact with restaurants through WhatsApp using natural language.

Customers can:
- View menu items
- Ask about operating hours
- Request dietary recommendations (vegan, vegetarian, etc.)
- Place food orders through conversational messages

Orders are automatically parsed, validated, and stored in a relational database for restaurant staff to manage.

---

## Demo Workflow

Customer sends:

> Can I get 2 vegan bowls?

System flow:

```text
WhatsApp
    ↓
Twilio Webhook
    ↓
FastAPI
    ↓
Groq LLM
    ↓
Intent + Entity Extraction
    ↓
Business Logic Layer
    ↓
SQLite Database
    ↓
WhatsApp Response
```

Response:

```text
Got it — I created order #5:

- 2x Vegan Bowl — $21.98

Total: $21.98
Payment is handled in-store.
```

---

## Features

### Customer Features

- Natural-language ordering
- Menu inquiries
- Restaurant hours inquiries
- Dietary recommendations
- Order confirmations

### AI Features

- Intent classification
- Entity extraction
- Menu item normalization
- Structured JSON generation

### Backend Features

- Persistent order storage
- Relational database design
- Webhook-based architecture
- Modular service layers

---

## Architecture

```text
Customer
    ↓
WhatsApp
    ↓
Twilio
    ↓
FastAPI Webhook
    ↓
AI Parsing Layer (Groq LLM)
    ↓
Business Logic Layer
    ↓
Database Layer (SQLAlchemy + SQLite)
    ↓
Response Generation
    ↓
WhatsApp
```

---

## Tech Stack

### Backend

- Python
- FastAPI

### AI

- Groq API
- Llama 3.3 70B

### Database

- SQLite
- SQLAlchemy ORM

### Messaging

- Twilio WhatsApp Sandbox
- ngrok


- Instagram and SMS support

