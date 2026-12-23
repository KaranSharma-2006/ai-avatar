# AI Avatar – Real-Time Conversational AI Agent

An AI-powered conversational avatar that combines backend services, real-time voice interaction, and AI-driven responses to create an interactive digital assistant.

## Architecture

```text
                 User
                   |
                   v
            Frontend (HTML/JS)
                   |
                   v
          Spring Boot Backend
           /               \
          v                 v
    REST APIs           AI Services
          |
          v
     LiveKit Integration
          |
          v
      Python Agent
          |
          v
    Real-Time Voice Interaction
          |
          v
      AI Avatar Services
```

## Tech Stack

- **Backend:** Java, Spring Boot, Spring AI
- **Frontend:** HTML, CSS, JavaScript
- **Real-time Communication:** LiveKit
- **AI Avatar:** Synthesia
- **Voice AI:** Cartesia
- **AI & LLM:** Ollama, Embeddings
- **Tools:** Maven, Python

## Key Features

- Interactive AI avatar experience.
- Real-time conversational voice interaction.
- Spring Boot REST API integration.
- Python-based real-time agent.
- AI-powered responses using LLM integration.
- Knowledge-based responses about projects and technical topics.

## Project Structure

```text
ai-assitant/
├── avatarDemo/
│   └── src/
│       └── main/
│           ├── java/
│           └── resources/
│               ├── knowledge/
│               └── static/
├── realtime-agent/
│   ├── agent.py
│   └── requirements.txt
├── .gitignore
└── README.md
```

## Getting Started

### Backend

```bash
cd avatarDemo
./mvnw spring-boot:run
```

On Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

### Python Agent

```bash
cd realtime-agent
pip install -r requirements.txt
python agent.py
```

Configure the required API credentials and service URLs through environment variables before running the application.

## Developer

**Karan Sharma**

- GitHub: [KaranSharma-2006](https://github.com/KaranSharma-2006)
- LinkedIn: [Karan Sharma](https://www.linkedin.com/in/karan-sharma-935b75291/)

