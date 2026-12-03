# NBA AI Agent | n8n, Google Gemini, SQL Server & Telegram

An NBA-focused AI assistant built with **n8n**, **Google Gemini**, **Microsoft SQL Server**, and **Telegram**. The project automates the collection and organization of NBA data and makes it accessible through a conversational AI agent.

> This repository documents the project architecture and provides n8n workflow exports. Credentials, API keys, bot tokens, and local infrastructure settings must be configured separately.

## Project overview

The solution combines automated data ingestion with a Telegram-based AI assistant. Scheduled workflows collect information from basketball data sources, transform and standardize the responses, and store the results in SQL Server. The AI Agent uses the database-connected tools to answer NBA-related questions.

## Main capabilities

- Retrieve NBA game schedules and game information.
- Organize games by date, including past games and games scheduled for the current day.
- Collect team and game statistics.
- Retrieve conference and division standings.
- Update SQL Server tables using insert/update logic.
- Answer NBA questions through a Telegram bot powered by Google Gemini.

## Architecture

```text
NBA data sources
  ├── BallDontLie API
  ├── ESPN endpoints
  └── NBA statistics endpoint
          |
          v
     n8n workflows
  ├── API requests
  ├── JavaScript data transformation
  └── Insert / update operations
          |
          v
     Microsoft SQL Server
          |
          v
     n8n AI Agent <----> Google Gemini
          |
          v
       Telegram
```

See [`docs/architecture.md`](docs/architecture.md) for more details.

## Technology stack

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration and automation |
| JavaScript | API response processing and data transformation |
| Microsoft SQL Server | Relational data storage and querying |
| Google Gemini | Natural-language understanding and AI responses |
| Telegram Bot API | Conversational interface |
| BallDontLie, ESPN and NBA data endpoints | NBA data sources |

## Repository structure

```text
.
├── README.md
├── README.pt-BR.md
├── workflows/
│   ├── README.md
│   └── (n8n workflow JSON exports)
├── database/
│   └── README.md
└── docs/
    ├── architecture.md
    └── arquitetura.md
```

## Getting started

1. Install or access an n8n instance.
2. Set up Microsoft SQL Server and create the database and tables required by the workflows.
3. Import the workflow JSON files from `workflows/`.
4. Configure your own API credentials and service connections in n8n.
5. Configure the SQL Server connection.
6. Set up the Telegram bot and Google Gemini credentials for the AI Agent.
7. Review the nodes and table names, then execute the workflows in a controlled test environment.

The exact database objects and workflow dependencies should be reviewed before importing the workflows into another environment.

## Security

**Never commit secrets.** Do not publish API keys, Telegram bot tokens, database passwords, connection strings containing credentials, or private chat identifiers. Configure credentials inside n8n after importing the workflows. Replace environment-specific values such as server names and database names with your own settings.

## Language

- [Portuguese documentation](README.pt-BR.md)

## Author

**Sidney Junior**  
GitHub: [@sidneyjunior0811](https://github.com/sidneyjunior0811)
