# Personal AI Assistant & Productivity Tracker

A personal productivity automation system built with n8n, Supabase, Telegram, and JavaScript.

The project aims to create an intelligent personal assistant capable of tracking daily activities, managing personal goals, sending automated reminders, and generating productivity insights.

## Tech Stack

- **n8n** — Workflow automation and orchestration
- **Supabase** — PostgreSQL database and persistent storage
- **Telegram Bot API** — User communication and notifications
- **JavaScript** — Data processing and business logic
- **Docker** — Containerized development environment
- **SQL** — Database schema and data management
- **Git & GitHub** — Version control

## Current Features

- Structured activity tracking
- Automatic activity duration conversion
- Persistent activity storage in PostgreSQL
- Telegram bot notifications
- Configurable daily reminder workflow
- Containerized n8n environment
- Reusable workflow templates
- Incoming Telegram message processing via webhooks
- Sender ID filtering
- Structured message data extraction
- Local HTTPS tunneling using ngrok
- Path-based public endpoint access restrictions

### AI-Powered Activity Tracking

- Natural language processing using Google Gemini
- Structured JSON output with schema validation
- Dynamic prompting and one-shot prompting
- Activity data validation and sanitization
- Secure Telegram webhook authentication
- Telegram user and chat ID filtering
- Automatic activity persistence in Supabase
- Real-time Telegram confirmation messages
- Handling incomplete or invalid activity messages

## System Architecture

```mermaid
flowchart TD
    A[Manual Trigger] --> B[Activity Data]
    B --> C[JavaScript Processing]
    C --> D[Supabase Database]
    E[Schedule Trigger] --> F[Telegram Bot]
    G[Manual Trigger] --> F
    F --> H[User Notifications]
```

## Project Structure

```text
personal-ai-assistant/
├── workflows/
│   ├── activity-tracker.json
│   └── daily-reminder.json
├── database/
│   └── schema.sql
├── screenshots/
├── docker-compose.yml
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- Docker and Docker Compose
- Supabase account
- Telegram account and bot token

### 1. Clone the repository

```bash
git clone https://github.com/Milan-Davidovic/personal-ai-assistant.git
cd personal-ai-assistant
```

### 2. Start n8n

```bash
docker compose up -d
```

Open n8n at http://localhost:5678.

### 3. Configure the database

Create a Supabase project and execute the SQL script located in `database/schema.sql` using the Supabase SQL Editor.

### 4. Import workflows

Import both JSON files from the `workflows` directory into n8n.

### 5. Configure credentials

- Create Supabase credentials in n8n.
- Create a Telegram bot using BotFather.
- Configure Telegram credentials in n8n.
- Replace the placeholder Telegram Chat ID.
- Connect the credentials to the corresponding nodes.

### 6. Test the workflows

Execute the activity tracker manually and verify that the activity appears in Supabase.

Execute the Telegram workflow manually to verify message delivery.

Publish or activate the reminder workflow to enable scheduled execution. The n8n instance must remain running.

## Security

- Credentials are managed separately within n8n.
- API keys and bot tokens are excluded from the repository.
- Row Level Security is enabled in Supabase.
- Sensitive local files are excluded using `.gitignore`.
- Supabase service-role credentials must remain private.

## Development Roadmap

- [x] Local n8n environment
- [x] Activity tracking workflow
- [x] JavaScript data processing
- [x] Supabase integration
- [x] Telegram notifications
- [x] Daily reminder workflow
- [ ] Verify automatic scheduled delivery
- [x] Incoming Telegram message processing
- [x] AI-powered natural language understanding
- [ ] Personal task management
- [ ] Long-term AI memory
- [ ] Goal tracking
- [ ] Weekly productivity reports
- [ ] Interactive analytics dashboard
- [ ] Cloud deployment

## Learning Objectives

This project demonstrates practical experience with:

- Business process automation
- Workflow orchestration
- REST API integration
- Database design
- Event-driven automation
- Containerization
- AI assistant architecture

### Latest Development Progress

- Telegram update deduplication and idempotency
- Database error handling and duplicate detection
- Persistent conversation memory using Supabase
- Context-aware AI activity extraction
- Multi-turn activity completion
- Original activity date preservation

### Work in Progress

- Safe cleanup of completed pending activities
- Upsert support for pending activities
- End-to-end conversation memory testing
- Daily and weekly productivity reports
- Task and goal management
- Cloud deployment

## Project Status

Currently under active development. The initial version focuses on workflow automation, database integration, and Telegram communication. AI-powered functionality will be introduced in future releases.

## Author

Milan Davidović

Interested in AI Engineering, Business Process Automation, Cloud Computing, and Software Engineering.
