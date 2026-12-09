# 🏀 NBA Data Analytics & AI Agent

An end-to-end NBA data project integrating workflow automation, SQL Server, Machine Learning, Power BI, and an AI-powered Telegram bot.

The project automates NBA data collection and processing, generates game score predictions, provides interactive dashboards, and enables users to query NBA information through a conversational AI assistant.

## Project Overview

The solution is built around three main components:

- **Data Automation:** n8n workflows for collecting, processing, and updating NBA data in SQL Server.
- **AI Agent:** A Telegram bot integrated with Google Gemini and SQL Server, allowing users to interact with NBA data through natural language.
- **Machine Learning:** Python and XGBoost models for predicting NBA game scores based on historical team performance.

## Architecture

```text
NBA Data Sources
       |
       v
   n8n Workflows
       |
       v
   SQL Server
       |
       +----------------------+
       |                      |
       v                      v
Machine Learning          Power BI
Python + XGBoost          Dashboard
       |                      |
       v                      |
Score Predictions            |
       |                      |
       +----------+-----------+
                  |
                  v
              AI Agent
           Google Gemini
                  |
                  v
               Telegram
```

## 1. Data Automation — n8n

Five workflows orchestrate the data collection and integration process:

| Workflow | Responsibility |
|---|---|
| `TB_DADOS_JOGOS` | NBA game data collection and updates. |
| `tb_jogos_hoje` | Daily game schedule updates. |
| `tb_NBA_estatistica` | Team and game statistics collection. |
| `tb_classificacao` | NBA standings updates. |
| `AGENT` | AI Agent integration and Telegram interactions. |

Data is collected from external NBA data sources, processed through n8n, and stored in SQL Server for further analysis and consumption.

## 2. AI Agent — Telegram Bot

An AI-powered assistant that allows users to interact with NBA data through Telegram.

**How it works:**
- Receives questions through Telegram.
- Uses Google Gemini to interpret user requests.
- Interacts with SQL Server to retrieve relevant information.
- Returns answers directly in the Telegram conversation.

The agent provides conversational access to game information, results, statistics, and standings stored in the database.

## 3. Machine Learning — Score Prediction

A Python-based predictive pipeline using XGBoost to estimate NBA game scores.

- Historical data retrieved from SQL Server.
- Feature engineering based on previous team performances.
- Two regression models: total points (`TOTAL_PTS`) and point differential (`SPREAD`).
- Chronological training and testing strategy.
- Predictions stored in the `TB_machine_learning` SQL Server table.

## 4. Power BI Dashboard

An interactive dashboard for exploring NBA data and model predictions.

**Dashboard pages:**
- Games
- Game Predictions
- Results
- Prediction Results
- Standings
- Statistics

## Technologies

| Area | Technologies |
|---|---|
| Workflow Automation | n8n |
| Programming | Python, JavaScript, SQL |
| Database | Microsoft SQL Server |
| AI | Google Gemini |
| Messaging | Telegram Bot API |
| Machine Learning | XGBoost, Scikit-learn |
| Data Processing | Pandas, NumPy |
| Data Visualization | Power BI |
| Data Sources | ESPN, BallDontLie API, NBA API |

## Repository Structure

```text
ia-da-nba-n8n/
├── README.md
├── README.pt-BR.md
├── docs/
├── workflows/
├── database/
└── machine-learning/
```
## Project Highlights

- Automated NBA data pipelines using n8n.
- Integration of multiple external data sources.
- Centralized data storage with SQL Server.
- AI-powered Telegram assistant connected to structured data.
- NBA score prediction using XGBoost.
- Interactive Power BI dashboard.

## Dashboard Preview

The Power BI dashboard provides an overview of NBA games, predictions, results, standings, and team statistics.

**Power BI file:** [Open the dashboard folder](power-bi/)

**Personal portfolio project focused on Data Analytics, Data Automation, Machine Learning, and Artificial Intelligence.**


## Telegram AI Agent

The AI Agent allows users to interact with NBA data through Telegram, using Google Gemini and SQL Server.

# n8n Workflows

This directory contains the JSON files of the n8n workflows developed for the NBA project.

## n8n Workflows

This directory contains the JSON files of the n8n workflows developed for the NBA project.

- [AGENT](./workflow/AGENT.json)
- [TB_DADOS_JOGOS](./workflow/TB_DADOS_JOGOS.json)
- [TB_NBA_ESTATISTICA](./workflow/tb_NBA_estatistica.json)
- [TB_CLASSIFICACAO](./workflow/tb_classificacao.json)
- [TB_JOGOS_HOJE](./workflow/tb_jogos_hoje.json)


## n8n Workflows

The following screenshots show the automation workflows developed with n8n for NBA data collection, processing, database integration, and the Telegram AI Agent.

### TB_DADOS_JOGOS
![TB_DADOS_JOGOS](docs/images/n8n_images/TB_DADOS_JOGOS.png)

### TB_JOGOS_HOJE
![TB_JOGOS_HOJE](docs/images/n8n_images/TB_JOGOS_HOJE.png)

### TB_NBA_ESTATISTICA
![TB_NBA_ESTATISTICA](docs/images/n8n_images/TB_NBA_ESTATISTICA.png)

### TB_CLASSIFICACAO
![TB_CLASSIFICACAO](docs/images/n8n_images/TB_CLASSIFICACAO.png)

### AI Agent
![AI Agent](docs/images/n8n_images/AGENT.png)


